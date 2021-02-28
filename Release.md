Release Process
===============

1. Set version name `KALUMA_VERSION` in `/include/kaluma_config.h`.
   - [Semver](https://semver.org/) should be used for version name. (e.g. `1.0.0-beta.1`, `1.0.0`, `1.1.0`, ...)
2. Build all binaries (**.uf2**, **.bin**) for all [official targets](Supported-Targets). (e.g. **rpi-pico**).
3. Push all commits.
4. Check corresponding **milestone** and **project board** is 100% done, and close it.
5. Create a release in Github repository.
   - Tag name: e.g.) `v1.0.0`
   - Release name: e.g.) `1.0.0`
   - Enter release note.
   - Attach **.uf2**, **.bin** for all targets (e.g. `rpi-pico.uf2`)
6. Notify the new release

## Release assets

All compiled binaries for all target boards should be uploaded as release assets. The unique identifier should be used for the asset file names. (ID of Raspberry Pi Pico is `rpi-pico`, so the asset file name is `rpi-pico.uf2`)
