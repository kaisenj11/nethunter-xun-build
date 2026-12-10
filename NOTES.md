# NetHunter kernel for Xiaomi Redmi Pad SE (xun)

Built from iDead-Project/ai-kernel_xiaomi_xun_5.15 (branch ai-kernel),
GKI 5.15 android13, for HyperOS build AQ3A.240829.003 / OS2.0.209.0.VMUMIXM.

## Matches
- ROM/base: HyperOS (Android 15) on Redmi Pad SE (codename xun, model 23073RPBFL).
- Kernel: 5.15.178-android13-8, aarch64.

## If you pick a different ROM
- Rebuild against that ROM's kernel source and defconfig.
- Re-check CONFIG_CFG80211/CONFIG_MAC80211 and HID gadget options.
- Rebuild any external Wi-Fi driver modules against the new kernel.

## Flash later (do not flash now)
- AnyKernel3 zip: flash via recovery sideload, or extract and fastboot flash boot boot.img.
- Plain boot.img: fastboot flash boot NetHunter-xun-5.15-<date>.img
- Keep a stock boot.img backup before flashing.
