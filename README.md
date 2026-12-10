# Hearth — Minimal Mono

A minimal monochrome icon theme for [Hearth](https://github.com/rudra-avatar/Hearth) on LG webOS TVs.

## Contents

- `manifest.json` — Hearth theme manifest (`Minimal Mono`)
- `icons/` — 28 minimal white-on-transparent `160×160` PNG icons designed for monochrome styling
- `icons-original/` — Backup of the original exported webOS app icons
- `wallpaper/` — Theme wallpaper
- `saver/` — Screen saver video

## Packaging

Hearth requires `manifest.json` at the root of the zip and rejects unsupported files like `.DS_Store`:

```bash
zip -r minimal-mono.zip manifest.json icons wallpaper saver -x "*.DS_Store"
```

## Installing

1. Copy `minimal-mono.zip` to `/media/developer/themes/` on your rooted TV:
   ```bash
   scp minimal-mono.zip root@<TV-IP>:/media/developer/themes/
   ```
2. On the TV, open **Hearth → Settings → Look → Theme → Current theme**, press **OK**, and select **Minimal Mono**.
