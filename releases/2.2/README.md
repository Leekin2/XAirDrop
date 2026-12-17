# XAirDrop 2.2 (code220)

## Changes since v2.0 (code200)

*Includes all upstream [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop) advancements from `2026.12.06.5` through `2026.12.13.1` (`878154c`), plus device-log bug fixes and hardening for the Xiaomi 15 series (`6.6.118`).*

- **Open-source AWDL engine (`xos_engine`) replaces closed `libxos.so` / `libev.so`:**
  - `lib64/libxos.so` and `lib64/libev.so` are completely removed. `xos_bridge --serve builtin` now runs the built-in open-source OWL-based AWDL engine with standalone `libev`.
  - Advertises Apple-style AWDL Service Parameters TLV (bloom bits + update indicator), disables IPv6 DAD on `xos0`, sends mDNS goodbyes on stop, and supports 5 GHz Wi-Fi channel hopping.
  - Enables **TX A-MSDU** aggregation and **VHT MCS 9** firmware rate adaptation (instead of fixed low MCS 3).
  - Fixed a boot Binder thread-pool warning by starting the Binder thread pool before `addService()`, and hardened `/data/adb/xairdrop/xos_txt` atomic cache I/O.
- **Peer AST TX routing (`MiAirDrop 2026.12.13.1` port in `qca_cld3_peach_v2.ko`):**
  - Ported `dp_tx_passthru_peer_ast()` (`wonder_ast_override=Y`, read-only counter `wonder_ast_overrides`) so raw unicast AirDrop data frames transmit via the registered Apple peer's AST entry instead of self AST.
  - Updated `hdd_wondertap_get_capabilities()` to advertise `0x81` (`rate_adaptation | ampdu_aggregation`) when supported by firmware service 506, removed `-EOPNOTSUPP` rejections in `hdd_wondertap_init()`, and added `hdd_wondertap_cache_rate_mask()` behind experimental `wonder_rate_adaptation` (default `N`).
  - Preserves `CONFIG_IPA_OFFLOAD=n` and the local No-DT component publisher (`xairdrop_set_vendor_wonder_priv_data`) so stock `cnss2.ko` stays untouched.
- **4096-byte WLAN RX buffers (`dp_rx_buffer_size=4096`):**
  - At boot, `controller.sh` copies the phone's own `WCNSS_qcom_cfg.ini` into the module firmware directory with `dp_rx_buffer_size=4096` inserted and verified before `END` (without modifying `/vendor`), so Apple A-MSDUs fit in a single RX buffer.
- **Updated `wonder.ko` (6.6.118 consumer):**
  - Rebased on the `2026.12.13.1` consumer: fixes the 1-based `SET_STATION_INFO` action mapping (`request - 1`) and `SET_FIXED_TX_RATE` `u16` bandwidth parsing, passes truncated A-MSDU RX frames to `xos_engine`, raises `WONDERTAP_RA_MAX_MCS` from `7` to `9`, and replaces `current_work()` with a task pointer guard (`pdev_down_task`) for clean `rmmod` deadlock safety.
- **Fixed `ksu_preinit` action & hardened boot / rollback reliability:**
  - Fixed `preinit/preinit.conf` to use valid KernelSU/SukiSU `runner.c` syntax (`exec -t 4000 bin/fw_select /data/adb/modules/xairdrop/firmware`), eliminating `unknown action: bin/fw_select / abort module` errors at boot while preserving the `post-fs-data.sh` fallback.
  - Hardened `controller.sh` with a `boot_id`+PID concurrency lock, `/system/bin/timeout`, airplane-mode-safe `wifi_on` handling (`0|1|2|3`), `rmmod` idle wait + retries, soft vs. hard failure separation (transient boot glitches no longer permanently disable the module), and full 8-stage `rollback_kmods()` with INI cleanup and `wlan0` wait.
  - Updated `action.sh` to print live Wonder/AST/INI health knobs before opening Xiaomi Share's Apple receive screen, and fixed ZIP Unix permission metadata (`create_system=3`).
- **Download size:** ~9.84 MiB (`10,313,934` bytes).

## Verification

Verified on **Xiaomi 15 Ultra (`xuanyuan`) running HyperOS `OS4.0.5.0.XOACNXM`** (`6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k`, original Mi Share `5.5.1`):

- **Live `v2.2` boot & 22h+ continuous stability:** `ksu_preinit` selected `/data/adb/modules/xairdrop/firmware` before `post-fs-data`; `controller.sh` completed activation in ~4.7 s (`t=26.24s → 30.98s`) with firmware `200c002e`, `bound_api=10`, `wonder_enable=1` (`mode=644`), `wonder_allow_mcc=Y`, `wonder_ast_override=Y`, `wonder_rate_adaptation=N`, `dp_rx_buffer_size=4096` verified before `END`, `xairdrop_xos=running` (`IDomesticXOsComm/default: found`, zero `xos_bridge` Binder warnings), and `wlan0` UP.
- **Independent A-to-Z static & binary audits:**
  - Kernel ABI & CRC: `qca_cld3_peach_v2.ko` (550/550), `mac80211.ko` (319/319), `wonder.ko` (120/120) — 0 unknown symbols, 0 CRC mismatches across OS4.0.4/OS4.0.5, exact `module_layout=1536/392/1464`, and bit-identical AArch64 KCFI type hashes (`11/11` `wondertap_ops`, `13/13` `ieee80211_ops`).
  - Userspace & scripts: `xos_bridge` passed host ASan/UBSan tests (`test_session`, `test_wonder_codec` including `0x81` caps), Full RELRO + PIE verified; all 6 shell scripts passed `bash`/`dash`/device `mksh`/BusyBox `ash` syntax checks and 84/84 simulated edge-case/rollback tests.
- **Real AirDrop baseline (`v2.1`, same `xos_engine` + `4096` RX buffer, before `2026.12.13.1` Peer AST):** A real 5-photo (`28 MB`) transfer completed with HTTP 200 OK, `554 ms` mDNS discovery, 0 drops, 0 SELinux AVC denials, and ~`3.98 MB/s` upload (up from `0.63 MB/s` on `v2.0`).

**Not yet verified on hardware:** Real iPhone/Mac transfer throughput with `v2.2`'s new `wonder_ast_override=Y` Peer AST path (`wonder_ast_overrides` live counter) and physical **Xiaomi 15 (`dada`)** device testing remain unverified. `CONFIG_IPA_OFFLOAD` remains disabled (`n`).

## Installation and use

1. Keep original Xiaomi Share (Mi Share) installed. No LSPosed/Xposed or APK patches are required.
2. Install `XAirDrop-2.2.zip` in KernelSU or SukiSU and reboot normally.
3. Enable Wi-Fi and Bluetooth, then open Mi Share's Apple-device receive screen (or tap the module's Action button in KernelSU/SukiSU to view live status and open it directly).
4. Close the screen normally and check that Wi-Fi stays connected.

If you encounter a problem, disable the module in KernelSU/SukiSU and reboot. Diagnostic logs are written to `/data/adb/modules/xairdrop/state/status`, `controller.log`, and `post-fs-data.log`.

ZIP SHA256: `a8f932b565a407a80c784c7b62dc1508b7a32e0fe5c0ffb203e949715b692490`

By [Leekin2](https://github.com/Leekin2) and [mertcqnkld](https://github.com/mertcqnkld). Credits include [wxxsfxyzm/MiAirDrop](https://github.com/wxxsfxyzm/MiAirDrop), [seemoo-lab/owl](https://github.com/seemoo-lab/owl), [5ec1cff/injectrc](https://github.com/5ec1cff/injectrc), Qualcomm CLO WLAN, Google Wonder 3.6.5, [Weverses/OPAirDrop](https://github.com/Weverses/OPAirDrop), and Xiaomi components.
