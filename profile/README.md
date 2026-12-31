<p align="center">
  <img src="./assets/banner.svg" alt="libreMotion: Pure-Source NixOS Firmware &amp; Local Autonomy for Mammotion Mowers" width="100%" />
</p>

<p align="center">
  <strong>Open, reproducible, local-first robotics firmware for Mammotion robotic lawn mowers (LUBA &amp; YUKA).</strong>
</p>

<p align="center">
  <img src="./assets/pillars.svg" alt="De-chinesed and de-clouded, pure-source NixOS plus Rust, 6-layer A/B failsafe" width="100%" />
</p>

---

## Our Mission: De-Chinesing & De-Clouding Lawn Robotics

Just as *de-googling* frees phones from mandatory cloud ecosystems, **libreMotion** gives mower owners complete local control over hardware they already own.

- **Zero vendor cloud:** no mandatory account, no remote MQTT broker, no telemetry, and no forced OTA updates.
- **Built from source:** reproducible **NixOS** system images, kernel modules, and the **Rust** `libremotiond` daemon.
- **Home Assistant native:** brokerless ESPHome Native API (`:6053`), custom integration, Lovelace card, and live Web Studio (`:8080`) with real camera + LiDAR overlays and automatic headlights in darkness.
- **Reversible by design:** runs on Slot `_a` while locking `miniboot`, `uboot`, `vbmeta`, `factory`, and stock Slot `_b` read-only at the kernel level.

> **Status:** The main firmware repository (`libreMotion/libreMotion`) is currently in private development during active hardware bring-up and safety verification.

---

## Hardware Support & Looking for Contributors

The multi-mower architecture already models chassis geometry, wheelbases, blade widths, cutting ranges, and docking parameters across **7 Mammotion model families**:

| Model | Internal Codes | SoC | Nav Sensors | Status |
| :--- | :--- | :--- | :--- | :--- |
| **YUKA mini 2 (800 / 1000 LiDAR)** | `MN260`, `MN26002`, `MN26003`, `YMNX5R` | Horizon X5 (`boardid-0x0202`) | 3D LiDAR + Stereo Vision (`SC132GS`) | **Tier 1 Verified** (live NixOS, camera, auto-headlights, NDT/EKF, ESPHome, A/B failover) |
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
5. Guarded Slot `_a` A/B trial boot and 7-stage physical bring-up with blades disarmed.

---

<p align="center">
  <img src="./assets/icon-256.png" alt="libreMotion icon" width="72" />
</p>

<p align="center">
  <sub>libreMotion is an independent community project and distributes no vendor firmware binaries or credentials. Mammotion, LUBA, and YUKA are trademarks of their respective owners.</sub>
</p>
