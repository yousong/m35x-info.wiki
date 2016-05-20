`struct bootinfo` definition taken from m35x kernel code `include/linux/bootinfo.h`

     33 struct bootinfo {
     34         u32             info_version;                   // 1/2/3/4/..
     35         struct          part_info part[32];             // partition layout, null terminal
     36         char            uboot_version[64];              // uboot string version
     37         char            build_variant[16];              // eng/user/oversea/..
     38         u8              not_signed_check;               // signed check, 0 means check the signature
     39         u8              board_version;                  // defined by ID1-3 GPIO pin
     40 };


Each `struct part_info` has 2 4-byte members: `start_sec` and `sec_count`.  Then we have the following `offsetof` info

    info_version        0
    part_info           4
    uboot_version       260 = 4 + 8 * 32
    build_variant       324 = 260 + 64
    not_signed_check    340 = 314 + 16
    board_version       341

`struct bootinfo` is most likely a partially initialized global variable in the source code.  Member `not_signed_check` and `board_version` will be detected at runtime.

`info_version` is `1` at the moment.

`part[]` content is detailed in [Partition-layout](https://github.com/yousong/m35x-info/wiki/Partition-layout).

`uboot_version` is a human-readable string like `U-Boot 2012.07-ged6d281 (Apr 11 2014) for M35X-W release`

`build_variant` will be available as `/proc/uboot_version`.  It will be used to decide which uboot to use when doing ota update.  See [Bootloader](https://github.com/yousong/m35x-info/wiki/Bootloader) for details

`not_signed_check`, the value of this field will be decided at runtime and uboot will check signature of recovery, kernel, etc. if this field is `0`

`board_version`, a 3-bit value decided by reading from 3 different gpio pins

## `board_version`

Bootloader

    # pull none
    s5p_gpio_set_pull(0x14000000, 4, 0)
    s5p_gpio_set_pull(0x14000000, 0, 0)
    s5p_gpio_set_pull(0x140000a0, 0, 0)

    # direction input
    s5p_gpio_cfg_pin(0x14000000, 4, 0)
    s5p_gpio_cfg_pin(0x14000000, 0, 0)
    s5p_gpio_cfg_pin(0x140000a0, 0, 0)

    # get value
    id1 = s5p_gpio_get_value(0x14000000, 4, 0)
    id2 = s5p_gpio_get_value(0x14000000, 0, 0)
    id3 = s5p_gpio_get_value(0x140000a0, 0, 0)

    board_version = (id3 << 2) | (id2 << 1) | id1

`arch/arm/mach-exynos/mach-m6x.c:m6x_init_board_version()` in m35x kernel code

## `not_signed_check`

Bootloader

    int val_not_signed_check() {
        char buf[1024];
        struct bootinfo *bi = (struct bootinfo *)0x43e27814;
        struct mmc *mmc = find_mmc_device(0);
        int start_sec;

        start_sec = bi.part_info[PART_PRIVATE].start_sec + 36
        mmc->block_read(0, start_sec, 2, buf)
        if (memcmp(buf, bi+1, 64)) {
            return 0;
        } else {
            # not_signed_check
            int v = *(int *)&buf[68];

            if (v >= 1) {
                return 1;
            } else {
                return 0;
            }
        }
    }

It's 128 'Z' in uboot .data section.  It's all zero in in `PART_PRIVATE`.  So it looks like `not_signed_check` will always have `0` assigned.

We can patch the call to an instruction like the following

    ➜  ~ rasm2 -a arm 'mov r0, #1'
    0100a0e3

## `is_system_locked()`

This check will be done before erasing/flashing from the uboot console.

    int is_system_locked() {
        char buf[1024];
        struct bootinfo *bi = get_bootinfo();
        struct mmc *mmc = find_mmc_device(0);
        int start_sec;

        if (!mmc) {
            printf("%s: Can't find MMC %d", __func__, 0);
            return 0;
        }

        start_sec = bi.part_info[PART_PRIVATE].start_sec + 34
        mmc->block_read(0, start_sec, 2, buf)
        if (memcmp(buf, bi+2, 64)) {
            return 0;
        } else {
            # system_locked
            int v = *(int *)&buf[68];

            if (v >= 1) {
                return 1;
            } else {
                return 0;
            }
        }
    }

## `security_check()`, `check_signature()`

`security_check()` is the 1st function called in `do_bootz()` and will stuck into a dead loop when the check fails.

	void security_check() {
		struct bootinfo *bi = get_bootinfo();
		if (bi->not_signed_check) {
            printf("signature check disabled, bootloader had been unlocked\n");
            return;
        }

        # kernel load address, kernel size
        if (mz_check_signature(0x40008000, 0x800000) != 0) {
            printf("Kernel Integrity check fail\nSystem Halt...");
            while(1);
        }
        printf("Kernel Integrity check success.\n");

        # rootfs load address, rootfs size
        # NOTE: ramdisk-uboot.img is of size 1MB, though it's 10MB defined in bi->part[PART_RAMDISK].sec_count
        if (mz_check_signature(0x42000000, 0x100000) != 0) {
            printf("rootfs Integrity check fail\n");
            while(1);
        }
        printf("rootfs Integrity check success.\n");
	}

    int mz_signature_done = 0;
    int mz_check_signature(char *data, int size) {
        char buf_cmd[64];
        int rv;

		struct bootinfo *bi = get_bootinfo();
		if (bi->not_signed_check) {
            printf("signature check disabled, bootloader had been unlocked\n");
            mz_signature_done = 1;
            return 0;
        }

        run_command("emmc open 0", 0);
        # movi read zero fwbl1 0 0x400000000
        sprintf(buf_cmd, "movi r z f 0 0x%x", 0x40000000);
        run_command(buf_cmd, 0);
        run_command("emmc close 0", 0);

        # SB23_CONTEXT is the same as SB20_CONTEXT with SB20_HMAC_SHA1_LEN == 32
        # Google for libsecureboot_u-boot_v23.txt and objdump -d it if we want to know the details
        rv = sb_check_signature((SB23_CONTEXT *)0x40003800, data, size-256, data+size-256, 256);
        if (rv != 0) {
            printf("Integrity check fail(0x%X)", rv);
            return -1;
        }

        mz_signature_done = 1;
        return rv;
    }
