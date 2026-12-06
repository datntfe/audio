# SavePet audio

Audio files used by the `savepet-video` plugin, published as individual files. No account and no zip needed: every file downloads directly with a plain HTTPS request.

Set: `audio-2026.12.05` (36 files, 5.8 MB). Paths mirror the plugin tree (`engine/assets/...`, `episodes/music/...`).

## Download one file

Always pin a commit, never `main`, so the bytes are deterministic:

```
https://raw.githubusercontent.com/datntfe/audio/<COMMIT>/<path>
curl -fLO https://raw.githubusercontent.com/datntfe/audio/<COMMIT>/engine/assets/sfx/pop.wav
```

`manifest.json` lists every file with `path`, `bytes`, `sha256` and `license`. Verify after download (`sha256sum`). The plugin does this itself: `node engine/tools/sync_audio.mjs` fetches each missing or mismatched file and checks its sha256.

## Licence and credits

All 36 files are SavePet's own work, synthesized by code (no third-party samples, no recordings, no AI-generated audio): free to use, no attribution required. Music was written with the MIT-licensed animation-studio instrument kit, (c) 2026 Afaq Rashid (MIT notice retained here).

| Group | Files | Origin |
|---|---|---|
| music | 9 | SavePet code synthesis |
| sfx | 24 | SavePet code synthesis |
| demo | 3 | SavePet code synthesis |

## Files

| Path | Bytes | SHA-256 |
|---|---|---|
| `engine/assets/music/motif-buon.mp3` | 58796 | `d0a97fa2c640bce1...` |
| `engine/assets/music/motif-hai.mp3` | 23084 | `0c945cb245a0f3b1...` |
| `engine/assets/music/motif-hook-ngan.mp3` | 7532 | `6de9629d0492caf2...` |
| `engine/assets/music/motif-hook.mp3` | 23084 | `4fe871fea31c7fe7...` |
| `engine/assets/music/motif-ket-ngan.mp3` | 13292 | `c1f6fa227279ec24...` |
| `engine/assets/music/motif-ket.mp3` | 63980 | `c3bdeb9c17f8d66d...` |
| `engine/assets/music/nhac_fantasy_96.mp3` | 633165 | `483471dd60ee385d...` |
| `engine/assets/music/nhac_nhay_120.mp3` | 670125 | `0b80417efc59fcd3...` |
| `engine/assets/music/nhac_ruot_duoi_144.mp3` | 562605 | `def0cb35a24157db...` |
| `engine/assets/sfx/beam.wav` | 76844 | `7865141c154d62b4...` |
| `engine/assets/sfx/block.wav` | 25964 | `bc50e8802163b917...` |
| `engine/assets/sfx/boing.wav` | 76844 | `05201a45ffb47dae...` |
| `engine/assets/sfx/boing2.wav` | 76844 | `9583e6851a10907c...` |
| `engine/assets/sfx/charge.wav` | 115244 | `628aafcbea88f07a...` |
| `engine/assets/sfx/ding.wav` | 96044 | `38af3c3694c7ca14...` |
| `engine/assets/sfx/dun2.wav` | 91244 | `695237b8008e2006...` |
| `engine/assets/sfx/freeze.wav` | 67244 | `f088ac1b9a622df8...` |
| `engine/assets/sfx/launch.wav` | 63004 | `bfdbfd2c5b7d7b59...` |
| `engine/assets/sfx/magic.wav` | 96044 | `b3bd2920fcfb5819...` |
| `engine/assets/sfx/magic_hit.wav` | 105646 | `b11be9de423beedb...` |
| `engine/assets/sfx/poof.wav` | 45164 | `f67e1221fcb855b1...` |
| `engine/assets/sfx/pop.wav` | 3884 | `a25bc6bb18f6d862...` |
| `engine/assets/sfx/punch.wav` | 48044 | `e5416a21c29edb05...` |
| `engine/assets/sfx/punch_big.wav` | 78764 | `c24e16b760f0cd0c...` |
| `engine/assets/sfx/riser.wav` | 145964 | `94a8a0410576b56d...` |
| `engine/assets/sfx/shield.wav` | 76844 | `e3aeb8e4ec7beabf...` |
| `engine/assets/sfx/splat.wav` | 67244 | `50a6616a9e5504b6...` |
| `engine/assets/sfx/sub.wav` | 67244 | `7d40e12fbf5d22e6...` |
| `engine/assets/sfx/swish.wav` | 17324 | `e47ec25666670552...` |
| `engine/assets/sfx/swish2.wav` | 32684 | `dc412d75b4c55fbd...` |
| `engine/assets/sfx/thud.wav` | 48044 | `216f01094b864e04...` |
| `engine/assets/sfx/twinkle.wav` | 86444 | `bf8a68c549823f20...` |
| `engine/assets/sfx/whoosh.wav` | 30764 | `7ea4f3f8e428e7c2...` |
| `episodes/music/nhac_fantasy_96.mp3` | 759789 | `0aa09585b804da90...` |
| `episodes/music/nhac_nhay_120.mp3` | 804141 | `7ea349e9f21a4ee9...` |
| `episodes/music/nhac_ruot_duoi_144.mp3` | 675117 | `2c122383a2999b32...` |

## Not in this repo

The plugin's other 16 audio files (Lyria-generated music and VieNeu voice lines) are not published here because their redistribution terms are not confirmed. The plugin fetches them from its fallback source.
