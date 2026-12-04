[English](https://github.com/UniOHOS-Devices/.github/blob/main/profile/README.md) | **简体中文**

<p align="center">
  <img src="https://raw.githubusercontent.com/UniOHOS/.github/main/brand/logo.svg" width="72" height="72" alt="UniOHOS 徽章" />
</p>

<h1 align="center">UniOHOS-Devices 设备与芯片移植分组织</h1>

<p align="center">
  <strong><a href="https://github.com/UniOHOS">UniOHOS</a> 专属芯片平台硬件适配与内核移植组织</strong>
</p>

> **开发阶段与合规说明**：UniOHOS 处于早期迭代阶段，接口与目录结构仍可能调整。公开仓库仅存放开源代码、构建配方与文档，不托管任何闭源固件或商业预编译镜像；完整合规与非官方关联说明见 [`LEGAL.zh-CN.md`](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md)。

---

## 1. `UniOHOS-Devices` 定位

- **核心平台与设备适配分离**：跨芯片核心、恢复与插件仓（[`UniOHOS/core`](https://github.com/UniOHOS/core)、[`UniOHOS/recovery`](https://github.com/UniOHOS/recovery)、[`UniOHOS/builder`](https://github.com/UniOHOS/builder)、[`UniOHOS/gki-sdk`](https://github.com/UniOHOS/gki-sdk)、[`UniOHOS/devices`](https://github.com/UniOHOS/devices)、[`UniOHOS/plugin`](https://github.com/UniOHOS/plugin)、[`UniOHOS/docs`](https://github.com/UniOHOS/docs)）位于主组织 [`UniOHOS`](https://github.com/UniOHOS)；具体芯片平台与机型的硬件适配及内核仓集中托管于本组织。
- **芯片团队独立授权与协议隔离**：每个芯片族对应成对仓库（`<厂商>-<芯片>-bsp` 采用 `Apache-2.0`，`<厂商>-<芯片>-kernel` 采用 `GPL-2.0-only`），并绑定专属维护团队权限。
- **同芯片多机型组织方式**：同款芯片的多台设备在单一 `main` 分支共享 1 份 `bsp`（通过 `profiles/<厂商>/<代号>/` 隔离板级配置）与 1 份 `kernel` 仓库，避免切分分叉分支；各设备在 [`UniOHOS/devices`](https://github.com/UniOHOS/devices) 登记独立机型档案，外部独立维护者也可通过 `<厂商>-<代号>-overlay` 覆盖仓协作。

---

## 2. 活跃芯片族

| 芯片平台 | 用户态硬件适配仓（`Apache-2.0`） | 纯源码内核与设备树仓（`GPL-2.0-only`） | 适配中 / 已接入设备 |
| :--- | :--- | :--- | :--- |
| **小米玄戒 `XRING O1`** | [`xiaomi-xring-o1-bsp`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp) | [`xiaomi-xring-o1-kernel`](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-kernel) | Xiaomi 15S Pro（`dijun`，Stage 3，[硬件驱动总表](https://github.com/UniOHOS-Devices/xiaomi-xring-o1-bsp/blob/main/profiles/xiaomi/dijun/HARDWARE.zh-CN.md)） |
| **海思麒麟 `Kirin 9000C`** | [`hisilicon-kirin9000c-bsp`](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-bsp) | [`hisilicon-kirin9000c-kernel`](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-kernel) | 华为擎云 L420x（`qingyun-l420x`，Stage 1 初始建仓，[硬件状态表](https://github.com/UniOHOS-Devices/hisilicon-kirin9000c-bsp/blob/main/profiles/huawei/qingyun-l420x/HARDWARE.zh-CN.md)） |

---

## 3. 规范与社区入口

- [开源合规准则](https://github.com/UniOHOS/.github/blob/main/LEGAL.zh-CN.md) | [设备移植指南与状态分级](https://github.com/UniOHOS/.github/blob/main/DEVICE-GUIDELINES.zh-CN.md)
- [芯片团队治理规范](https://github.com/UniOHOS-Devices/.github/blob/main/TEAM-GOVERNANCE.zh-CN.md) | [机型总登记处（`UniOHOS/devices`）](https://github.com/UniOHOS/devices)
- **社区渠道**：[GitHub Discussions](https://github.com/UniOHOS/.github/discussions) | QQ 群 `913205784` | [Telegram](https://t.me/UniOHOS)
