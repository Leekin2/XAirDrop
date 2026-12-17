# XAirDrop 2.2 (code220)

## What's new since v2.0

- **Open-source AWDL engine (`xos_engine`):** Replaces Xiaomi's closed `libxos.so` and `libev.so` with an open-source AWDL engine built directly into `xos_bridge` (from [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop) and [seemoo-lab/owl](https://github.com/seemoo-lab/owl)). Faster Apple device discovery, cleaner disconnect behavior, and 5 GHz Wi-Fi channel sharing.
- **Faster transfer architecture (MiAirDrop `2026.12.13.1` port):**
  - Routes AirDrop data frames through the Apple peer entry (`wonder_ast_override=Y`) for much higher throughput.
  - Enables **TX A-MSDU** packet aggregation and **VHT MCS 9** firmware rate adaptation.
  - Raises WLAN receive buffers to **4096 bytes** automatically at boot (without touching `/vendor`) so large Apple frames arrive intact.
- **Updated `wonder.ko`:** Fixes peer station setup and rate parsing, passes large A-MSDU receive frames cleanly, and prevents unload hangs.
- **Boot & recovery fixes:**
  - Fixed KernelSU/SukiSU `preinit` firmware selection so it runs cleanly on boot.
  - Added airplane-mode-safe Wi-Fi handling, full automatic rollback on failure, and live status output in the module's Action button.
- **Download size:** ~9.84 MiB (`10,313,934` bytes).

## Verification

- Verified on **Xiaomi 15 Ultra (`xuanyuan`) — HyperOS `OS4.0.5.0.XOACNXM`** (`6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k`, stock Mi Share `5.5.1`): clean `preinit` boot, firmware `200c002e`, API10 binding, `wonder_ast_override=Y`, 4096-byte RX buffers, 22h+ continuous uptime, and full ABI/KCFI/script checks passed.
- **Not yet tested on hardware:** Live iPhone/Mac transfer speed on `v2.2`'s new peer-routing path and physical **Xiaomi 15 (`dada`)** testing remain unverified. IPA offload remains disabled (`n`).

## Installation

1. Keep original Xiaomi Share (Mi Share) installed (no LSPosed/Xposed required).
2. Install `XAirDrop-2.2.zip` in KernelSU or SukiSU and reboot normally.
3. Enable Wi-Fi and Bluetooth, then open Mi Share's Apple-device receive screen (or tap the module's Action button).
4. Close the screen normally and check that Wi-Fi stays connected.

If anything goes wrong, disable the module in KernelSU/SukiSU and reboot. Logs: `/data/adb/modules/xairdrop/state/controller.log`.

ZIP SHA256: `a8f932b565a407a80c784c7b62dc1508b7a32e0fe5c0ffb203e949715b692490`

By [Leekin2](https://github.com/Leekin2) and [mertcqnkld](https://github.com/mertcqnkld). Credits: [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop), [seemoo-lab/owl](https://github.com/seemoo-lab/owl), [5ec1cff/injectrc](https://github.com/5ec1cff/injectrc), Qualcomm CLO WLAN, Google Wonder 3.6.5, [Weverses/OPAirDrop](https://github.com/Weverses/OPAirDrop), and Xiaomi components.
