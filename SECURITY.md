# 安全策略 · Security Policy

## 报告安全漏洞 / Reporting a Vulnerability

如果你在 Yukiori、MDA 或本组织旗下仓库中发现安全漏洞（例如恶意模型/工程文件导致的内存越界、路径穿越、未授权文件写入、命令注入等），请**不要**直接在公开 Issue 中披露利用细节。

请通过以下方式私密反馈：

1. 在对应仓库的 **Security → Advisories → Report a vulnerability** 页面提交私密安全报告（若该仓库已启用）；
2. 或联系组织维护者，提供受影响版本/提交哈希、复现步骤（请勿附带第三方版权素材）及影响评估。

我们会尽快确认、评估并在修复后同步致谢与说明。

---

If you discover a security vulnerability in Yukiori, MDA, or any repository under **Project-Yukiori**, please **do not** disclose exploit details in a public issue. Use GitHub's private vulnerability reporting on the affected repository when available, or contact the maintainers privately with the affected commit/version, reproduction steps (without third-party copyrighted assets), and impact assessment.

## 插件安全边界说明 / Plugin Trust Model

- MDA 的 **Plugin API 3** 插件启用后与主程序运行在**同一进程与同一用户权限下，没有安全沙箱隔离**，并会加载插件声明的私有与原生依赖。
- 请**仅安装并启用来源可信的插件**。因用户主动启用不可信第三方插件造成的本地风险属于预期运行边界，而非沙箱逃逸漏洞。
- 涉及插件清单校验绕过、未启用插件被意外加载或越过明确声明的权限门控等问题，仍属于欢迎报告的安全问题。
