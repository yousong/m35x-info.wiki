## `update.bin` for ota upgrade

In at least FlymeOS 4.5.7, it's `MzUpdate.apk`' will collect current firmware and device info and query remote server for new versions available.  The details was described in [m.py](https://github.com/yousong/m35x-info/blob/master/xref.py)

If the basename of download url ends with `.bin`, the firmware most likely is encrypted with aescrypt. 

## How was it decrypted

The decryption will be done by the `/sbin/recovery` binary in ramdisk of recovery mode.  The key for decryption will be fetched from recovery kernel with `syscall(0xf0066, buf_key)`.  That's a ARM-specific syscall number defined only in meizu recovery kernel.  This part of code is apparently not present in the m35x kernel code published by meizu.  See assembly analysis for details of how to get the key.

A utility [`mkmzupdate`](https://github.com/yousong/mkmzupdate) was written to do this encryption and decryption.
