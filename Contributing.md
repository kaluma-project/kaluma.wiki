Development Settings
====================

Required packages:
* __GNU ARM Toolchain__ (6-2017-q1-update) : https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads

```bsh
# macOS install example

# download gcc-arm-none-eabi
$ mkdir /usr/local/gcc-arm
$ tar -xjf gcc-arm-none-eabi-6-2017-q1-update-mac.tar.bz2 -C /usr/local/gcc-arm

# Update .zshrc (for Catalina) or .bash_profile
export PATH="/usr/local/gcc-arm/gcc-arm-none-eabi-6-2017-q1-update/arm-none-eabi/bin:/usr/local/gcc-arm/gcc-arm-none-eabi-6-2017-q1-update/bin:$PATH"

# Check install
$ arm-none-eabi-gcc --version
```

* __ST-Link tool__ : https://github.com/texane/stlink
* __CMake__
* __Node.js__ : https://nodejs.org

Recommended tools:
* Visual Studo Code: https://code.visualstudio.com/
* VSCode Extensions: C/C++, Native Debug, cpplint


C coding styles
===============

Follows the conventions from the [Google C/C++ style guide](https://google.github.io/styleguide/cppguide.html). Some keypoints and additional guidelines are enumerated below.

* Two spaces and no tabs for indentation.
* Directory and file names consists of lower cases `[a-z]`, numbers `[0-9]` and underscore `_`. (e.g. `events.h`, `repl_commands.c`).
* Function names consists of lower cases `[a-z]`, numbers `[0-9]` and underscore `_`. (e.g. `gpio_write`, `add_to_events`).
* Block bracing style follows [K&R Style](https://en.wikipedia.org/wiki/Indentation_style#K.26R).


