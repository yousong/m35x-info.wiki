## General info

m35x uses eMMC as the main storage.  eMMC spec divides the storage as boot area and user area.

The boot area will be available in recovery mode as `/dev/block/mmcblk0boot0`.  That boot area of size at least 1MB and contains bl1, bl2, uboot, tzsw code.

The user area is partitioned with 2 schemes.  First there sits at the first sector of this area a DOS-style partition table.  They define 4 partitions `/dev/block/mmcblk0p[1-4]` each for `/system`, `/cache`, `/userdata`, `/custom`.  Then we also have additional partition info passed from uboot through arm ATAG mechanism.  These are partitions for kernel, ramdisk, recovery, logo, device-unique private info, etc.

Partitions defined by uboot actually sits before those for `/system`, `/cache`, etc. though they take names starting with `/dev/block/mmcblk0p5`.  Most of these partitions (except `PART_REV_PRI`) are only visible in recovery mode.

## MX3 Flyme OS 4.5.7.1A.cn

### boot area

	byte_offset		sector_offset		name
	0000			0			bl1		encrypted signed, code not available
	3c00			30			bl2		signed, SPL, code not available
	7c00			62			uboot
	59c00			718			tzsw		signed, code not available
									a library, called with `smc`

### user area
The following is a partition layout for `/system`, `/cache` etc.  The table are parsed by `block/partitions/check.c:check_partition()`

	start_sec		sec_count		mount_point		block_cnt
	60000			300000			/system			1/2
	360000			100000			/cache
	560000			17fa000			/userdata
	460000			100000			/custom

The following is a dump of `struct bootinfo` extract from the 2nd uboot of `bootloader.img`.  `part 0` in the table will be available as `/dev/mmcblk0p5` in recovery mode.  See `drivers/mmc/card/block.c:init_extra_partition()` for details

	info_version: 1
	uboot_version: U-Boot 2012.07-ged6d281 (Apr 11 2014) for M35X-W release
	build_variant: user
	not_signed_check: 0
	board_version: 0
	part  0: start_sec:      1263 (     4ef), sec_count:     20480 (    5000)
	part  1: start_sec:     21743 (    54ef), sec_count:     20480 (    5000)
	part  2: start_sec:     42223 (    a4ef), sec_count:     40960 (    a000)
	part  3: start_sec:     83183 (   144ef), sec_count:     40960 (    a000)
	part  4: start_sec:    124143 (   1e4ef), sec_count:     40960 (    a000)
	part  5: start_sec:         1 (       1), sec_count:       256 (     100)
	part  6: start_sec:    165103 (   284ef), sec_count:        16 (      10)
	part  7: start_sec:       273 (     111), sec_count:         2 (       2)
	part  8: start_sec:    165119 (   284ff), sec_count:     40960 (    a000)
	part  9: start_sec:    206079 (   324ff), sec_count:     40960 (    a000)
	
	part  0: byte_offset:    646656 (   9de00), byte_count:  10485760 (  a00000)
	part  1: byte_offset:  11132416 (  a9de00), byte_count:  10485760 (  a00000)
	part  2: byte_offset:  21618176 ( 149de00), byte_count:  20971520 ( 1400000)
	part  3: byte_offset:  42589696 ( 289de00), byte_count:  20971520 ( 1400000)
	part  4: byte_offset:  63561216 ( 3c9de00), byte_count:  20971520 ( 1400000)
	part  5: byte_offset:       512 (     200), byte_count:    131072 (   20000)
	part  6: byte_offset:  84532736 ( 509de00), byte_count:      8192 (    2000)
	part  7: byte_offset:    139776 (   22200), byte_count:      1024 (     400)
	part  8: byte_offset:  84540928 ( 509fe00), byte_count:  20971520 ( 1400000)
	part  9: byte_offset: 105512448 ( 649fe00), byte_count:  20971520 ( 1400000)

Enum defs in `include/linux/bootinfo.h`.

	enum {
	    PART_KERNEL = 0,
	    PART_RAMDISK,
	    PART_RECOVERY,
	    PART_LOGO,
	    PART_PARAM,
	    PART_PRIVATE,
	    PART_BAT_MODEL,
	    /* recovery private data partition */
	    PART_REC_PRIV,
	    PART_RESERVED1,
	    PART_RESERVED2,
	    PART_MAX,
	};

`adb shell` output

	shell@mx3:/ $ cat /proc/partitions
	major minor  #blocks  name

	 179        0   15388672 mmcblk0
	 179        1    1572864 mmcblk0p1
	 179        2     524288 mmcblk0p2
	 179        3   12570624 mmcblk0p3
	 179        4     524288 mmcblk0p4
	 259        0          1 mmcblk0p12					// 5 + PART_REC_PRIV = 12
	shell@mx3:/ $ mount
	rootfs / rootfs ro,relatime 0 0
	tmpfs /dev tmpfs rw,nosuid,relatime,mode=755 0 0
	devpts /dev/pts devpts rw,relatime,mode=600 0 0
	proc /proc proc rw,relatime 0 0
	sysfs /sys sysfs rw,relatime 0 0
	none /acct cgroup rw,relatime,cpuacct 0 0
	none /sys/fs/cgroup tmpfs rw,relatime,mode=750,gid=1000 0 0
	tmpfs /mnt/asec tmpfs rw,relatime,mode=755,gid=1000 0 0
	tmpfs /mnt/obb tmpfs rw,relatime,mode=755,gid=1000 0 0
	none /dev/cpuctl cgroup rw,relatime,cpu 0 0
	/dev/block/by-name/system /system ext4 ro,relatime,data=ordered 0 0
	/dev/block/by-name/cache /cache ext4 rw,nosuid,nodev,noatime,nomblk_io_submit,errors=panic,data=ordered 0 0
	/dev/block/by-name/userdata /data ext4 rw,nosuid,nodev,noatime,nomblk_io_submit,noauto_da_alloc,errors=panic,data=ordered 0 0
	/dev/block/by-name/custom /custom ext4 ro,relatime,norecovery 0 0
	debugfs /sys/kernel/debug debugfs rw,relatime 0 0
