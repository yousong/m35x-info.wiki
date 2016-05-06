The following text describes info collected about bootloaders in Flyme OS 4.5.7A.cn.  Most likely they are also relevant and works for other versions of firmwares officially released.

## Flavours and versions

m35x comes with several flavours.

- Modem type: `wcdma`, `td-scdma`
- NFC chip: present or not present
- 2 release flavours: MEIZU is currently a company based in China and m35x is also available in oversea market.  So we have `user` and `oversea`
- Then we also have `eng` possibly for "engineering" purposes.

NFC functionality can be configured at runtime and is not relevant in the context of bootloader.  We have 6 flavours of bootloaders: 2 modem type * 3 flavour variants

## `bootloader.img`

`bootloader.img` in Flyme OS 4.5.6A.cn is of size 6MB containing 6 pieces of data for the eMMC boot area `/dev/block/mmcblk0boot0`.

Of courses, updater will detect the current device type and write only one of them to the boot area.  The steps are as the following:

1. Check the content of `/proc/uboot_version` which is populated by `bootinfo.build_variant`.  Take index0

		eng       0
		oversea   1
		user      2

2. Check modem type with `property_get("ro.meizu.hardware.modem", buf_modem, "wcdma)`. Take index1

		wcdma       index0
		td-scdma    index0+3

Then we have

	eng,wcdma         0
	oversea,wcdma     1
	user,wcdma        2
	eng,td-scdma      3
	oversea,td-scdma  4
	user,td-scdma     5

The analysis result of `updater` was also confirmed by contents in `bootloader.img`