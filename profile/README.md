**English** | [简体中文](https://github.com/UniOHOS-Devices/.github/blob/main/profile/README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="72" height="72" alt="UniOHOS Emblem" />
</p>

<h1 align="center">UniOHOS-Devices</h1>

<p align="center">
  <strong>Dedicated Silicon & Device Porting Organization for <a href="https://github.com/UniOHOS">UniOHOS</a></strong>
</p>

> **Early Development & Compliance**: UniOHOS is under active development and interfaces may change. Public repositories contain source code, recipes, and documentation only (no proprietary firmware or prebuilt commercial images); see [`LEGAL.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.md) for full compliance and non-affiliation terms.

---

## 1. About `UniOHOS-Devices`

- **Separation from Core Platform**: Cross-silicon repositories ([`UniOHOS/core`](https://github.com/UniOHOS/core), [`UniOHOS/recovery`](https://github.com/UniOHOS/recovery), [`UniOHOS/builder`](https://github.com/UniOHOS/builder), [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk), [`UniOHOS/devices`](https://github.com/UniOHOS/devices), [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin), [`UniOHOS/docs`](https://github.com/UniOHOS/docs)) live in [`UniOHOS`](https://github.com/UniOHOS); silicon- and device-specific adaptation repositories live here.
- **Per-Silicon Teams & License Domains**: Each silicon family receives paired repositories (`<vendor>-<soc>-bsp` under `Apache-2.0` and `<vendor>-<soc>-kernel` under `GPL-2.0-only`) with dedicated team permissions.
- **Multi-Device Layout per SoC**: Sibling devices sharing one SoC share one `bsp` (isolating board deltas under `profiles/<vendor>/<codename>/`) and one `kernel` repository on `main`, without divergent per-device Git branches. Each device registers its manifest in [`UniOHOS/devices`](https://github.com/UniOHOS/devices); optional external maintainers may also use `<vendor>-<codename>-overlay` via `soc.device_overlay_repo`.

---

## 2. Active Silicon Families

| Silicon Family | Userspace BSP (`Apache-2.0`) | Kernel & DeviceTree (`GPL-2.0-only`) | Active Devices |
| :--- | :--- | :--- | :--- |
| **Xiaomi `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro (`dijun`, Stage 3, [Hardware Matrix](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.md)) |
| **HiSilicon `Kirin 9000C`** | [`hisilicon-kirin9000c-bsp`](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-bsp) | [`hisilicon-kirin9000c-kernel`](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-kernel) | Huawei Qingyun L420x (`qingyun-l420x`, Stage 1 bootstrap, [Hardware Matrix](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-bsp/blob/main/profiles/huawei/qingyun-l420x/HARDWARE.md)) |

---

## 3. Policies & Community

- [Open-Source Compliance Policy](https://github.com/UniOHOS/.github/blob/main/LEGAL.md) | [Device Porting Guidelines](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.md)
- [Team Onboarding & Governance](https://github.com/UniOHOS-Devices/.github/blob/main/TEAM-GOVERNANCE.md) | [Device Registry (`UniOHOS/devices`)](https://github.com/UniOHOS/devices)
- **Community**: [GitHub Discussions](https://github.com/UniOHOS/.github/discussions) | QQ Group `913205784` | [Telegram](https://t.me/UniOHOS)
