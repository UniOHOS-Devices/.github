**English** | [简体中文](https://github.com/UniOHOS-Devices/.github/blob/main/profile/README.zh-CN.md)

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="72" height="72" alt="UniOHOS Emblem" />
</p>

<h1 align="center">UniOHOS-Devices</h1>

<p align="center">
  <strong>Dedicated Silicon & Device Porting Organization for <a href="https://github.com/UniOHOS">UniOHOS</a></strong>
</p>

> **Early Development & Compliance Sanitization Notice**
>
> UniOHOS is currently under **active early development**. Documentation, interfaces, and repository layouts may undergo major breaking changes and are **not yet considered stable**; please understand the risks before testing or relying on any component.
>
> For open-source license, trademark, and compliance reasons, parts of the code, configurations, and paths in these public repositories have been **sanitized, parameterized, or omitted**, and no proprietary firmware or non-public workarounds are included. Developers building on their own hardware will need to review the source and locally configure, revise, or supplement relevant sections to use them properly. Developers and device porters are warmly welcome to join via Issues, Discussions, and Pull Requests to improve the ecosystem together.

> **Legal & Trademark Notice**
>
> **UniOHOS** is an independent, non-profit open-source community dedicated to OpenHarmony ecosystem porting and multi-platform hardware adaptation.
> 1. **Non-Affiliation**: UniOHOS is **NOT** affiliated with, endorsed by, sponsored by, or authorized by Huawei Technologies Co., Ltd., the OpenAtom Foundation, Xiaomi Corporation, Qualcomm Incorporated, MediaTek Inc., Arm Limited, or any device manufacturer. Product and technology names such as `OpenHarmony`, `HarmonyOS`, `Xiaomi`, `HyperOS`, `XRING`, `Snapdragon`, `Dimensity`, and `Arm` are trademarks of their respective owners and are referenced strictly under **Nominative Fair Use** to describe hardware compatibility and interface specifications.
> 2. **Zero Proprietary Binary Hosting**: UniOHOS and UniOHOS-Devices Git repositories host **ONLY** original open-source source code, build recipes, and documentation. **Zero bytes** of proprietary system images, closed-source shared libraries, closed-source kernel modules, trusted applications, proprietary firmware, or commercial packages are stored, hosted, or redistributed.

---

## 1. About `UniOHOS-Devices`

- **Clear Separation from Core Platform**: Core cross-silicon repositories ([`UniOHOS/core`](https://github.com/UniOHOS/core), [`UniOHOS/builder`](https://github.com/UniOHOS/builder), [`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk), [`UniOHOS/devices`](https://github.com/UniOHOS/devices), [`UniOHOS/plugin`](https://github.com/UniOHOS/plugin), [`UniOHOS/docs`](https://github.com/UniOHOS/docs)) are maintained in the main [`UniOHOS`](https://github.com/UniOHOS) organization, while silicon- and device-specific adaptation repositories live here.
- **Independent Silicon Maintainer Teams**: Each silicon family receives its own dedicated team permissions inside `UniOHOS-Devices` (`<vendor>-<soc>-bsp` under `Apache-2.0` + `<vendor>-<soc>-kernel` under `GPL-2.0-only`), physically separating permissions and license domains.
- **Multi-Device Organization per SoC**:
  - Avoid creating divergent Git branches per sibling device sharing the same SoC.
  - All devices sharing one SoC (for example, phones and tablets on the same platform) share **one `<vendor>-<soc>-kernel`** (with per-device DeviceTree targets on `main`) and **one `<vendor>-<soc>-bsp`** (putting board differences and hardware matrices inside two-level `profiles/<vendor>/<codename>/`).
  - Each device registers its own manifest under [`UniOHOS/devices/devices/<vendor>/<codename>/`](https://github.com/UniOHOS/devices).
  - If an independent external maintainer adopts a sibling device later without write access to the main SoC BSP, they can create an optional **`UniOHOS-Devices/<vendor>-<codename>-overlay`** repo and reference it via `soc.device_overlay_repo` in `device.yaml`.

---

## 2. Active Silicon Families

| Silicon Family | Userland Hardware Adaptation | Kernel & DeviceTree | Supported Devices |
| :--- | :--- | :--- | :--- |
| **Xiaomi `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro (`dijun`, Stage 4, [Hardware Matrix](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.md)) |

---

## 3. Policies & Onboarding

All repositories under `UniOHOS-Devices` follow the open-source compliance policy, porting guidelines, and DCO 1.1 rules defined in [`UniOHOS/.github`](https://github.com/UniOHOS/.github):

- [Open-Source Compliance Policy](https://github.com/UniOHOS/.github/blob/main/LEGAL.md)
- [Device Porting Guidelines](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.md)
- [Team Onboarding & Maintainer Governance](https://github.com/UniOHOS-Devices/.github/blob/main/TEAM-GOVERNANCE.md)
- [Device Registry (`UniOHOS/devices`)](https://github.com/UniOHOS/devices)
