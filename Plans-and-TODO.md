## Ways to run our own code

1. Use `eng` or `oversea` uboot
2. Patch `user` uboot

TODO:

1. How TrustZone works.  What will happen if we missed this part

## Publish scripts and annotated assemly

Main system

1. DONE. How did it decide to download `update.bin` or `update.zip`
2. DONE. When was it decrypted
3. DONE. How the downloaded firmware was verified
4. DONE. How the main system communicates with bootloader and recovery

Bootloader

1. DONE. Tool for unpacking and packing firmwares ([mkmzupdate](https://github.com/yousong/mkmzupdate))
2. DONE. Tool for annotating assembly output with .rodata xref
3. DONE. Tool for manipulating firmware files
4. DONE. Assembly code of uboot2

Recovery

5. DONE. Assembly code of updater-binary
6. Assembly code of machine_match

## Make a firmware

Possible choices

1. Chromium OS
2. Fedora

Failsafe: boot into recovery from U-Boot and make fixup from there

Key functions and features

0. Display and touch control
1. WiFi connection
2. big.LITTLE arch and 8 cores
3. Media play
4. Camera