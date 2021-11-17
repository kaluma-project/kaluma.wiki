# Build

Currently only Linux (Ubuntu) and macOS are possible for build.

### Prerequisite

- [GNU ARM Toolchain](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
- [CMake](https://cmake.org/)
- [Node.js](https://nodejs.org)
- [Python](https://www.python.org/)

### Setup repo

```sh
# clone repo
$ git clone https://github.com/kaluma-project/kaluma.git
$ cd kaluma

# init & update git submodules
$ git submodule update --init

# install npm modules
$ npm install
```

If you try to build `rp2` target's `pico` board, do below:

```sh
# init & update git submodules for pico-sdk
$ cd lib/pico-sdk
$ git subomdule update --init
$ cd ../..
```

### Build

Build using a `build.js` script:

```sh
$ node build --target=<TARGET> --board=<BOARD>
# ex) node build --target=rp2 --board=pico
# ex) node build (rp2-pico is default)
```

Alternatively use CMAKE:

```sh
$ mkdir build # if not exist
$ cd build
$ cmake .. -DTARGET=rp2 -DBOARD=pico
$ make
```

You can find binary files (`.uf2` or `.bin`) in `/build` folder.

To clean all builds:

```
$ node build --clean
```
