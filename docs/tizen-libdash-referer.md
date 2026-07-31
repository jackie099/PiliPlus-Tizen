# Getting a Referer to Bilibili's CDN on Tizen

*Why VOD needs a `Referer`, why nothing in the Samsung media stack can send one,
and the one line that does it anyway. Companion to
`docs/tizen-tv-playback.md` §1a(i); the reverse-engineering method and the
binary-patch fallback live in `docs/tizen-native-lib-forensics.md`.*

---

## The problem

Bilibili's video CDN answers `403` to any segment request without
`Referer: https://www.bilibili.com`. On the VOD path the app never issues those
requests — the synthetic MPD hands the real CDN urls to the adaptive
(PlusPlayer) engine, which fetches every media byte itself. So the Referer has
to come from inside a closed native stack, and that stack has no way to send
one:

- The adaptive engine **silently drops `httpHeaders`**. It honors only
  User-Agent and Cookie, and only through `streamingProperty`. (The same
  parameter *is* honored on the CAPI `general` engine, which is what makes this
  so easy to misdiagnose — the code looks correct and fails without a word.)
- `libdash.so` — the library that actually issues the requests, via `libcurl` —
  **has no Referer support at all**. Not a `CURLOPT_REFERER` call, not even the
  string `referer`, anywhere in it or in the other 19 bundled Samsung media
  libraries.

## The fix

`lib/plugin/pl_player/engine/avplay_media_player.dart`:

```dart
adaptiveUserAgent = '$adaptiveUserAgent\r\nReferer: ${_referer!}';
```

The streamingProperty user-agent survives the whole descent — plugin →
PlusPlayer → libdash's `USER_AGENT=` blob → `curl_easy_setopt(handle,
CURLOPT_USERAGENT, ua)` — **verbatim**. There is no encoder anywhere on that
path: HTTP/1.1 request headers in libcurl are assembled as text, roughly
`aprintf("User-Agent: %s\r\n", ua)` concatenated with the rest of the header
block and written to the socket. Nothing parses, validates or escapes the value,
so the embedded CRLF simply goes out on the wire — and it is the **server's**
parser that reads the result as two headers:

```http
User-Agent: Mozilla/5.0 (Macintosh; …) Version/15.2 Safari/605.1.15
Referer: https://www.bilibili.com
```

That distinction matters: this does not defeat an encoder, it exploits the
absence of one.

No patched binary, no mutated pub-cache, no build step. A fresh clone builds a
playable TPK.

### Constraints, all load-bearing

- **`\r\n`, not a bare `\n`.** Untested on this stack; don't "simplify" it.
- **Adaptive path only.** The general engine's sources are all loopback urls
  whose headers `BiliDashProxy` attaches itself, and the `httpHeaders` map it
  is handed must stay CRLF-free.
- **`_referer` must stay a compile-time constant** (`HttpString.baseUrl`).
  Building this string from user- or network-supplied text turns a workaround
  into a header-injection vulnerability. This is the one line in the file where
  that matters.
- **The value has to arrive through `setMediaHeader(referer:)`, not through its
  `headers:` map.** Only the named parameter populates `_referer`; a
  `headers: {'Referer': …}` entry lands in `_extraHeaders`, which the adaptive
  path never reads. `PlPlayerController._initPlayer()` uses the named parameter
  (`controller.dart:749`), so the video path is fine.

  `AudioPageController` uses the map instead, because it needs the Referer
  **per source**: a video's audio stream gets `referer: HttpString.baseUrl`
  (`audio/controller.dart:160`), while 音频区 sources are opened with the app
  user-agent and no Referer at all (`:301`, `:310`). mpv cannot clear a `referer`
  option once set, so a nullable map entry is the only way to express "omit it
  this time". That page is a no-op on Tizen today; an implementation must keep
  that per-source distinction and call `setMediaHeader(referer:)` before **each**
  `open()`, not once at construction. Getting it wrong fails silently — no
  exception, no Referer, just 403s.

## Verifying it

`debugPrint('[UA+REFERER] …')` fires on every adaptive open with the CRLF
escaped for readability. On a retail set `dlog` is disabled
(`log_enable:disabled`), so an attached debug run is the only way to see it:

```bash
flutter-tizen run -d <TV_IP>:26101 --dart-define=IS_TIZEN=true
```

Expected:

```
[UA+REFERER] Mozilla/5.0 (Macintosh; …) Safari/605.1.15\r\nReferer: https://www.bilibili.com
```

**Control test, run on an S90F / Tizen 9.0** — same build, same stock
`libdash.so` (sha1 `0823879e…`), only the concatenation removed:

| user-agent | result |
|---|---|
| with the smuggled Referer | every VOD plays |
| plain | every VOD hangs on the spinner, forever |

That is the whole proof of causation, and it is also exactly the symptom
reported in issue #2.

## The dead end that looks reachable

libdash *does* have an arbitrary-header path — `Curl::SetTokenHeader()` feeds a
whole raw header line to `curl_slist_append` and then to `CURLOPT_HTTPHEADER`.
It is not reachable from an app: it is driven by `,vxttoken=` inside the media
url, `dashengine::CDashEngine` exposes only `SetUserAgent`, and libdash's
adaptive-info vocabulary has no header key. Don't spend a second evening on it.

## What would break this

The smuggle depends on two things nobody promised us: that libcurl keeps
accepting CRLF in `CURLOPT_USERAGENT`, and that PlusPlayer keeps passing the
user-agent through unfiltered. A firmware update could close either. If VOD
starts 403ing again, check the `[UA+REFERER]` line first — if it still shows the
escaped `\r\n`, the smuggle is being filtered somewhere below Dart, and the
fallback is the binary patch reconstructed in
`docs/tizen-native-lib-forensics.md`.
