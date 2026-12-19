# 参与贡献 · Contributing to Project-Yukiori

感谢你对 **Yukiori（雪织）** 与 **MikuDance Advance（MDA）** 的关注与支持！

Thank you for your interest in contributing to **Yukiori** and **MikuDance Advance (MDA)**!

---

## 开始之前 / Before You Start

- 当前 `Yukiori.*` 底座与 `Mda.*` 编辑器同在主仓库 [luochenYukitsune/miku-dance-advance](https://github.com/luochenYukitsune/miku-dance-advance) 中推进。
- 大型架构改动或新功能提案，建议先查阅 [总路线图 #65](https://github.com/luochenYukitsune/miku-dance-advance/issues/65) 并通过 Issue 讨论范围与边界，避免重复劳动。
- 本地构建与测试环境请参考 [从源码构建指南](https://luochenyukitsune.github.io/miku-dance-advance/development/build.html)（`.NET SDK 10.0.102`，Windows 10/11 x64）。

## 基本约定 / Ground Rules

1. **模块边界（Module Boundaries）**
   - 保持基础内核中立（零 GPU / GUI / 引擎依赖）。
   - 保持现代渲染管线（D3D12 / Modern V2）与传统兼容层（D3D9 / MME / FX）相互独立。
   - 保持时间轴驱动（`Yukiori.Timeline`）与运行时驱动（`Yukiori.Realtime`）的解耦边界。

2. **版权素材与隐私卫生（Copyright & Privacy Hygiene）**
   - **严禁**将第三方版权模型（`.pmx`/`.pmd`）、动作（`.vmd`/`.vpd`）、特效（`.fx`）、商业或受限贴图、原版 MMD/MME 二进制或专有 SDK 二进制提交到公开仓库或 Issue 附件中；测试请使用最小化程序化夹具（fixtures）。
   - 提交的代码、注释、文档与测试中**不得包含**本机绝对路径、个人用户名或任何密钥/令牌。

3. **代码质量与测试（Quality & Testing）**
   - 保持 PR 改动聚焦，避免无关格式化或行尾（EOL/BOM）整文件重写。
   - 涉及 D3D12 真机设备的测试请标注 `[Trait("Category", "Gpu")]`，以便无头 CI 干净跳过。
   - 不要为了通过测试而放宽断言容差或降低画质；提交 PR 时请如实写明运行的命令及通过/失败/跳过计数。
   - 若修改了源码文件列表或三语界面文案（`zh-CN`/`en`/`ja`），请按仓库脚本同步索引与本地化校验。

4. **依赖变更（Dependencies）**
   - 新增或修改 NuGet / 原生依赖锁文件前，请先在 Issue 中说明原因并核对许可兼容性。

## 开源许可 / Licensing

向本组织旗下采用标准 **MPL-2.0（不附 Exhibit B）** 的主线仓库提交原创贡献，即表示你同意在相应仓库的开源许可条款下分发你的贡献。详见主仓库 [LICENSING.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/LICENSING.md) 与 [THIRD_PARTY_NOTICES.md](https://github.com/luochenYukitsune/miku-dance-advance/blob/main/THIRD_PARTY_NOTICES.md)。
