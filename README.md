# iPhone SE 2 / iOS 27.2.1：无越狱让灵动岛空闲常驻

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> 测试日期：2027-01-01  
> 测试设备：iPhone SE (2nd generation)（`iPhone12,8`，A13，4.7 英寸 LCD）  
> 系统版本：iOS 27.2.1（`24B156`）  
> 结果：实时活动期间灵动岛正常显示；空闲时的黑色胶囊也能常驻。

> **English TL;DR** — On an iPhone SE 2 (`iPhone12,8`, A13) running iOS 27.2.1 (`24B156`), after enabling Dynamic Island capability/layout with GestaltX, adding `SBAlwaysRenderSystemApertureFillOnGPU = true` to **both** `/var/mobile/Library/Preferences/com.apple.springboard.plist` and `/var/mobile/Library/Preferences/.GlobalPreferences.plist` via FilzaJailed27 3.9.1 makes the idle Dynamic Island pill stay visible after a reboot. Writing only `com.apple.springboard.plist` did not work in this test. Tested only on the device/version above. Back up first; use at your own risk.

---

## 一句话结论

SE2 是 LCD 屏、没有灵动岛的硬件挖孔。用 **GestaltX** 打开灵动岛的设备能力与布局后，灵动岛在实时活动期间可以正常出现；再把 SpringBoard 自己的填充开关

```text
SBAlwaysRenderSystemApertureFillOnGPU = <true/>
```

同时写入 **`com.apple.springboard.plist`** 和 **`.GlobalPreferences.plist`**，空闲的黑色胶囊就会保持显示。

本机实测：只写 `com.apple.springboard.plist` 时，重启后键还在、但空闲胶囊不出现；再写入 `.GlobalPreferences.plist` 后成功。

---

## 测试环境

| 项目 | 值 |
| --- | --- |
| 设备 | iPhone SE (2nd generation)，`iPhone12,8`，A13 |
| 系统 | iOS 27.2.1，Build `24B156` |
| 屏幕 | 4.7 英寸 LCD，无原生灵动岛 |
| 越狱 | 不需要完整越狱 |
| 灵动岛能力/布局 | GestaltX（MobileGestalt 能力与布局预设） |
| 文件编辑工具 | FilzaJailed27 3.9.1（Filza 5.0.1 + 注入的 Terminus 内核读写） |
| 最终结果 | 实时活动时显示灵动岛；空闲时黑色胶囊常驻；重启后保持 |

> 早期 FilzaJailed27（如 3.2/3.3）在 SE2 + 27.2.1 上曾出现 `krw_init` 失败。本教程使用的是 **3.9.1**。

---

## 风险与准备（请先读完）

- 本教程修改的是系统偏好文件和 `MobileGestalt`，属于非官方玩法，**可能造成无法开机、白苹果、数据丢失、SpringBoard 异常**。请先做完整备份，并仅在你自己持有、可承担风险的设备上尝试。
- 请保留一台电脑上的完整备份，并了解如何进入恢复模式/刷机。不要在没有备份的主力设备上直接操作。
- 必须使用 iOS 27.0–27.2.1。苹果已在 27.3 及后续版本修复了相关漏洞，FilzaJailed27 这类工具可能无法工作；**测试完成后建议保持系统版本，不要随意升级**。
- 本教程不包含、也不分发任何 IPA、Apple 固件、设备备份、签名证书或 Apple 账号。请从各项目的官方发布页自行下载 IPA，并用你自备的签名方式安装。
- 本教程不是越狱。每次重启后都需要重新打开 FilzaJailed27，让它在后台重新初始化内核访问；对 plist 的修改是持久保存的。
- 只需要修改下面列出的两个 plist。**不要修改或重建 `/var/Managed Preferences/mobile/com.apple.springboard.plist`**（见“已知问题”）。

---

## 需要的工具

### 1. GestaltX

用于打开灵动岛的能力位与屏幕布局。

- 项目：<https://github.com/huami1314/GestaltX>
- 需要支持 iOS 27 的版本；具体安装方式见项目 README。
- **先备份**（GestaltX 会自动备份，保留好它的备份）。
- 修改 `MobileGestalt` 后，灵动岛能力与布局需要注销/重启才生效。

### 2. FilzaJailed27 3.9.1

用于在手机上用图形界面编辑 plist。

- 项目：<https://github.com/34306/FilzaJailed27>
- 发布页：<https://github.com/34306/FilzaJailed27/releases/tag/3.9.1>
- IPA：`FilzaJailed27.ipa`
  - 大小：21,291,580 字节
  - SHA-256：`b49085a86fa41e5c7429614f07e69bbb1511806ce0868d34d953393263b4d377`
- 官方支持范围：iOS 17.0–26.0.1（部分机型除外）以及 **iOS 27.0–27.2.1，A13–A20 Pro**。iPhone SE 2 在支持范围内。
- 该 IPA 未签名，需要你自己签名后安装。
- 首次打开时，FilzaJailed27 会在后台静默运行 Terminus，可能需要联网下载匹配当前系统的 kernelcache。**请保持 Filza 在前台，不要强制关闭**；成功后不会弹窗。如果失败，它通常会弹出带 **Copy** 的提示，保留日志。
- 在 A13/A14 设备上，作者出于安全考虑关闭了“写入 App 安装包（Bundle）”功能；这与本教程无关，本教程只修改 `mobile/Library/Preferences` 下的文件。

---

## 操作步骤

### 第 1 步：用 GestaltX 打开灵动岛

1. 在 GestaltX 中进入 **显示** 相关页面，启用：
   - 灵动岛能力（`DeviceSupportsDynamicIsland` / Dynamic Island capability）
   - 灵动岛布局（Dynamic Island layout，选一个合适的灵动岛布局）
2. 应用修改，然后注销（Respring）或重启手机。
3. **验证能力位是否生效**：打开“时钟”里的计时器，让它处于运行状态。
   - 顶部出现黑色胶囊：说明灵动岛能力与布局已生效；继续下一步。
   - 仍然没有胶囊：先解决能力位问题，不要急着写下面的键（见“常见问题”）。

> 此时实时活动结束/移除后，胶囊会消失，这是 `activities` 状态；下一步要加的就是“空闲也显示”的开关。

### 第 2 步：安装并启动 FilzaJailed27

1. 用你自备的签名工具签名 `FilzaJailed27.ipa`，安装到手机。
2. 打开 Filza，保持前台，等待后台 Terminus 初始化完成。
   - 首次可能需要下载 kernelcache；如果多次失败或异常，尝试：重启手机 → 解锁 → 等约 2 分钟 → 打开 Filza。
   - 如果弹出 `Sandbox escape failed` 或其他错误，点 **Copy** 保留日志。
3. 能正常进入 `/var/mobile/Library/Preferences` 后再继续。

### 第 3 步：备份两个 plist

在 Filza 中打开：

```text
/var/mobile/Library/Preferences/
```

找到并对下面两个文件分别做备份（长按文件 → 拷贝 → 在本目录粘贴，然后重命名，例如在原名后加 `.bak`）：

```text
com.apple.springboard.plist
.GlobalPreferences.plist
```

说明：

- `.GlobalPreferences.plist` 以点开头；如果看不到，请在 Filza 设置里打开“显示隐藏文件”。
- 也可以把备份复制到其他目录，但本教程以同目录 `.bak` 为例。以 `.bak` 结尾的文件不会被 SpringBoard 当作偏好文件读取。
- **备份必须保留**，这是回滚和故障恢复的依据。

### 第 4 步：在 `com.apple.springboard.plist` 中添加键

1. 打开 `com.apple.springboard.plist`。
2. 进入 `Root`（根字典；如果显示 `Dictionary[...]`，点右侧的 **ⓘ** 进入）。要修改的是根字典，不要进入子字典。
3. 滚动到列表最底部，点击 **Add item… / 添加项目…**。
4. 点新建的 `New item`，填写：
   - 名称（Name）：`SBAlwaysRenderSystemApertureFillOnGPU`
   - 类型（Type）：**Boolean / 布尔值**
   - 值（Value）：**YES / true**
5. 新建的 Boolean 默认值可能是 `NO`，点一下切换成 `YES`。
6. 返回，点右上角的 **Save / 存储** 保存。
   - **不要点左上角的“完成”**，那不会保存修改。

### 第 5 步：在 `.GlobalPreferences.plist` 中同样添加键

回到 `/var/mobile/Library/Preferences/`，打开 `.GlobalPreferences.plist`，重复上一步：

- 进入 `Root` 字典
- 滑到底部 → **Add item…**
- 名称：`SBAlwaysRenderSystemApertureFillOnGPU`
- 类型：**Boolean**
- 值：**YES**
- 右上角 **Save / 存储**

> 本机实测中，只有 `com.apple.springboard.plist` 里有这个键时，空闲胶囊没有出现；在 `.GlobalPreferences.plist` 里也写入同名键后才成功。请保留两处。

### 第 6 步：重启并验证

1. 完全退出 Filza。
2. **重启手机**（不是只注销 SpringBoard）。直接改 plist 后，`cfprefsd` 可能还保留旧值；本教程的验证使用的是完整重启。
3. 重启后，打开 Filza 再检查两个文件：
   - `SBAlwaysRenderSystemApertureFillOnGPU` 仍然是 Boolean **YES**（如果键消失或被改回 NO，说明修改没有持久生效）。
4. 打开计时器实时活动：
   - 计时器运行时：顶部有黑色胶囊。
   - 结束计时器/移除实时活动后：**黑色胶囊仍然在顶部显示**。
5. 再重启一次，确认空闲胶囊依旧存在。

---

## 回滚

### 只想去掉“空闲常驻”，保留灵动岛功能

在 Filza 中打开两个 plist：

```text
/var/mobile/Library/Preferences/com.apple.springboard.plist
/var/mobile/Library/Preferences/.GlobalPreferences.plist
```

分别在 `Root` 中找到 `SBAlwaysRenderSystemApertureFillOnGPU`，删除该项，保存，然后重启。之后灵动岛仍会在实时活动期间显示，但空闲时不再常驻。

### 完全恢复

- 用第 3 步的备份覆盖回去（把 `.bak` 复制回原文件名；注意不要在使用原文件的同时操作）。
- 或者在 GestaltX 中还原灵动岛的设备能力/布局修改并重启。
- 如果修改后无法正常进入系统，请使用之前做的完整备份/恢复模式处理；这也是为什么必须先备份。

---

## 常见问题与排错

### 打开 `/var` 提示 Error、目录为空或无法进入 `Library/Preferences`

- FilzaJailed27 第一次打开需要时间初始化；成功后是静默的，期间先不要点 `/var`。
- 保持 Filza 在前台等待；首次可能需要下载 kernelcache。
- 若弹出 `Sandbox escape failed` / `KASLR kernelcache download failed` 等，点 **Copy** 查看日志。尝试重启 → 解锁 → 等约 2 分钟 → 打开 Filza 并等待。
- 确认用的是 **3.9.1**，而不是旧版或其他来源的 Filza。

### 打开 `/var/Managed Preferences/mobile/com.apple.springboard.plist` 提示“未能读取数据，因为它的格式不正确”

- 不要编辑、不要覆盖、不要重建这个文件。iOS 27 上它是 managed preferences 的稀疏覆盖文件，Filza 可能无法解析。
- 本教程不需要修改它。生效的是 `/var/mobile/Library/Preferences/` 下的两个普通 plist。

### 计时器实时活动期间也没有灵动岛胶囊

- 说明灵动岛能力位/布局没有真正生效，此时写填充键不会有用。
- 回到 GestaltX 确认灵动岛能力和布局都已应用并重启。
- 如果开关显示已开启但无效，可能是能力键需要写入 `CacheData` 槽位：可尝试 [Erosion-CN](https://github.com/Kianuni/Erosion-CN) 等其他工具，或等待 GestaltX 的相关修复合并（参考其 PR #286）。
- 用计时器实时活动先确认“活动时有胶囊”，再回来处理空闲常驻。

### 两个键都写了、重启后也没有空闲胶囊

- 重启后重新打开两个 plist，确认键仍然存在且为 **YES**。
- 只注销 SpringBoard 可能不够，必须是完整重启。
- 如果键被覆盖或消失，说明 `cfprefsd` 没有保留写入。
- 如果确认键都在、实时活动正常，但空闲仍不显示：本教程的方法可能不适用于你的设备/系统版本。本教程只在 **SE2 + iOS 27.2.1** 上验证过，其他机型未测试。

### `.GlobalPreferences.plist` 找不到

它是隐藏文件（以 `.` 开头）。在 Filza 设置中开启“显示隐藏文件”。

### Filza 提示不能写入 App Bundle / “Writing into app bundles is not available”

- 这是 FilzaJailed27 在 A13/A14 上故意关闭的功能（曾有设备因此重启），与本教程无关。不要尝试修改 App Bundle；我们只改 `mobile/Library/Preferences` 里的两个文件。

### 更新系统或恢复备份后失效

- iOS 27.2.1 之后苹果修复了相关漏洞，FilzaJailed27/GestaltX 的写入与修改方式可能失效；更新前请确认新系统仍被工具支持。
- 更新/恢复可能重建 `MobileGestalt` 缓存，导致灵动岛能力位被重置：需要重新应用 GestaltX 的灵动岛能力与布局。
- 如果灵动岛在实时活动时正常但空闲不显示，检查两个 plist 中的键是否还在，必要时重新添加。

---

## 已知限制与未测试内容

**已验证：**

- iPhone SE 2（`iPhone12,8`，A13），iOS 27.2.1（`24B156`）
- FilzaJailed27 3.9.1
- GestaltX 开启灵动岛能力 + 布局
- 实时活动时灵动岛显示；空闲胶囊常驻；两处 plist 均写入 `SBAlwaysRenderSystemApertureFillOnGPU = true`

**未验证：**

- 其他 iPhone 机型（如 iPhone 11、iPhone 13、SE 3）和其他 iOS 27.x 版本
- 其他灵动岛布局预设
- 长期稳定性、发热/耗电、截图/录屏中的表现、状态栏遮挡等
- 系统更新、恢复备份或重建 `MobileGestalt` 缓存后的持续有效性

---

## 原理与这次试过的东西

- 真灵动岛 iPhone 的空闲胶囊由屏幕的增益图（gain map）等硬件/显示管线参与显示。SE2 是 LCD 屏，没有这些硬件条件。
- SpringBoard 自身有一个默认开关 `SBAlwaysRenderSystemApertureFillOnGPU`。iDroid 项目在虚拟显示上使用它来强制把空闲胶囊的黑色填充画进帧缓冲（参考 [iDroid PR #3501](https://github.com/tiann/iDroid/pull/3501) 和 `docs/development.md`）。
- iDroid 的实现里把它写成 managed preference：
  `/private/var/Managed Preferences/mobile/com.apple.springboard.plist`。
  但在本机 SE2 + iOS 27.2.1 上，Filza 无法解析该 managed 文件（报格式错误），而把同名键写入 `com.apple.springboard.plist` 和 `.GlobalPreferences.plist` 后空闲胶囊出现。推测 iOS 27 的 SpringBoard 会从全局域读取这个键；这一点未做进一步逆向验证。
- 本机实测顺序：
  1. GestaltX 打开灵动岛能力 + 布局 → 计时器实时活动可显示胶囊。
  2. 只在 `com.apple.springboard.plist` 写入 `SBAlwaysRenderSystemApertureFillOnGPU = YES` → 重启后空闲仍不显示。
  3. 在 `.GlobalPreferences.plist` 也写入同一键 → 重启后空闲胶囊常驻。
- Facet 0.4.12 的“隐藏 SpringBoard 配置”页面只能只读浏览 plist，内置开关是写死的，不能新增这个自定义键，因此本教程使用 FilzaJailed27。

---

## 出处、致谢与许可

本教程依赖并参考了以下项目，请支持原作者：

- **[GestaltX](https://github.com/huami1314/GestaltX)**（huamidev）— MobileGestalt 能力与布局编辑器；GPL-3.0。
- **[FilzaJailed27](https://github.com/34306/FilzaJailed27)**（34306）— 将 Filza 5.0.1 与 Terminus 内核读写等组件结合；GPL-3.0。其 README 列出了 Terminus、hotd0g、XPF、libgrabkernel2 等组件的贡献者。Filza 本身来自 Tigisoftware；请遵循其许可和授权要求。
- **[Terminus](https://github.com/Revealer-team/Terminus)** — iOS 27.0–27.2.1 的 ANE 内核读写原语；GPL-3.0。
- **[iDroid](https://github.com/tiann/iDroid)** — 提供 `SBAlwaysRenderSystemApertureFillOnGPU` 的实现与说明（[PR #3501](https://github.com/tiann/iDroid/pull/3501)）；GPL-3.0-or-later。
- 关于能力键可能需要在 `CacheData` 槽位双写的讨论，见 GestaltX [PR #286](https://github.com/huami1314/GestaltX/pull/286)；替代工具 [Erosion-CN](https://github.com/Kianuni/Erosion-CN)。

**声明：**

- 本教程与 Apple、华为、Tigisoftware 及各工具作者均无关联，也未获得其背书。Apple、iPhone、iOS、Dynamic Island 是 Apple Inc. 的商标。
- 本教程仅供个人设备研究与折腾参考。修改系统文件和利用漏洞存在风险；请自行做好备份，并对操作结果负责。
- 本教程不包含任何 Apple 固件、IPA、签名证书、设备备份或账号信息，也不提供任何绕过 Apple ID 授权的内容。
- 本文档采用 **MIT + NO CLAUDE License（MITNC-1.0，冻结版）**：完整文本见仓库根目录 [`LICENSE`](LICENSE)，原始发布见 [the-shop/mitnc](https://github.com/the-shop/mitnc)（[v1.0 冻结版原文](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE)）。其中 **“NC” 指 No Claude（排除 Anthropic 及其关联方与 Claude 系统），不是“非商业”**；对未被排除的任何人，商业使用、修改与再分发仍然允许。MITNC 不是 OSI 认可的开源许可证，GitHub 可能不会把它识别为标准开源许可证。该许可仅适用于本文档内容；文中引用的工具仍遵循各自许可证（如 GPL-3.0）。
