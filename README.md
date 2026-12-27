# XAirDrop

Apple-device sharing through Xiaomi Share on the Xiaomi 15 series (Xiaomi 15 and Xiaomi 15 Ultra) running HyperOS 4. A KernelSU/SukiSU module by [Leekin2](https://github.com/Leekin2) and [mertcqnkld](https://github.com/mertcqnkld). No LSPosed or Xposed required.

**[Download XAirDrop 2.2 (code220)](https://github.com/Leekin2/XAirDrop/releases/tag/v2.2)**

[![GitHub Sponsors](https://img.shields.io/badge/GitHub_Sponsors-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Leekin2)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy_Me_a_Coffee-FFDD00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/leekin)

Supported devices are **Xiaomi 15 (`dada`)** and **Xiaomi 15 Ultra (`xuanyuan`)** on HyperOS 4 with kernel `6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k` (verified on Xiaomi 15 Ultra `OS4.0.5.0.XOACNXM`).

Version 2.2 integrates [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop) up to `2026.12.13.1`: a built-in open-source AWDL engine (`xos_engine`, removing `libxos.so` and `libev.so`), peer AST TX routing, 4096-byte WLAN RX buffers, TX A-MSDU + VHT MCS 9, fixed KernelSU/SukiSU `preinit`, and automatic stock rollback on failure (~9.84 MiB).

**Status:** Clean `preinit` boot, API10 binding, 4096-byte RX buffers, peer AST routing active, and 22h+ uptime verified on Xiaomi 15 Ultra (`OS4.0.5.0.XOACNXM`). Live iPhone/Mac speed with `v2.2`'s peer-routing path and physical Xiaomi 15 (`dada`) testing remain unverified. IPA offload remains disabled.

## Usage

1. Keep original Xiaomi Share (Mi Share) installed.
2. Install `XAirDrop-2.2.zip` through KernelSU or SukiSU and reboot normally.
3. Enable Wi-Fi and Bluetooth, then open Mi Share's Apple-device receive screen (or tap the module's Action button).
4. Close the screen normally and verify that Wi-Fi stays connected.

[Release notes and compatibility](releases/2.2/README.md) · [Quick guide (EN)](releases/2.2/USAGE-EN.txt) · [Hızlı kılavuz (TR)](releases/2.2/KULLANIM-TR.txt) · [Previous v2.0 release](https://github.com/Leekin2/XAirDrop/releases/tag/v2.0)

## Support and credits

[@emcleek](https://t.me/emcleek) · [XApps for HyperOS](https://t.me/Xgooogle) · [HyperVoltron](https://t.me/HyperVoltron)

XAirDrop is free. If it helps you, you can support [Leekin2](https://github.com/Leekin2). It is entirely optional.

<a href="https://github.com/sponsors/Leekin2"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" height="36"></a> <a href="https://buymeacoffee.com/leekin"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" height="36"></a>

Credits: [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop), [seemoo-lab/owl](https://github.com/seemoo-lab/owl), [5ec1cff/injectrc](https://github.com/5ec1cff/injectrc), Qualcomm CLO WLAN, Google Wonder 3.6.5, [Weverses/OPAirDrop](https://github.com/Weverses/OPAirDrop), and Xiaomi components.
