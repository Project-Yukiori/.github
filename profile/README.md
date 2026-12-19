<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-light.svg">
  <img alt="Yukiori" src="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-light.svg" width="320">
</picture>

### Yukiori — Bring Virtual Characters to Life.

**雪织（Yukiori）· 面向虚拟角色与场景的通用技术底座**
*A modular technical foundation for virtual characters and scenes*

[中文简介](#中文简介) · [English](#overview) · [主仓库 Main Repo](https://github.com/luochenYukitsune/miku-dance-advance) · [在线文档 Docs](https://luochenyukitsune.github.io/miku-dance-advance/) · [路线图 Roadmap #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65)

</div>

---

<a id="中文简介"></a>

## 中文简介

**Yukiori（雪织）** 是面向虚拟角色与场景的通用技术底座（C# / `.NET 10`，首批面向 **Windows 10/11 64 位 x64**），同时支持**时间轴驱动**与**运行时驱动**；长期目标是演进为一套**以虚拟角色为核心的模块化游戏引擎**。

**MikuDance Advance（MDA）** 是基于 Yukiori 底座的首个落地产品——面向创作者的 MMD 动画制作与渲染编辑器。两者共用同一套底层角色求值、动画、物理、渲染与资产实现。

```text
Yukiori（雪织 · 通用技术底座）
├── 共用内核 ── 格式读写 (PMX/PMD/VMD/VPD) · 骨骼 IK / Morph · 物理 (BepuMmd / Bullet)
│              现代 D3D12 渲染 (现代卡通 V2 / DXC SM6.0+) · 中立插件契约 (Plugin API 3)
├── 时间轴驱动 ──▶ MikuDance Advance (MDA)   面向创作者的 MMD 动画制作与渲染编辑器
└── 运行时驱动 ──▶ 独立实时宿主 / 游戏引擎底座   面向开发者，无需启动编辑器即可接入角色
```

### 快速入口

| 角色 / 目标 | 推荐入口 | 说明 |
| :--- | :--- | :--- |
| **做动画、摆灯光、出视频（创作者）** | [5 分钟做出第一段动画](https://luochenyukitsune.github.io/miku-dance-advance/guide/first-animation.html) · [完整用户指南](https://luochenyukitsune.github.io/miku-dance-advance/guide/index.html) | 现代卡通 V2 默认管线、多光源视口直调、默认 BepuMmd 物理与可选传统 D3D9/MME 兼容层 |
| **把 PMX/VMD 角色接入自己的 .NET 10 程序（开发者）** | [用 Yukiori 接入第一个角色](https://luochenyukitsune.github.io/miku-dance-advance/development/first-character.html) · [1.0.0 契约](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/scripts/sdk/CONTRACT.md) | 宿主自管主循环与外部时钟，无需 MDA 编辑器或工程文件；支持从源码打包本地单角色 SDK 验证包 |
| **给 MDA 写画风、面板或导出扩展（插件作者）** | [Plugin API 3 插件开发手册](https://luochenyukitsune.github.io/miku-dance-advance/development/plugins.html) | 基于中立契约 `Yukiori.Plugins.Contracts`，支持画风着色器、菜单/面板、工作区与导入导出扩展 |
| **查看源码、构建与演进路线** | [miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) · [从源码构建](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html) · [路线图 #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65) | 当前 `Yukiori.*` 与 `Mda.*` 同在统一解决方案 `Yukiori.slnx` 中持续推进 |

### 当前状态与边界

- **仓库现状**：现阶段 Yukiori 底座与 MDA 编辑器共享主仓库 [luochenYukitsune/miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance)；`Project-Yukiori` 作为雪织生态的组织主页持续建设中。
- **发布状态**：基于当前主线（`Yukiori.*` / `Mda.App.exe` / 标准 `MPL-2.0`）的**正式公开 Release** 与**公共 NuGet 包**均**尚未放行**；[GitHub Releases](https://github.com/luochenYukitsune/miku-dance-advance/releases) 中既有的历史版本维持其发布时的功能范围与 `AGPL-3.0-only` 许可（不追溯）。
- **开源许可**：当前主线自有原创代码与文档采用标准 **MPL-2.0** 许可（不附 Exhibit B，详见 [LICENSING.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md)）；第三方组件保留各自原有许可（详见 [THIRD_PARTY_NOTICES.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md)），用户导入的模型、动作、音频和贴图权利归原作者所有。

---

<a id="overview"></a>

## English Overview

**Yukiori** is a general-purpose technical foundation for virtual characters and scenes built with **C# / .NET 10** (initially targeting **Windows 10/11 x64**). It supports both **timeline-driven** and **runtime-driven** execution on top of one shared core, with the long-term goal of growing into a **modular game engine centered on virtual characters**.

**MikuDance Advance (MDA)** is the first product built on Yukiori—an MMD animation and rendering editor for creators.

```text
Yukiori (Shared Technical Foundation)
├── Shared Core     ── Formats (PMX/PMD/VMD/VPD) · Bone IK / Morphs · Physics (BepuMmd / Bullet)
│                      Modern D3D12 Rendering (Modern Toon V2 / DXC SM6.0+) · Plugin API 3 Contracts
├── Timeline-Driven ──▶ MikuDance Advance (MDA)   MMD animation & rendering editor for creators
└── Runtime-Driven  ──▶ Standalone Real-Time Hosts / Engine Foundation   For .NET 10 developers
```

### Quick Links

| Audience / Goal | Entry Points | Highlights |
| :--- | :--- | :--- |
| **Creators (MDA Editor)** | [Quickstart Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/guide/first-animation.html) · [User Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/guide/index.html) | Stylized Modern Toon V2 pipeline, multi-light viewport editing, BepuMmd default physics, optional Classic D3D9/MME compatibility layer |
| **Developers (Yukiori Foundation)** | [First Character Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/development/first-character.html) · [SDK 1.0.0 Contract](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/scripts/sdk/CONTRACT.md) | Embed PMX/VMD characters in standalone `.NET 10` hosts with your own loop and clock—no editor or project file required |
| **Plugin Authors (Plugin API 3)** | [Plugin Development Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/development/plugins.html) | Neutral `Yukiori.Plugins.Contracts` for custom D3D12 styles, UI panels, workspace commands, and I/O or export extensions |
| **Source, Build & Roadmap** | [miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) · [Build Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html) · [Roadmap #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65) | `Yukiori.*` and `Mda.*` currently share one repository and solution (`Yukiori.slnx`) |

### Current Status & Licensing

- **Repository layout**: `Yukiori.*` and `Mda.*` currently live together in [luochenYukitsune/miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) while `Project-Yukiori` grows as the organization home for the ecosystem.
- **Release status**: Official public releases and public NuGet packages from the current `MPL-2.0` mainline have **not been published yet**. Existing historical releases on [GitHub Releases](https://github.com/luochenYukitsune/miku-dance-advance/releases) remain under their original `AGPL-3.0-only` terms (non-retroactive).
- **License**: Original mainline source code and documentation are licensed under standard **MPL-2.0** (without Exhibit B; see [LICENSING.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md)). Third-party components retain their respective licenses ([THIRD_PARTY_NOTICES.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md)). User-supplied models, motions, audio, and textures remain the property of their respective authors.

---

<div align="center">

如果你也喜欢 MMD 或虚拟角色技术，欢迎逛逛仓库、提出想法或参与讨论。
*If you enjoy MMD or virtual character technology, feel free to explore, share ideas, or join the discussion.*

<sub>特别鸣谢浅忆QanYi（<a href="https://github.com/LyaQanYi">@LyaQanYi</a>）为本项目提供技术支持 · Special thanks to <a href="https://github.com/LyaQanYi">@LyaQanYi</a> for technical support.</sub>
<br>
<sub>Copyright (c) 2026 Project-Yukiori / luochen Yukitsune</sub>

</div>
