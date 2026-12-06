# XAirDrop 2.0 (code200)

## Changes since v1.2.1-test (code155)

- **Native Wonder 1.6.5 (API10) provider & REO RX port:** Rebuilt on the open-sourced [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop) architecture and ported to the Xiaomi 15 series 6.6.118 WLAN tree (`xuanyuan-v-oss`). Includes normal REO RX (`dp_wonder_rx_reo_msdu`), native peer/schedule handling, multi-channel concurrency (`wonder_allow_mcc=Y`), and a local No-DT component publisher so stock `cnss2.ko` stays untouched.
- **Xiaomi 15 series support (`dada` & `xuanyuan`):** Updated installer checks and KernelSU/SukiSU metadata to support both **Xiaomi 15 (`dada`)** and **Xiaomi 15 Ultra (`xuanyuan`)** on HyperOS 4 with kernel `6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k`. Both devices share the same SM8750 platform, kernel ABI, and `qca_cld3_peach_v2` WLAN stack.
- **3-module kernel stack with `minstrel_ht`:** Bundles `qca_cld3_peach_v2.ko`, a 6.6.118 `minstrel_ht`-enabled `mac80211.ko` (fixing rate-control selection on stock ROMs), and `wonder.ko` with `/proc/sys/net/wonder/wonder_enable` embedded directly inside.
- **Native C++ userspace (`xos_bridge`, `injectrc`, `fw_select`):** Replaces the earlier wrapper stack with native `xos_bridge` running unpatched `libxos.so` under `init` via `injectrc` (`com.domestic.xoscomm.IDomesticXOsComm/default`). Works with stock Xiaomi Share (Mi Share) with no LSPosed/Xposed and no bundled APK.
- **Automatic boot-loop & OTA recovery:** `fw_select` (preinit with `post-fs-data.sh` fallback) tracks pending candidate firmware boots under `/metadata/xairdrop_v2`. If candidate firmware or WLAN driver loading fails (for example after an OTA), the module disables itself and restores stock WLAN automatically.
- **Download size:** ~9.85 MiB (`10,325,807` bytes).

## Verification

Verified on **Xiaomi 15 Ultra (`xuanyuan`) running HyperOS `OS4.0.5.0.XOACNXM`** (`6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k`):

- Clean KernelSU/SukiSU reboot loaded firmware `200c002e`, `qca_cld3_peach_v2.ko` (550/550 symbol imports matched, 0 CRC mismatches), `mac80211.ko` (319/319 imports matched), and `wonder.ko` (125/125 imports matched, `bound_api=10`, `wonder_enable=1`, `wonder_allow_mcc=Y`, `minstrel_ht` active).
- `xairdrop_xos` started under `init` and published `com.domestic.xoscomm.IDomesticXOsComm/default`.
- `xos_bridge --probe` returned `provider_query_errno=0`, `cap_attribute_1=8000`, `cap_bytes=[0,0,0,0,1,0,2,0]`.
- A 5-second live RF runtime test on channel 149 brought `xos0`/`wonder0`/`wondertap0` UP, completed hardware TX frames (`result 0`), stopped cleanly (`resource_gate_clear=true`, raw vdev released), and kept `wlan0` connected with zero KCFI or firmware faults.

The published `XAirDrop-2.0.zip` (code200) passed archive integrity, blob SHA-256, and shell syntax checks. It ships the exact verified kernel modules, firmware, and native binaries tested on device, with updated Xiaomi 15 series (`dada` / `xuanyuan`) installer metadata.

**Real iPhone discovery, bidirectional file transfers, transfer speed on v2, and physical Xiaomi 15 (`dada`) hardware testing remain unverified.** `CONFIG_IPA_OFFLOAD` remains disabled (`n`) in this build to avoid known IPA association faults on the 6.6.118 tree; throughput relies on the native Wonder 1.6.5 REO RX path.

## Installation and use

1. Keep original Xiaomi Share (Mi Share) installed. No LSPosed/Xposed or APK patches are required.
2. Install `XAirDrop-2.0.zip` in KernelSU or SukiSU and reboot normally.
3. Enable Wi-Fi and Bluetooth, then open Mi Share's Apple-device receive screen (or tap the module's Action button in KernelSU/SukiSU).
4. Close the screen normally and check that Wi-Fi stays connected.

If you encounter a problem, disable the module in KernelSU/SukiSU and reboot. Diagnostic logs are written to `/data/adb/modules/xairdrop/state/status` and `/data/adb/modules/xairdrop/state/controller.log`.

ZIP SHA256: `46a723889eb16b14740b70bbcacc1fbaab5ae3927e5f75f73eda3f1d84a4685d`

By [Leekin2](https://github.com/Leekin2) and [mertcqnkld](https://github.com/mertcqnkld). Credits include [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop), [5ec1cff/injectrc](https://github.com/5ec1cff/injectrc), Qualcomm CLO WLAN, Google Wonder 3.6.5, [Weverses/OPAirDrop](https://github.com/Weverses/OPAirDrop), and Xiaomi components.
