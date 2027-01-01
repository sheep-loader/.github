[中文](README.md) | [English](README.en.md)

# Sheep Loader

**《文明时代 3》模组加载器与工具链**

面向电脑端（Windows / Linux，后者通过 Wine 运行）与 Android 的模组加载、运行时接口、安装诊断与发布工具。当前主线版本 **1.0.0**，`loaderApi` 兼容契约已冻结；PC 端加载器与 Android 端主线均已在 **1.0.0** 正式开源并公开仓库。

> 本组织只提供加载器、接口、工具、示例与文档，不包含任何游戏文件、安卓安装包、游戏类或游戏资源；使用前请自备合法游戏副本。

> **关于“抄袭”指控的回应：** rainfall团队还是先把sheep-loader抄袭明白再去谈论我是不是抄袭了吧。相关文章见 [`like_rf`](https://github.com/sheep-loader/like_rf)。

## 仓库

| 仓库 | 内容 | 许可证 |
|---|---|---|
| [`sheep-loader`](https://github.com/sheep-loader/sheep-loader) | **公开仓库**（当前 **1.0.0**）：电脑端加载器、`sheep-api`、`sheep-installer` 与文档/示例。支持 Mixin/ASM（22 个目标类 / 67 条钩子）、数据与语言覆盖、JSON 补丁、声明式规则、JavaScript 脚本沙箱、代码模组、Scene2D 自定义界面、模组管理器、诊断/回滚/安全模式、签名与更新检查。 | GPL-3.0-or-later 或经书面授权的 Sheep Authorized Closed-Source License |
| [`sheep-loader-android`](https://github.com/sheep-loader/sheep-loader-android) | **公开仓库**（当前 **1.0.0**）：Sheep Mobile，Android 安装包本地改包与重签名工具、手机运行时 DEX、共享电脑端基线；支持数据/规则/语言覆盖与 DEX 代码模组。 | 同上（双许可） |
| [`sheep-android-mixin`](https://github.com/sheep-loader/sheep-android-mixin) | Android Mixin 翻译最小可行版本：把 JVM Mixin 模组翻译为 Android 固定钩子事件后端（`@Inject` 的 `HEAD` / `RETURN` / `TAIL`，当前 13 个目标方法）。 | 同上（双许可） |
| [`sheep-adwaita`](https://github.com/sheep-loader/sheep-adwaita) | Sheep Adwaita Theme：GTK4 / libadwaita 风格的共享 Scene2D 界面主题与可复用组件库，支持 PC + Android；包含程序化浅/深色令牌、按钮/输入/列表/卡片/对话框/Toast 等控件，以及双语主题 Demo / 设置页。 | 同上（双许可） |
| [`sheep-mods`](https://github.com/sheep-loader/sheep-mods) | 可独立安装的示例与实用模组：`sheep-fontfix` 中文字体修复（独立实现，与团协会无关；源码位于 `font_chinese_fix/`）、玄星汉化 v2.34 转换包、8218 彩蛋模组，以及构建工具。 | 各组件/第三方许可证分别适用（含 OFL 1.1、CC BY-NC-SA 4.0 等） |
| `sheep-crypto` | **私有闭源组件**：`sheep-crypt-v1` 加密模组运行时、打包工具与参考密钥服务端。不在此组织开源范围内。 | 专有许可；编译产物可免费再分发，但须保留 `Based on sheep-loader` 与 `Copyright (C) 2026 sheep_mc` |

## 核心能力

- **电脑端运行时**：Sponge Mixin / ASM 字节码变换、数据/资源/语言覆盖、JSON 补丁、规则、脚本、代码模组、Scene2D 界面、事件与动作接口，以及安装、升级、回滚、诊断、安全模式和启动恢复。
- **Android**：安卓安装包改包与重签名工具、移动运行时 DEX、固定钩子包装点、数据/规则覆盖与 DEX 代码模组加载；Mixin 通过电脑端翻译器转换为 Android 钩子。
- **接口兼容性**：`loaderApi` 使用 SemVer 范围校验；自 0.9.3 起固化接口冻结与兼容规范（0.9.0+ / 1.0），详见各仓库的 `docs/API_STABILITY.md`。
- **发布与工程**：GitHub Actions 测试/发布、可复现打包、`.sha256` 校验、签名与更新检查；发布资产统一通过各仓库的 **GitHub Releases** 分发，`release/` / `dist/` 不入库。

## 文档与社区

- 使用、架构、模组格式、接口与构建文档位于各仓库的 `README.md` / `docs/`。
- 贡献前请阅读对应仓库的 `CONTRIBUTING.md`、`CLA.md`（如适用）与 `CODE_OF_CONDUCT.md`；核心/路线改动需先与维护者沟通。
- 安全问题请按各仓库的 `SECURITY.md` 私下报告，不要公开提交问题单。
- 支持渠道见各仓库的 `SUPPORT.md` 或联系维护者 [`@sheep-mc`](https://github.com/sheep-mc)（QQ：`2138896671`）。

## 许可证与边界

- `sheep-loader`、`sheep-loader-android`、`sheep-android-mixin`、`sheep-adwaita`：**GPL-3.0-or-later** 或 **Sheep Authorized Closed-Source License** 双许可；闭源选项须事先取得版权持有人 `sheep_mc` 的书面授权，并保留 `Based on sheep-loader` 与版权声明。
- `sheep-crypto`：私有闭源软件，不属于 GPL 或其他开源许可证范围；仅按 `LICENSE` 与另行书面授权使用。编译后的二进制可免费再分发，但必须保留 `Based on sheep-loader` 与 `Copyright (C) 2026 sheep_mc`。
- `sheep-mods` 中的第三方字体、汉化文本与素材遵循各自许可证与声明，详见对应目录的 `THIRD-PARTY-NOTICES.md`、`.meta/NOTICE.md`。
- 本组织不包含《文明时代 3》游戏文件、游戏类、安卓安装包或受版权保护的资源；请勿将本项目用于绕过游戏许可、第三方数字版权管理或侵犯他人版权。
