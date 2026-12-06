# XAirDrop

Apple-device sharing through Xiaomi Share on the Xiaomi 15 series (Xiaomi 15 and Xiaomi 15 Ultra) running HyperOS 4. A KernelSU/SukiSU module by [Leekin2](https://github.com/Leekin2) and [mertcqnkld](https://github.com/mertcqnkld). No LSPosed or Xposed required.

**[Download XAirDrop 2.0 (code200)](https://github.com/Leekin2/XAirDrop/releases/tag/v2.0)**

Supported devices are **Xiaomi 15 (`dada`)** and **Xiaomi 15 Ultra (`xuanyuan`)** on HyperOS 4 with kernel `6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k` (verified on Xiaomi 15 Ultra `OS4.0.5.0.XOACNXM`). Both devices share the same SM8750 platform, kernel ABI, and `qca_cld3_peach_v2` WLAN stack.

Version 2.0 moves to the open-sourced [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop) native Wonder 1.6.5 (API10) + REO RX + MCC architecture with bundled `minstrel_ht` `mac80211.ko`, native C++ `xos_bridge` / `injectrc` / `fw_select`, and automatic stock fallback on failure. The download is about 9.85 MiB.

**Status:** Live boot, API10 binding, `xos_bridge --probe`, and a 5-second RF runtime test passed on Xiaomi 15 Ultra (`OS4.0.5.0.XOACNXM`). Real iPhone discovery, bidirectional transfers, transfer speed, and physical Xiaomi 15 (`dada`) testing remain unverified. IPA offload remains disabled in this build.

## Usage

1. Keep original Xiaomi Share (Mi Share) installed.
2. Install `XAirDrop-2.0.zip` through KernelSU or SukiSU and reboot normally.
3. Enable Wi-Fi and Bluetooth, then open Mi Share's Apple-device receive screen (or tap the module's Action button).
4. Close the screen normally and verify that Wi-Fi stays connected.

[Release notes and compatibility](releases/2.0/README.md) · [Quick guide (EN)](releases/2.0/USAGE-EN.txt) · [Hızlı kılavuz (TR)](releases/2.0/KULLANIM-TR.txt) · [Previous v1.2.1-test release](https://github.com/Leekin2/XAirDrop/releases/tag/v1.2.1-test)

## Support and credits

[@emcleek](https://t.me/emcleek) · [XApps for HyperOS](https://t.me/Xgooogle) · [HyperVoltron](https://t.me/HyperVoltron)

Credits include [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop), [5ec1cff/injectrc](https://github.com/5ec1cff/injectrc), Qualcomm CLO WLAN, Google Wonder 3.6.5, [Weverses/OPAirDrop](https://github.com/Weverses/OPAirDrop), and Xiaomi components.
