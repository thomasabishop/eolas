---
tags:
  - micro-controllers
  - C
  - ESP32
  - ESP-IDF
---

> The ESP-IDF is the SDK, provided by Expressif, for programming the ESP32 with
> C and C++.

> Ensure you are a member of the `uucp` group so that you have serial access,
> using `usermod -a -G uucp $USER`

## Installation

```sh
yay -Sy esp-idf
```

## Pre-requisites:

```txt
To use ESP-IDF:

1. Run /opt/esp-idf/install.sh to install ESP-IDF to ~/.espressif.
   You only have to do this once after installing or upgrading
   the esp-idf package.

2. Run `source /opt/esp-idf/export.sh` to add idf.py and idf_tools.py
   to your current PATH. You will have to do this in every terminal
   where you want to use ESP-IDF. Alternatively, you can add
   "source /opt/esp-idf/export.sh" to ~/.bashrc or the equivalent for
   your shell to load ESP-IDF automatically in all terminals.
```

Must run

```sh
. /opt/esp-idf/export.sh
```

In any terminal where you want to compile to the device.

![](img/esp-32-shell-confirmation.png)

## Compilation/flashing process

To demonstrate compilation, I have copied one of the demo projects provided:

```sh
 cp -r /opt/esp-idf/examples/get-started/hello_world .
```

### Initialise the project

To initialise the project, run:

```sh
idf.py set-target esp32
```

> Python is used as the client for automated processes/bootstrapping etc, even
> though the code that runs on the device is written in C.

### Check ESP32 is registered as connected to computer you are programming on

Check that ESP32 is registered as connected (after plugging in);

```sh
lsusb
```

Current device listed as `ID 10c4:ea60 Silicon Labs CP210x UART Bridge`

> `Silicon Labs CP210x` is the USB-to-serial chip on the ESP32 board

Then run:

```sh
ls /dev/ttyUSB*
```

It should return something like:

```
crw-rw---- 1 root uucp 188, 0 Dec 15 17:57 /dev/ttyUSB0
```

> `/dev/ttyUSB*` is the serial port. The `c` access permission stands for
> 'character' since serial ports send data one byte at a time and a byte is a
> character

### Compile

```sh
idf.py build
```

### Flash to the device

```sh
idf.py flash
```

Example output:

```txt
Serial port /dev/ttyUSB0
Connecting....
Chip is ESP32-D0WD-V3 (revision v3.1)
Features: WiFi, BT, Dual Core, 240MHz, VRef calibration in efuse, Coding Scheme None
Crystal is 40MHz
MAC: d4:e9:f4:bd:d2:b4
Uploading stub...
Running stub...
Stub running...
Changing baud rate to 460800
Changed.
Configuring flash size...
Flash will be erased from 0x00001000 to 0x00007fff...
Flash will be erased from 0x00010000 to 0x00036fff...
Flash will be erased from 0x00008000 to 0x00008fff...
SHA digest in image updated
Compressed 26240 bytes to 16502...
Writing at 0x000075e4... (100 %)
Wrote 26240 bytes (16502 compressed) at 0x00001000 in 0.7 seconds (effective 304.9 kbit/s)...
Hash of data verified.
Compressed 156096 bytes to 85495...
Writing at 0x000348a3... (100 %)
Wrote 156096 bytes (85495 compressed) at 0x00010000 in 2.2 seconds (effective 564.2 kbit/s)...
Hash of data verified.
Compressed 3072 bytes to 103...
Writing at 0x00008000... (100 %)
Wrote 3072 bytes (103 compressed) at 0x00008000 in 0.0 seconds (effective 632.0 kbit/s)...
Hash of data verified.

Leaving...
Hard resetting via RTS pin...
Done
```

### Monitor program execution

Use

```sh
idf.py -p /dev/ttyUSB0 monitor
```

To monitor to execution of the program running on the device.

The 'Hello World' example just logs some specs and then restarts in a loop.

```txt
Hello world!
This is esp32 chip with 2 CPU core(s), WiFi/BTBLE, silicon revision v3.1, 2MB external flash
Minimum free heap size: 306072 bytes
Restarting in 10 seconds...
```

### Clean the build cache

```sh
idf.py fullclean
```
