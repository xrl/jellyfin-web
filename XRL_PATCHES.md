# XRL Jellyfin Web 12.3 candidate

Base: official `jellyfin/jellyfin-web` tag `v12.3` (`c06cb17b274c10f9015412305edb0afdc010ae7a`). Web package version: `12.3.0`; the official server/image tag is **`12.3`**, not `12.3.0`.

This source merge preserves the four deployed behaviors from `085d3c1b5fc9b011fb9d0cad5b286b99aa0f70ae`:

1. Conservative DTS detection; only explicit app or caller opt-in advertises DTS.
2. HDR fallback video ranges on HDR10-capable webOS, including DV-capable displays, while retaining upstream profiles.
3. webOS fMP4/CMAF HLS default, without overriding saved preferences or native capability guards.
4. Native webOS HLS no-progress watchdog: 12-second timeout, 30-second cooldown, at most three attempts per rolling ten minutes, stream recreation near current time; player stop/end/error/destroy cleanup and same-item retry-budget retention.

The ineffective `enableMkvProgressive` experiment is not carried. The new upstream webOS-25 MKV rule remains intact. These are source behaviors, **not** evidence of successful LG playback or production migration.

From v12.3-xrl.3, Home also shows New Releases for unwatched movies with premiere dates in the last 60 days. The row uses the signed-in viewer's library access and watch state and is hidden when empty.

## Optional iPhone compatibility audio

Set `XRL_JELLYFIN_HACKERY=1` when building to include **Compatibility: AAC Stereo** in the official Jellyfin iPhone app's title-page audio dropdown. Play or Resume with that choice requests HLS using the selected original track and keeps the video as a copy. The stock-server path requires remux permission, audio conversion permission where applicable, and an account with video encoding disabled. Choose an original track to use ordinary negotiation.

Local builds default to `0`. The release workflow checks both flag settings, and the disabled bundle excludes the optional iPhone module. The LG webOS patches are independent of this build setting.

## Release ritual (future, requires separate authorization)

On the exact tested release commit, use the `.nvmrc` Node 24/npm 11 toolchain and upstream lockfile; run `npm ci --no-audit`, lint, tests, and `npm run build:production`, then `node scripts/assert-lg-bundle.cjs` and `npm run escheck` (plus TypeScript checks). The bundle check only verifies patch markers; the source tests verify behavior. The tag-triggered release workflow validates `v12.3-xrl.N`, tests, builds `dist/` with unique `JELLYFIN_VERSION`, archives the *contents* at the tar root and publishes asset plus SHA-256. Publishing a tag triggers release: **do not tag or push until reviewed and approved**. Only after inspecting the released asset and checksum should the separately reviewed image recipe consume it with the official server `12.3` base, pin/verify actual ARM64 digest and inspect runtime/FFmpeg/assets. Never infer runtime patch level from project target framework.
