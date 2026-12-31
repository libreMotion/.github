<p align="center">
  <img src="./assets/banner.svg" alt="libreMotion: Pure-Source NixOS Firmware &amp; Local Autonomy for Mammotion Mowers" width="100%" />
</p>

<p align="center">
  <strong>Open, reproducible, local-first robotics firmware for Mammotion robotic lawn mowers (LUBA &amp; YUKA).</strong>
</p>

<p align="center">
  <img src="./assets/pillars.svg" alt="Local-first or opt-in app with zero backdoors, pure-source NixOS plus Rust, and dual-slot native A/B" width="100%" />
</p>

---

## Our Mission: De-Chinesing & De-Clouding Lawn Robotics

Just as *de-googling* frees phones from mandatory cloud ecosystems, **libreMotion** gives mower owners complete local control over hardware they already own.

- **Zero mandatory cloud (opt-in Mammotion App works without backdoors):** run 100% locally on your LAN, or enable the official Mammotion mobile app over BLE/Cloud opt-in at runtime while remote SSH activation, forced OTAs, file transfers, and telemetry stay permanently blocked.
- **Built from source:** reproducible **NixOS** system images, kernel modules, and the **Rust** `libremotiond` daemon.
- **Home Assistant native:** brokerless ESPHome Native API (`:6053`), custom integration, Lovelace card, and live Web Studio (`:8080`) with real camera + LiDAR overlays and automatic headlights in darkness.
- **Bring Your Own Vision AI (OpenAI-compatible):** opt-in multimodal camera + LiDAR obstacle triage and Bird's-Eye-View (BEV) semantic auto-mapping via any `/v1/chat/completions` endpoint, from 100% local LAN servers (**Ollama**, **vLLM**, **LM Studio**, **LiteLLM**) to cloud gateways (**OpenRouter**, **OpenAI**).
- **Dual-slot A/B with minimal bricking risk:** your first flash writes `libreMotion` only to the inactive `_a` or `_b` partition, leaving stock Mammotion intact for automatic failover autoboot and 1-command rollback. Once satisfied, a second flash puts `libreMotion` symmetrically on both slots (`slot_a <-> slot_b`) for single-reboot upgrades and instant downgrades with zero dormant vendor OTAs.

> **Status:** The main firmware repository (`libreMotion/libreMotion`) is currently in private development during active hardware bring-up and safety verification.

---

## Optional Mammotion App & Cloud Compatibility (Without the Backdoors)

You can keep using the official Mammotion app over **BLE or Cloud** just like stock firmware, strictly **opt-in** and toggleable at runtime:

| Works in Official App | Permanently Blocked by Firewall |
| :--- | :--- |
| Mowing start/pause/stop/dock & zone selection | Remote root/SSH activation (`code=7`) |
| Map/pose, schedules, cutting height | Forced cloud OTA updates (`ota_upgrade_service`, `MctlOta` `3/4/5`) |
| Headlights / auto-headlights, rain protection | Arbitrary file transfers & off-chip flash writes |
| Reverse safety, child protection, audio volume | Raw `msgbus_pkt` / DDS debug injection, blackbox uploads (`code=16`), cloud Wi-Fi mutations, FPV camera streaming |

---

## Dual-Slot Native A/B Failsafe & Safe Stock Rollback

Your **first flash** writes `libreMotion` only to the unmounted inactive partition (`_a` or `_b`) and never touches `miniboot`, `uboot`, `vbmeta`, `factory`, or your active stock Mammotion slot, keeping bricking risk minimal:

- **Automatic failover autoboot to stock:** trial boots run with `--tries 3` and the `dw-wdt` hardware watchdog; if the kernel, Wi-Fi, SSH, or `libremotiond` fail the 90s health soak, U-Boot automatically falls back to your untouched stock Mammotion firmware.
- **1-command voluntary rollback to stock:** even after confirmation, stock Mammotion stays locked read-only (`blockdev --setro`) on the peer slot until you flash a second time, so you can return to stock anytime with `libremotiond slot rollback && reboot`.
- **Optional promotion to dual-slot `libreMotion` (`slot_a` <-> `slot_b`):** flashing a second time puts `libreMotion` on both slots symmetrically via `/dev/root` with `blockdev --setrw`/`--setro` bracketing and full readback SHA-256 verification. Six independent failsafe layers (kernel RO locks, U-Boot `ab_select` + `dw-wdt`, 135s Stage-2 dead-man, 90s auto-confirm soak, `yuka-runtime-guardian` with Wi-Fi self-healing, and STM32H5 power-off handshake) guard every boot and update.

---

## Hardware Support & Looking for Contributors

The multi-mower architecture already models chassis geometry, wheelbases, blade widths, cutting ranges, and docking parameters across **7 Mammotion model families**:

| Model | Internal Codes | SoC | Nav Sensors | Status |
| :--- | :--- | :--- | :--- | :--- |
| **YUKA mini 2 (800 / 1000 LiDAR)** | `MN260`, `MN26002`, `MN26003`, `YMNX5R` | Horizon X5 (`boardid-0x0202`) | 3D LiDAR + Stereo Vision (`SC132GS`) | **Tier 1 Verified** (live NixOS, camera, auto-headlights, NDT/EKF, ESPHome, dual-slot A/B) |
| **LUBA 3 AWD (1500 / 3000 / 5000 Tri-Fusion)** | `HM435`, `HM620` | Horizon X5 | 3D LiDAR + Stereo Vision + RTK | **Looking for testers** (Tier 2 kinematics ready) |
| **LUBA mini / mini 2 AWD (800 / 1000 / 1500 LiDAR)** | `HM432`, `HM434`, `LMNX5A` | Horizon X5 | 3D LiDAR + Stereo Vision | **Looking for testers** (Tier 2 kinematics ready) |
| **LUBA 2 AWD / AWD X (1500 / 3000 / 5000 / 10000)** | `LB2PLX5`, `LUBA2` | Horizon X5 | 3D LiDAR + Stereo Vision | **Looking for testers** (Tier 2 kinematics ready) |
| **LUBA 4 AWD (3000F / 6000F / 12000F)** | `HM610`, `LB4RK3576` | Rockchip RK3576 | 3D LiDAR + Stereo Vision | **Looking for testers** (new SoC bring-up) |
| **YUKA (600 / 1000 / 1500 / 2000 LiDAR)** | `MN232`, `MN101`, `MN100` | Horizon X5 | 3D LiDAR + Stereo Vision | **Looking for testers** (Tier 2 kinematics ready) |
| **YUKA mini / mini 2 Vision (500 / 700 / 800)** | `MN231`, `MN26001` | Horizon X5 | Stereo Vision + NetRTK | **Looking for testers** (Tier 2 kinematics ready) |

---

## AI-Assisted Model Porting

When the firmware repository opens publicly, `CONTRIBUTING.md` and `AGENTS.md` will ship a complete, repeatable human + AI-agent porting loop:

1. Read-only LAN discovery (SoC, `boardid`, DTS, partitions, USB/I2C, sensor extrinsics) with zero credentials exposed.
2. Rootless `.ota` unpacking and multi-layer release diffing to track upstream bug fixes cleanly.
3. Adding the model profile to the Rust registry and Nix board definitions.
4. Offline verification (`cargo test`, simulator run, reproducible NixOS firmware build).
5. Dual-slot A/B trial boot and 7-stage physical bring-up with blades disarmed.

---

<p align="center">
  <img src="./assets/icon-256.png" alt="libreMotion icon" width="72" />
</p>

<p align="center">
  <sub>Licensed under <a href="https://github.com/libreMotion/.github/blob/main/LICENSE">MIT + No Claude (MITNC-1.0)</a> (<code>LicenseRef-MITNC-1.0</code>). libreMotion is an independent community project and distributes no vendor firmware binaries or credentials. Mammotion, LUBA, and YUKA are trademarks of their respective owners.</sub>
</p>
