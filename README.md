# XAirDrop

Apple-device sharing through Xiaomi Share on the Xiaomi 15 series (Xiaomi 15 and Xiaomi 15 Ultra) running HyperOS 4. A KernelSU/SukiSU module by [Leekin2](https://github.com/Leekin2) and [mertcqnkld](https://github.com/mertcqnkld). No LSPosed or Xposed required.

**[Download XAirDrop 2.2 (code220)](https://github.com/Leekin2/XAirDrop/releases/tag/v2.2)**

Supported devices are **Xiaomi 15 (`dada`)** and **Xiaomi 15 Ultra (`xuanyuan`)** on HyperOS 4 with kernel `6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k` (verified on Xiaomi 15 Ultra `OS4.0.5.0.XOACNXM`). Both devices share the same SM8750 platform, kernel ABI, and `qca_cld3_peach_v2` WLAN stack.

Version 2.2 ports [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop) up through `2026.12.13.1` (`878154c`): built-in open-source OWL-based `xos_engine` (removing `libxos.so` and `libev.so`), Peer AST TX routing (`wonder_ast_override=Y`), 4096-byte WLAN RX buffers (`dp_rx_buffer_size=4096`), TX A-MSDU + VHT MCS 9, bundled `minstrel_ht` `mac80211.ko`, fixed `ksu_preinit` firmware selection, and hardened 8-stage automatic rollback on failure. The download is about 9.84 MiB.

**Status:** Clean `ksu_preinit` + live `v2.2` boot (`bound_api=10`, `wonder_ast_override=Y`, `dp_rx_buffer_size=4096`, `xairdrop_xos=running`), 22h+ uptime, and independent A-to-Z kernel/ABI/KCFI/userspace/script audits passed on Xiaomi 15 Ultra (`OS4.0.5.0.XOACNXM`). Real iPhone/Mac throughput with `v2.2`'s Peer AST path and physical Xiaomi 15 (`dada`) testing remain unverified. IPA offload remains disabled in this build.

## Usage

1. Keep original Xiaomi Share (Mi Share) installed.
2. Install `XAirDrop-2.2.zip` through KernelSU or SukiSU and reboot normally.
3. Enable Wi-Fi and Bluetooth, then open Mi Share's Apple-device receive screen (or tap the module's Action button).
4. Close the screen normally and verify that Wi-Fi stays connected.

[Release notes and compatibility](releases/2.2/README.md) · [Quick guide (EN)](releases/2.2/USAGE-EN.txt) · [Hızlı kılavuz (TR)](releases/2.2/KULLANIM-TR.txt) · [Previous v2.0 release](https://github.com/Leekin2/XAirDrop/releases/tag/v2.0)

## Support and credits

[@emcleek](https://t.me/emcleek) · [XApps for HyperOS](https://t.me/Xgooogle) · [HyperVoltron](https://t.me/HyperVoltron)

Credits include [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop), [seemoo-lab/owl](https://github.com/seemoo-lab/owl), [5ec1cff/injectrc](https://github.com/5ec1cff/injectrc), Qualcomm CLO WLAN, Google Wonder 3.6.5, [Weverses/OPAirDrop](https://github.com/Weverses/OPAirDrop), and Xiaomi components.
