<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-light.svg">
  <img alt="Yukiori" src="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-light.svg" width="320">
</picture>

### Bring Virtual Characters to Life.

*An open-source C# / .NET 10 foundation for virtual characters, animation, and rendering — home of **MikuDance Advance (MDA)**.*

[English](#english) · [中文](#中文) · [Main Repo](https://github.com/luochenYukitsune/miku-dance-advance) · [Docs](https://luochenyukitsune.github.io/miku-dance-advance/) · [Roadmap #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65)

</div>

---

<a id="english"></a>

## What is Yukiori?

While building **MikuDance Advance (MDA)** for animation creators, we didn't want the underlying character engine—formats, animation, physics, rendering, and plugins—to stay locked inside a single tool. So we shaped that shared layer into **Yukiori** (*雪织*).

Written in **C# / .NET 10** (currently targeting Windows 10/11 x64), **Yukiori** powers two distinct workflows from one core: **timeline-driven creation** in MDA, and **runtime-driven hosts** for developers. Over time, our goal is for Yukiori to grow into a modular game engine centered on virtual characters.

```text
Yukiori Core (C# / .NET 10 · Windows x64)
├── Shared Engine    PMX/PMD/VMD/VPD · Bone IK & Morphs · BepuMmd / Bullet · D3D12 Toon V2 · Plugin API 3
├── Timeline-Driven  ──▶ MikuDance Advance (MDA)    MMD animation & rendering editor for creators
└── Runtime-Driven   ──▶ Standalone Real-Time Hosts  Embed characters without launching an editor
```

### Where to Start

| What you want to do | Links | Notes |
| :--- | :--- | :--- |
| **Animate, light, and render (Creators)** | [5-Minute Quickstart (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/guide/first-animation.html) · [User Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/guide/index.html) | Stylized Modern Toon V2 pipeline, viewport lighting, BepuMmd physics, and optional Classic D3D9/MME support |
| **Embed characters in `.NET 10` (Developers)** | [First Character Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/development/first-character.html) · [SDK 1.0.0 Contract](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/scripts/sdk/CONTRACT.md) | Run PMX/VMD evaluation on your own loop and clock—no editor UI or project files required |
| **Write plugins (Plugin API 3)** | [Plugin Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/development/plugins.html) | Neutral `Yukiori.Plugins.Contracts` for custom D3D12 styles, UI panels, workspace actions, and export hooks |
| **Explore code & roadmap** | [miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) · [Build Guide (ZH)](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html) · [Roadmap #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65) | `Yukiori.*` and `Mda.*` currently live side by side in `Yukiori.slnx` |

### Good to Know

- **One repository for now**: `Yukiori.*` and `Mda.*` are developed together in [luochenYukitsune/miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) while `Project-Yukiori` takes shape as the home for the ecosystem.
- **Release status**: Official public releases and public NuGet packages from the current `MPL-2.0` mainline are **not out yet**. You can build and test the single-character SDK (`1.0.0`) locally from source; older installers on [Releases](https://github.com/luochenYukitsune/miku-dance-advance/releases) keep their original scope and license.
- **Licensing**: Original mainline code and docs are under standard **MPL-2.0** (no Exhibit B; see [LICENSING.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md)). Earlier published versions remain `AGPL-3.0-only` (non-retroactive). Third-party components ([THIRD_PARTY_NOTICES.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md)) and user-supplied models, motions, audio, or textures keep their respective rights.

---

<a id="中文"></a>

## Yukiori（雪织）是什么？

做 **MikuDance Advance（MDA）** 的时候，我们不想把角色求值、物理和渲染永远关在一个编辑器里——把这层共用能力沉淀出来，就有了 **Yukiori（雪织）**。

它是一套用 **C# / `.NET 10`** 编写的虚拟角色与场景技术底座（首批面向 Windows 10/11 x64），同一套底层同时支撑**时间轴驱动**的创作工具与**运行时驱动**的实时程序。长远来看，我们希望它成长为一套以虚拟角色为核心的模块化游戏引擎；而 **MDA** 则是长在这套底座上的第一个产品——面向创作者的 MMD 动画制作与渲染编辑器。

```text
Yukiori 雪织底座 (C# / .NET 10 · Windows x64)
├── 共用内核    PMX/PMD/VMD/VPD · 骨骼 IK / 表情 · BepuMmd / Bullet · D3D12 现代卡通 V2 · Plugin API 3
├── 时间轴驱动  ──▶ MikuDance Advance (MDA)    面向创作者的 MMD 动画制作与渲染编辑器
└── 运行时驱动  ──▶ 独立实时宿主                无需启动编辑器，把角色直接接进自己的程序
```

### 从哪里开始

| 你想做什么 | 入口 | 说明 |
| :--- | :--- | :--- |
| **做动画、摆灯光、出视频（创作者）** | [5 分钟做出第一段动画](https://luochenyukitsune.github.io/miku-dance-advance/guide/first-animation.html) · [完整用户指南](https://luochenyukitsune.github.io/miku-dance-advance/guide/index.html) | 现代卡通 V2 默认管线、视口直接摆灯、默认 BepuMmd 物理，以及可选的传统 D3D9/MME 兼容层 |
| **把角色接进 `.NET 10` 程序（开发者）** | [用 Yukiori 接入第一个角色](https://luochenyukitsune.github.io/miku-dance-advance/development/first-character.html) · [SDK 1.0.0 契约](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/scripts/sdk/CONTRACT.md) | 宿主自管主循环与外部时钟，不依赖 MDA 界面或工程文件，可从源码打包本地验证包 |
| **给 MDA 写插件（Plugin API 3）** | [插件开发手册](https://luochenyukitsune.github.io/miku-dance-advance/development/plugins.html) | 基于中立契约 `Yukiori.Plugins.Contracts`，支持自定义 D3D12 画风、界面面板、工作区操作与导出扩展 |
| **看源码、构建与路线图** | [miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) · [从源码构建](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html) · [路线图 #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65) | 当前 `Yukiori.*` 与 `Mda.*` 同在 `Yukiori.slnx` 解决方案中并行演进 |

### 现阶段说明

- **仓库归属**：目前 Yukiori 底座与 MDA 编辑器仍在 [luochenYukitsune/miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) 共仓推进，`Project-Yukiori` 作为雪织生态的组织主页逐步完善。
- **发布进度**：基于当前 `MPL-2.0` 主线的**正式公开 Release** 与**公共 NuGet 包**均**尚未放行**；[Releases](https://github.com/luochenYukitsune/miku-dance-advance/releases) 中的历史安装包仍维持各自发布时的功能范围与 `AGPL-3.0-only` 许可（不追溯）。
- **开源许可**：当前主线原创代码与文档采用标准 **MPL-2.0**（不附 Exhibit B，见 [LICENSING.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md)）；第三方组件（[THIRD_PARTY_NOTICES.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md)）及用户自行导入的模型、动作、音频和贴图均保留各自原有权利。

---

<div align="center">

If you enjoy MMD or virtual character tech, feel free to explore, share ideas, or say hi.
<br>
如果你也喜欢 MMD 或虚拟角色技术，欢迎逛逛仓库、聊聊想法。

<br>

<sub>Special thanks to <a href="https://github.com/LyaQanYi">@LyaQanYi</a> for technical support · 特别鸣谢浅忆QanYi提供技术支持</sub>
<br>
<sub>Copyright (c) 2026 Project-Yukiori / luochen Yukitsune</sub>

</div>
