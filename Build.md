# Build

Currently only Linux (Ubuntu) and macOS are possible for build.

### Prerequisite

- [GNU ARM Toolchain](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads) (6-2017-q1-update)
- [Node.js](https://nodejs.org)
- [ST-Link tool](https://github.com/texane/stlink)
- [CMake](https://cmake.org/)

### Checkout repository

```sh
$ git clone https://github.com/kameleon-project/kameleon.git
$ cd kameleon
$ git submodule init
$ git submodule update
$ npm install
```

### Build

```sh
# build default target (kameleon-core)
$ make

# or specify target
$ make TARGET=kameleon-core
```

You can find `<TARGET_NAME>.elf`, `<TARGET_NAME>.bin` in `/build` folder.

### Flash

If you are using `kameleon-core` target, then flash as below:

```sh
$ make flash
# or
$ st-flash write build/kameleon.bin 0x8000000
```

### Connect via Terminal

You can use REPL via terminal program.

```sh
# Press RESET button on board

# for MacOS
$ screen /dev/tty.usbmodem? 115200

# or for Linux
$ sudo screen /dev/ttyACM? 115200

# To quit the screen session, press ctrl+a, k, y.
```
