# The akamai CDN option needs Bilibili's own url (`hdnts`)

*Why picking akamai in the CDN setting produces a 403 that looks exactly like the
missing Referer, why a fresh playurl never helps, and why the fix is one lookup.
Companion to `docs/tizen-tv-playback.md` §1a(i) — read that one first if VOD is
403ing and you have not yet ruled the Referer in or out.*

---

## Symptom

With the CDN setting on `akamai（Akamai海外）`, every VOD fails ~10 s after open
with PlusPlayer `Error: Streaming connection failed` — while the Referer is
demonstrably going out on the same open. Identical to the Referer-missing
symptom, and identical on every retry: a new playurl changes nothing.

## The measurement

Real signed playurl (`BV1KNNv6sEtF` / cid `40128481524`), `Range: bytes=0-1023`,
issued from a desktop with the normal UA:

| request | result |
|---|---|
| `baseUrl` (`upos-sz-mirrorcosov.bilivideo.com`), with Referer | `206`, `Server: nginx` |
| same, **no** Referer | `403`, `Server: nginx` ← this is what a Referer failure looks like |
| host rewritten to `upos-hz-mirrorakam.akamaized.net`, with Referer | `403`, `Server: AkamaiGHost` |
| same, **no** Referer | `403`, `Server: AkamaiGHost` — indistinguishable |
| the akamai url from `backupUrl`, **verbatim** | `206` |
| host-rewritten url **+ akamai's `hdnts` appended** | `206` |

The Referer changes nothing on akamai. The rejection happens at the Akamai edge,
before the request ever reaches Bilibili's origin — so before any anti-hotlink
check exists to fail.

## Cause

The `upos-*.bilivideo.com` mirrors all validate the same `upsig`/uparams, which
is why rewriting only the host works across that family.
`upos-hz-mirrorakam.akamaized.net` additionally sits behind **Akamai token
auth**: its url carries an extra `hdnts=exp=<unix>~hmac=<64 hex>` (~2 h lifetime)
HMACed with a secret only Bilibili holds. Rewriting a `bilivideo.com` url's host
keeps the path and query it had — which never contained `hdnts` — so the edge
answers with its own `Access Denied` page.

The last row of the table is the precise boundary: with `hdnts` restored, the
*cosov* `upsig` and `os=cosovbv` sail through the akamai edge and origin alike.
`hdnts` is the only missing piece, and it cannot be minted client-side.

## Fix

The url that works is already in the same list. `playUrls` is `baseUrl` followed
by every `backupUrl` (`lib/models/video/play/url.dart`), and the API issues an
akamai entry there with its own `upsig`, `os=akam` **and** `hdnts`.
`getCdnUrl` returned on the first `_mirrorRegex` hit — in practice `baseUrl` —
so it discarded that entry and manufactured a broken url instead, on every single
playback. That is why retrying, or waiting out the token, never helped: the
rewritten url had no token to expire.

`VideoUtils.getCdnUrl` now scans `urls` for one already on the selected host and
returns it verbatim, falling back to host-rewriting when the API issued none.
Two guards keep the rest of the behaviour identical:

- **`host != null`** — `CDNService.baseUrl`/`backupUrl` carry no host because they
  mean "don't switch CDN"; they must not be intercepted here.
- **`!(isAudio && disableAudioCDN)`** — the "audio doesn't follow the CDN setting"
  preference still wins.

## Notes

- **Not Tizen-specific.** `lib/utils/video_utils.dart` is upstream code and the
  403 is server-side, so any client that picks akamai from the dropdown hits it.
- `lib/tv/widgets/cdn_speed_test.dart` routes through the same helper, so the
  speed test was timing a url that could only ever 403.
- If the API returns **no** akamai `backupUrl` (it is region/account dependent),
  akamai stays unreachable and the code falls back to the old rewrite — no worse
  than before, but check that before blaming this change.
