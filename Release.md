Release Process
===============

1. Set version name `KAMELEON_VERSION` in `/include/kameleon_config.h`.
   - [Semver](https://semver.org/) should be used for version name. (e.g. `1.0.0-beta.1`, `1.0.0`, `1.1.0`, ...)
2. Build all binaries (**.bin**, **.hex**) for all [official targets](Supported-Targets). (e.g. **kameleon-core**).
3. Push all commits.
4. Check corresponding **milestone** and **project board** is 100% done, and close it.
5. Create a release in Github repository.
   - Tag name: e.g.) `v1.0.0`
   - Release name: e.g.) `1.0.0`
   - Enter release note.
   - Attach **.bin**, **.hex** for all targets (e.g. `kameleon-core.bin`, `kameleon-core.hex`)
6. Notify the new release
   - [Forum](https://spectrum.chat/kameleon/general)
   - [Facebook](https://www.facebook.com/kameleonjs)

## Release assets

All compiled binaries for all Kameleon-compatible boards should be uploaded as release assets. The unique identifier should be used for the asset file names. (ID of Kameleon Core is `kameleon-core`, so the asset file name for Kameleon Core board is `kameleon-core.bin` and `kameleon-core.hex`)

## DFU in macOS

- Install [`dfu-util`](http://dfu-util.sourceforge.net/)

```sh
$ brew install dfu-util
```

- Connect board in DFU mode (BOOT0 -> 3V3)
- Upload .dfu file. ([ref](http://dfu-util.gnumonks.org/dfuse.html))

```sh
% dfu-util -a 0 -D kameleon-1.0.0.dfu
```
