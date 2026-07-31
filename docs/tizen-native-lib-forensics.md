# Reading (and patching) the bundled Samsung media libraries

*Method notes and a fallback that is deliberately **not** shipped. The fork's
Referer problem is solved in pure Dart — see `docs/tizen-libdash-referer.md`.
This document exists for two reasons: the technique generalises to every other
closed library in this stack, and if a firmware update ever closes the CRLF
hole, the binary patch reconstructed at the bottom is plan B.*

---

## 1. What you are looking at

The plugin ships prebuilt Samsung libraries per Tizen version:

```
~/.pub-cache/git/plugins-<ref>/packages/video_player_avplay/tizen/lib/armel/9.0/
```

Twenty `.so` files — `libdash`, `libplusplayer*`, `libgstdash`, `libgsthls`,
`libavformat_mm*`, `libtracksource_tvplus`, … `libdash.so` on 6.5/7.0/8.0/9.0 is
one build (sha1 `0823879e…`); 6.0 and 10.0 are different builds.

Two properties make these tractable:

- **ARM32, EABI5, mostly Thumb-2.** Function sizes that are not multiples of 4
  (`0x0a`, `0x56`, `0x196`) are the tell.
- **Stripped of local symbols, but `.dynsym` is intact** — and it is C++, so
  every exported method arrives with its full mangled signature. You get
  `Dashcommon::Curl::SetBodyEasyDownloadOPT(UnitObject*)` for free. This is the
  single biggest reason this stack is readable at all.

Do **not** try to pull libraries off the TV: on a retail set `sdb shell` is
blocked (`intershell_support:disabled`) and `sdb pull /usr/lib/…` is
path-blocked. Work from the pub-cache copy or from the built tpk
(`unzip -p build/tizen/tpk/*.tpk lib/libdash.so`).

## 2. Method

Everything below needs only Xcode's LLVM `objdump` and Python.

**Symbols and dependencies.** `objdump -p` for `DT_NEEDED` (this is how you
learn `libdash` links `libcurl.so.4` and therefore issues its own HTTP),
`objdump -T` for the exported C++ surface.

**Disassembly.** Force the Thumb triple — the default ARM decoding produces
plausible-looking garbage:

```bash
objdump --triple=thumbv7-unknown-linux-gnueabi -d \
  --start-address=0x8ef48 --stop-address=0x8f5c8 libdash.so
```

**Resolve `bl`/`blx` targets.** llvm-objdump prints bare PLT addresses. ARM PLT
layout is a 20-byte header then 12 bytes per entry, and entry *i* corresponds to
`.rel.plt` entry *i*, whose `r_info >> 8` indexes `.dynsym`. So:

```python
index = (target_addr - plt_vaddr - 20) // 12
```

builds a complete `address → symbol` map. For this build: `.plt` at `0x47ca8`,
1721 entries, matching `.rel.plt` size `0x35c8 / 8`.

**Resolve string references.** PIC Thumb loads a string as
`ldr rX, [pc, #imm]` (a *pc-relative offset*, not an address) followed by
`add rX, pc`. The target is `pool_word + (add_instruction_addr + 4)`. To find
cross-references in the other direction, scan 4-byte-aligned words for one that
resolves to your target *and* sits in front of a real `add rX, pc` (`0x447X`)
preceded by a matching `ldr` — the naive version without that verification
produces mostly false positives.

**Decode `curl_easy_setopt` calls.** This is the trick that turns the
disassembly into semantics. Options are compile-time constants with a typed
base — `LONG=0`, `OBJECTPOINT=10000`, `FUNCTIONPOINT=20000`, `OFF_T=30000` — so
they appear literally in the instruction stream: small ones as
`movs r1, #0x54` (84 = `CURLOPT_HTTP_VERSION`), large ones as
`movw r1, #0x2722` (10018 = `CURLOPT_USERAGENT`). Grep the whole `.text` for the
4-byte encodings and you get an inventory of every option the library sets,
without reading a single line of logic.

## 3. What the inventory said

All of libdash's curl configuration lives in two functions:

| function | address |
|---|---|
| `Dashcommon::Curl::SetHeaderDownloadOPT(UnitObject*)` | `0x8eb0c` |
| `Dashcommon::Curl::SetBodyEasyDownloadOPT(UnitObject*)` | `0x8ef48` |

Options they set: `URL`, `PROXY`, `RANGE`, `COOKIE`, `COOKIEFILE`, `COOKIEJAR`,
`HTTPHEADER`, `WRITE*`, `HEADER*`, `PROGRESS*`, `ERRORBUFFER`, `PRIVATE`,
`ACCEPT_ENCODING`, `CAINFO`, `CAPATH`, `SSL_VERIFY*`, `HTTP_VERSION`,
`TIMECONDITION`/`TIMEVALUE`, `USERAGENT`.

Occurrence counts, whole file:

```
movw r1,#0x2722  CURLOPT_USERAGENT   4   0x8ed6e 0x8ee30 0x8f302 0x8f314
movw r1,#0x2726  CURLOPT_COOKIE      2   0x8eba2 0x8f0c2
movw r1,#0x2727  CURLOPT_HTTPHEADER  1   0x8f104
movw r1,#0x2720  CURLOPT_REFERER     0   —
```

plus `strings -a libdash.so | grep -ic referer` → `0`, and the same across all
twenty libraries. That is the finding: **the concept does not exist in this
stack**, so no configuration could ever have produced a Referer.

The four `USERAGENT` sites are two if/else pairs — one per function —
`if (user_agent_.size()) setopt(UA, user_agent_) else setopt(UA, "SamsungDASH/2.0 (;;;;;)")`.
Since the app always supplies a user-agent, **the default branch in each
function is dead code**. That matters below.

## 4. Rules for patching in place

The constraint is not "the file may not grow" — it is **no existing byte may
change address**. Insert four bytes in the middle and every pc-relative literal,
`.rel.dyn` entry, section/program header offset and `.ARM.exidx` range still
points where the old layout was. So:

- **Overwrite, never insert.** New content must fit the slot it replaces.
  Shorter is fine: C strings are NUL-terminated, so trailing junk is unreachable.
- **Find a code cave rather than making room.** Dead branches are ideal when
  they already have the shape you need.
- **Expendable string slots are everywhere.** Any long `dlog` format string will
  do — `dlog` is disabled in retail firmware anyway, and a format string that
  loses its `%s` specifiers simply ignores the extra varargs.
- If you genuinely need more space, the honest way is appending a section and a
  new `PT_LOAD` (LIEF does this), not shifting anything.

## 5. Plan B: the reconstructed Referer patch

**Unverified — never built or run on device.** Written down because deriving it
again costs a day.

Goal: an unconditional `curl_easy_setopt(h, CURLOPT_REFERER,
"https://www.bilibili.com")` on both request paths. The dead default-UA branch
in each function is the cave: it already loads a `.rodata` string pointer, sets
an option and calls setopt. Convert it to the Referer call and delete the
branching so both calls run in sequence.

`SetBodyEasyDownloadOPT` — the default branch is inline:

| addr | from | to | why |
|---|---|---|---|
| `0x8f2f8` | `43 b9` `cbnz r3, …` | `00 bf` `nop` | stop skipping the cave |
| `0x8f304` | `22` | `20` | `movw r1,#0x2722` → `#0x2720`, UA → REFERER |
| `0x8f30a` | `07 e0` `b …` | `00 bf` `nop` | fall through into the real UA setopt |
| `0x8f56c` | literal | new offset | repoint the string |

`SetHeaderDownloadOPT` — the default branch is out of line at `0x8ee28`:

| addr | from | to | why |
|---|---|---|---|
| `0x8ed62` | `2b 00` `cmp r3,#0` | `00 bf` `nop` | |
| `0x8ed64` | `d0 60` `beq 0x8ee28` | `60 e0` `b 0x8ee28` | always enter the cave |
| `0x8ee32` | `22` | `20` | UA → REFERER |
| `0x8ee38` | `9d e7` | `95 e7` | return to `0x8ed66` (the UA setopt) instead of past it |
| `0x8ef24` | literal | new offset | repoint the string |

Then write `https://www.bilibili.com\0` over an expendable `.rodata` string and
point both literals at it. **Not** over `"SamsungDASH/2.0 (;;;;;)"` at
`0x117e30`: that slot is 24 bytes including its NUL and the replacement needs
25, with another string immediately after it.

Encodings, for anyone checking the arithmetic: Thumb-2 `MOVW` (T3) splits its
imm16 as `imm4:i:imm3:imm8`, so `0x2722 → 0x2720` is one byte of `imm8`.
Unconditional `B` (T2) is `11100:imm11` with `offset = SignExtend(imm11:'0')`
relative to `PC+4`.

The delivery mechanism is a separate problem, and the reason issue #2 existed:
the previous approach mutated the **shared** pub-cache checkout, which every app
resolving the same git url+ref sees. If this is ever needed, ship the patched
library into the tpk through a `TizenTpkUserIncludeFiles` overlay in
`tizen/Runner.csproj` — the same mechanism §2a used for the `libclearkey` stub —
and leave the cache pristine.

## 6. Lineage: what the retained script is, and why it stays

`tool/tizen-libdash-patch/patch_pubcache_libdash.sh` is the only surviving
in-tree artifact of the **v1** solution: swap the bundled `libdash.so` for a
Referer-patched build (stock sha1 `0823879e…` → patched `e92e2d89…`) directly
inside the resolved pub-cache checkout.

It worked, and it had two structural problems:

1. **It depended on a `libdash.patched.so` that was never committed here.** The
   binary and its tooling lived outside the repository, so a fresh clone
   produced a TPK containing the stock library and *no VOD would play* — with no
   error, just an endless spinner. That is issue #2.
2. **It mutated shared state.** A pub-cache git checkout is keyed by url+ref and
   shared by every app that resolves the same dependency, so patching it leaked a
   hardcoded Bilibili Referer into unrelated apps — hence its `--restore` mode
   and the warning in its header.

**v2** — the CRLF smuggle in `docs/tizen-libdash-referer.md` — reaches the same
outcome with one line of Dart: no external artifact, no shared-state mutation,
nothing to reproduce or distribute, and a fresh clone builds a playable TPK.

The script is kept rather than deleted because **its header comments are
evidence**, and they are what made the v2 diagnosis targeted rather than
exploratory:

- The stock/patched sha1 pair established that the fix was a whole-file binary
  swap, which is what pointed the investigation at `libdash.so` itself instead of
  at the app or the manifest.
- The instruction to `--restore` before building a sibling app proved the Referer
  was **hardcoded inside the patched library**, not forwarded from a caller — a
  patch that merely re-routed a caller-supplied value would have been harmless to
  other apps. That single deduction is what ruled out "borrow the user-agent
  slot" and sent the search toward an added, unconditional `setopt` — and, from
  there, to asking whether the user-agent could carry the header itself.

Deleting the script would delete that reasoning trail along with it.
