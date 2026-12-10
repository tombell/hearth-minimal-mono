# hearth-minimal-mono

Minimal monochrome icons for the [Hearth](https://github.com/rudra-avatar/Hearth) launcher on rooted LG webOS TVs.

![Minimal Mono theme on Hearth](docs/preview.png)

`icons/` contains 160x160 white-on-transparent PNGs for monochrome tile styles. The original exported icons are kept in `icons-original/`.

## Package

```sh
zip -r minimal-mono.zip manifest.json icons wallpaper saver -x "*.DS_Store"
```

## Install

Copy the zip to the TV:

```sh
scp minimal-mono.zip root@<tv-ip>:/media/developer/themes/
```

Then in Hearth, open Settings > Look > Theme > Current theme and select `Minimal Mono`.
