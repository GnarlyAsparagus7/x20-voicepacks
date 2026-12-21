# X20 voice packs

Custom voice packs for Xiaomi Robot Vacuum X20+ (`xiaomi.vacuum.c102gl`).

## Working packs (Dreame-format Ogg Vorbis)
All packs contain 594 unpadded `.ogg` files (`0.ogg`–`694.ogg`, no `./` prefix), 16 kHz mono 56 kbps Vorbis.

- **`starwars_r2d2_curated.tar.gz`** *(recommended, `R2D5`)* — 155 key Dreame events explicitly mapped by audio feature analysis (pitch contour, duration, energy) across the 22 unique R2-D2 clips: iconic 4.8s boot sequence, upbeat sweeps for cleaning/completion, classic rising whistle on Locate (`45.ogg`), short acks for pause/locks, low groans for warnings, falling droops for stuck/errors/shutdown.
  - URL: `https://raw.githubusercontent.com/GnarlyAsparagus7/x20-voicepacks/main/starwars_r2d2_curated.tar.gz`
  - MD5: `ea57ebb2d58d0887527c298a7609f04c`
  - Size: `2692704` bytes
- **`starwars_r2d2_ogg.tar.gz`** (`R2D4`) — first working Ogg Vorbis conversion (simple cycled mapping).
  - URL: `https://raw.githubusercontent.com/GnarlyAsparagus7/x20-voicepacks/main/starwars_r2d2_ogg.tar.gz`
  - MD5: `8e6f99822d10ee24e61ddc056f922355`
  - Size: `2562865` bytes

## Legacy pack
- `starwars_r2d2.tar.gz` — older 16 kHz mono 16 kbps MP3 pack (`./003.mp3`–`./364.mp3`). Downloads with `state: success` but plays silent on X20+.
