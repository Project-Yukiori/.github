<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-light.svg">
  <img alt="Yukiori" src="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/yukiori-horizontal-light.svg" width="288">
</picture>

### Bring Virtual Characters to Life.

An open-source foundation for virtual characters and scenes.<br>面向虚拟角色与场景的开源技术底座

[English](#english) · [中文](#中文)　|　[Source](https://github.com/luochenYukitsune/miku-dance-advance) · [Docs](https://luochenyukitsune.github.io/miku-dance-advance/) · [Roadmap](https://github.com/luochenYukitsune/miku-dance-advance/issues/65)

Search QQ groups for **976311629** to join the conversation. · 在 QQ 中搜索群号，申请加入交流群。

</div>

## Target architecture · 目标架构

**Two drivers share one runtime.** Yukiori’s first application is **MikuDance Advance (MDA)**, an MMD animation editor. Scrub to frame 60 in MDA to check a pose, or play the same motion in a .NET app on its own clock.

**两种驱动共用一个运行时。** 雪织的首款应用是 MMD 动画编辑器 **MikuDance Advance（MDA）**。你可以在 MDA 里拖到第 60 帧检查姿势，也可以在自己的 .NET 程序里按实时时钟播放同一段动作。

<div align="center">
<a href="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/architecture-light.svg">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/architecture-light.svg">
  <img alt="Target architecture. MDA uses Timeline and external apps use Realtime. Both drivers share one runtime for animation, physics and scene data. 雪织目标架构。格式与资产模块和渲染器可独立使用中立的角色与场景数据。" src="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/architecture-light.svg" width="1080">
</picture>
</a>
</div>

<sub><a href="https://raw.githubusercontent.com/Project-Yukiori/.github/main/profile/assets/architecture-light.svg">Full size · 查看大图</a>　·　<a href="https://github.com/luochenYukitsune/miku-dance-advance/issues/65#架构硬性要求">Design notes · 设计说明</a>　·　Arrows point to dependencies. 箭头指向所依赖的模块或数据。</sub>

<a id="english"></a>

## Build with Yukiori

**C# · .NET 10 · Windows 10/11 x64**

A scene has one active driver at a time. **Timeline** seeks to a target frame. **Realtime** advances with elapsed time and input events. The shared runtime manages characters and scenes, evaluates animation, steps physics and publishes snapshots. Modern and Classic renderers can read these snapshots independently.

| Start here | Guides in Chinese |
| --- | --- |
| **Animate in MDA** · Load a PMX model, apply VMD motion and render a clip. | [First animation](https://luochenyukitsune.github.io/miku-dance-advance/guide/first-animation.html) · [User guide](https://luochenyukitsune.github.io/miku-dance-advance/guide/index.html) |
| **Embed a character** · Use the single-character SDK without starting MDA or creating a project. | [First character](https://luochenyukitsune.github.io/miku-dance-advance/development/first-character.html) · [SDK 1.0.0 contract](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/scripts/sdk/CONTRACT.md) |
| **Extend MDA** · Add a panel, an export hook or a D3D12 style with Plugin API 3. | [Plugin guide](https://luochenyukitsune.github.io/miku-dance-advance/development/plugins.html) · [Build from source](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html) |

**Availability.** The [main repository](https://github.com/luochenYukitsune/miku-dance-advance) contains both `Yukiori.*` and `Mda.*` in `Yukiori.slnx`. Build the current editor and SDK locally. The MPL-2.0 mainline has no public release or public NuGet packages yet. [Earlier installers](https://github.com/luochenYukitsune/miku-dance-advance/releases) retain their original features and AGPL-3.0-only license.

<a id="中文"></a>

## 使用雪织

**C# · .NET 10 · Windows 10/11 x64**

同一个场景在同一时刻只由一种驱动推进。**时间轴驱动**按目标帧定位，支持回跳。**运行时驱动**根据经过的时间和输入事件连续推进。两者共用的运行时负责管理角色与场景、计算动画、推进物理模拟并发布场景快照。现代与传统渲染器各自按需读取快照。

| 想做什么 | 从这里开始 |
| --- | --- |
| **做一段 MMD 动画**　导入 PMX 模型、套用 VMD 动作、摆灯并导出视频。 | [第一段动画](https://luochenyukitsune.github.io/miku-dance-advance/guide/first-animation.html) · [用户指南](https://luochenyukitsune.github.io/miku-dance-advance/guide/index.html) |
| **把角色接进 .NET 程序**　使用单角色 SDK，无需启动 MDA 或创建工程。 | [接入首个角色](https://luochenyukitsune.github.io/miku-dance-advance/development/first-character.html) · [SDK 1.0.0 契约](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/scripts/sdk/CONTRACT.md) |
| **给 MDA 写插件**　用 Plugin API 3 扩展面板、导出流程或 D3D12 画风。 | [插件手册](https://luochenyukitsune.github.io/miku-dance-advance/development/plugins.html) · [从源码构建](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html) |

**版本说明**　[主仓库](https://github.com/luochenYukitsune/miku-dance-advance)的 `Yukiori.slnx` 同时包含 `Yukiori.*` 与 `Mda.*`。当前可从源码构建编辑器与本地 SDK。MPL-2.0 主线尚未发布正式版或公共 NuGet 包。[历史安装包](https://github.com/luochenYukitsune/miku-dance-advance/releases)保留各自发布时的功能范围与 AGPL-3.0-only 许可。

<details>
<summary>Formats, physics &amp; rendering · 格式、物理与渲染</summary>

| Area · 模块 | Support · 能力 |
| --- | --- |
| Models & motion · 模型与动作 | PMX / PMD · VMD / VPD · Bone IK & morphs · 骨骼 IK 与表情 |
| Physics · 物理 | BepuMmd for new projects · 新工程默认 BepuMmd<br>Bullet 2.75 for imported PMM and legacy v2–v9 projects · 导入 PMM 及旧版 v2–v9 工程沿用 Bullet 2.75 |
| Rendering · 渲染 | Modern V2 · D3D12 · 现代卡通渲染<br>Classic · D3D9 / MME · 传统兼容渲染 |
| Plugins · 插件 | Plugin API 3 · `Yukiori.Plugins.Contracts` · Panels, workspace actions, styles and export hooks · 面板、工作区操作、画风与导出扩展 |

</details>

### License · 开源许可

Original mainline code and documentation are licensed under [MPL-2.0](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md) without Exhibit B. [Third-party components](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md) and user assets retain their own terms.

主线原创代码与文档采用标准 [MPL-2.0](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md)（不附 Exhibit B）。[第三方组件](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md)及用户导入的模型、动作、音频和贴图各自保留原有权利。

---

<div align="center">

[Contribute · 参与贡献](https://github.com/Project-Yukiori/.github/blob/main/CONTRIBUTING.md)　·　[Share an idea · 交流想法](https://github.com/luochenYukitsune/miku-dance-advance/issues)

<sub>Special thanks to <a href="https://github.com/LyaQanYi">@LyaQanYi</a> for technical support · 特别鸣谢浅忆QanYi提供技术支持</sub><br><sub>Copyright (c) 2026 Project-Yukiori / luochen Yukitsune</sub>

</div>
