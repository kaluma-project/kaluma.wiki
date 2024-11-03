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
$ git submodule update --init --recursive

# install npm modules
$ npm install
```

If you try to build `rp2` target's `pico` board, do below:

```sh
# init & update git submodules for pico-sdk and others
$ git submodule update --init --recursive
```

### Build

Before to build, let's check all are installed properly:

```sh
$ arm-none-eabi-gcc --version # check gcc arm
$ python --version             # check python  
$ cmake --version              # check cmake
$ node --version               # check node.js
```

Build using a `build.js` script (all arguments are optional):

```sh
$ node build --target=<TARGET> --board=<BOARD> --modules=<MODULES>
# ex) node build (rp2-pico is default)
# ex) node build --target=rp2 --board=pico --modules="events;gpio;i2c;...;startup"
```

Alternatively use CMAKE:

```sh
$ mkdir build # if not exist
$ cd build
$ cmake ..
# or, you can specify parameters
# $ cmake .. -DTARGET=rp2 -DBOARD=pico -DMODULES=events;gpio;...;startup
$ make
```

You can find binary files (`.uf2` or `.bin`) in `/build` folder.

To clean all builds:

```
$ node build --clean
```
