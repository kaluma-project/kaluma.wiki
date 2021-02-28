# Project Internal

## Overall architecture

Kaluma has a layered architecture like below:

```
+----------------------------------+
| Builtin JS Modules               | # event, i2c, pwm, spi, uart, ... (src/modules/*)
+----------------------------------+
| Core Runtime                     | # Event I/O, JavaScript Engine, REPL, ... (src/*.c)
+----------------------------------+
| Hardware Neutral Interface       | # system.h, gpio.h, uart.h, ... (include/port/*.h)
+----------------------------------+
| Hardware Specific Implementation | # system.c, gpio.c, uart.c, ... (targets/*)
+----------------------------------+
```

## Repository structure

```
+ lib               # Libraries
+ include           # C Headers
  + port            # Hardware neutral interfaces
+ src               # C Implementations
  + gen             # Generated source files (DOT NOT EDIT)
  + modules         # JavaScript native modules
    + <module>      
+ targets           # Hardware specific implementations
  + <target>
+ tools             # Build tools
```

## Porting to a new hardware

To port to a new hardware, HNI (Hardware neutral interfaces - `/include/port/*.h`) should be implemented.

1. Create a folder in `targets/<target-name>` (e.g. `targets/esp32`).
2. Implement all header files in `include/port/*.h` into `targets/<target-name>/src/*.c`.
3. Create a CMAKE file `target.cmake`.
4. Put required libraries in `lib`.

## Entry point

`src/main.c` is the entry point.
