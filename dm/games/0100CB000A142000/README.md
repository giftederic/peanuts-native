# Phoenix Wright: Ace Attorney Trilogy (`0100CB000A142000`)

Update 1.1.0 (`v196608`) over the base game, Nintendo SDK 5.5.0, Unity 2017.4.8f1 (IL2CPP) on NVN. The profile is adapted from [nxnative](https://github.com/seedds/nxnative/tree/924c55ab992f435b337d79b06f4272b6b472cb35/dm/games/0100CB000A142000).

## Status

**Provisional.** The first Phoenix Wright case reached its opening after starting a new game. The runtime reported about 60 game frames per second. A transient visual glitch was seen on the first-run update notice.

## Tested on

- Retroid Pocket 6, Snapdragon 8 Gen 2 (Adreno 740).
- Qualcomm system Vulkan driver (69e13475cb).
- Peanut Usagi development APK and a Windows-built Android pack. The device run predates the rebase to Peanuts Native `dev`.

## Builds

See [game.tsv](game.tsv) for the module build IDs. The device logged main build `c5b5d28842207c47bd0fc97137e5e75f` for update 1.1.0.

## Graphics and memory

The development PC split used a local Unity 2017.4.8f1 stripped-type-tree layout. The profile contains the resulting shader metadata. Reproducing the split with unmodified upstream tools is still open.

## Open

- Repeat the Android run with an APK built from this branch, and test Turnip.
- Verify later gameplay and add a recorded smoke route.
- Add the Fast Prepare shader file list and compare full and targeted split outputs.
