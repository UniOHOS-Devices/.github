[English](https://github.com/UniOHOS-Devices/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="72" height="72" alt="UniOHOS 徽章" />
</p>

<h1 align="center">UniOHOS-Devices 设备与芯片移植分组织</h1>

<p align="center">
  <strong><a href="https://github.com/UniOHOS">UniOHOS</a> 专属的芯片平台硬件适配与内核移植组织</strong>
</p>

> **开发阶段、合规脱敏说明与共建邀请**
>
> 当前项目仍处于**早期积极完善阶段**，相关文档、接口与仓库结构后续可能会发生重大变更，暂不具备生产稳定性，使用前请充分知悉相关风险。
>
> 同时，出于开源许可证、第三方商标与合规性考虑，公开仓库中的部分代码、配置与路径已作**脱敏、参数化或裁剪处理**，不包含任何闭源固件或不适合公开托管的内容；开发者在自有设备上构建或适配时，需结合自身环境阅读相关代码并自行修订、配置或补充后方可正常使用。十分欢迎各位开发者通过 Issue、Discussions 与 Pull Request 积极加入 UniOHOS，一起完善各模块与更多机型支持。

> **法律与商标非官方免责声明**
>
> **UniOHOS** 是面向鸿蒙生态移植开发与多硬件平台适配的独立非营利开源技术社区。
> 1. **非官方声明**：本社区与华为技术有限公司（Huawei）、开放原子开源基金会（OpenAtom Foundation）、小米科技有限责任公司（Xiaomi）、高通（Qualcomm）、联发科（MediaTek）、Arm Limited 或任何终端制造商**均无隶属、合作、授权或官方背书关系**。文档中提及的 `OpenHarmony`、`HarmonyOS`、`鸿蒙`、`Xiaomi`、`HyperOS`、`XRING`、`玄戒`、`Snapdragon`、`Dimensity` 等名称均为各自权利人的商标，此处仅依据商标法「指示性合理使用（Nominative Fair Use）」原则客观描述兼容硬件与接口规格。
> 2. **零专有二进制托管原则**：`UniOHOS` 与 `UniOHOS-Devices` 旗下所有 Git 源码仓库仅存放原创开源代码、构建配方与文档；**绝不存储、托管或再分发任何提取自商业零售设备的专有系统镜像、闭源动态库、闭源内核模块、可信应用、闭源固件或商业应用包**。

---

## 1. `UniOHOS-Devices` 介绍

- **核心平台与设备适配分离**：跨芯片核心与插件仓（[`UniOHOS/core`](https://github.com/UniOHOS/core)、[`UniOHOS/builder`](https://github.com/UniOHOS/builder)、[`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk)、[`UniOHOS/devices`](https://github.com/UniOHOS/devices)、[`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)、[`UniOHOS/docs`](https://github.com/UniOHOS/docs)）归口在主组织 [`UniOHOS`](https://github.com/UniOHOS)；具体芯片平台与机型的硬件适配和内核移植仓库集中托管在本组织。
- **芯片团队独立授权与许可证隔离**：每个芯片族在 `UniOHOS-Devices` 下拥有成对命名的仓库（`<厂商>-<芯片>-bsp` 与 `<厂商>-<芯片>-kernel`），按芯片族独立分配团队权限，并将用户态与内核源码分仓隔离。
- **同芯片多机型组织方式**：
  - 不建议为同芯片的不同机型切分互相分叉的 Git 分支。
  - 共享同款芯片的多台设备（如手机与平板）共用 **1 个 `<厂商>-<芯片>-kernel`**（在同一条分支上以不同设备树区分硬件）与 **1 个 `<厂商>-<芯片>-bsp`**（板级配置与硬件驱动状态表放在二级目录 `profiles/<厂商>/<代号>/`）。
  - 每台设备在主组织 [`UniOHOS/devices/devices/<厂商>/<代号>/`](https://github.com/UniOHOS/devices) 登记独立机型档案。
  - 若外部独立开发者单独维护某台同芯片兄弟机型，可在 `UniOHOS-Devices` 新建可选覆盖仓 **`<厂商>-<代号>-overlay`**，并在 `device.yaml` 的 `soc.device_overlay_repo` 中声明。

---

## 2. 已入驻芯片族

| 芯片平台 | 用户态硬件适配仓 | 纯源码内核与设备树仓 | 已支持机型 |
| :--- | :--- | :--- | :--- |
| **小米玄戒 `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro（`dijun`，Stage 4，[硬件驱动总表](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.zh-CN.md)） |

---

## 3. 规范与入驻流程

`UniOHOS-Devices` 下全部仓库统一遵守主组织 [`UniOHOS/.github`](https://github.com/UniOHOS/.github) 的开源合规准则、设备移植指南与 DCO 1.1 签名规范：

- [开源合规准则](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md)
- [设备移植指南与状态分级](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md)
- [芯片团队入驻与权限治理规范](https://github.com/UniOHOS-Devices/.github/blob/main/TEAM-GOVERNANCE.zh-CN.md)
- [机型总登记处（`UniOHOS/devices`）](https://github.com/UniOHOS/devices)
