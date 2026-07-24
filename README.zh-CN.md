# NaviX

**每个应用，一套键盘。** NaviX 是面向 macOS 的键盘优先导航层：为可见控件生成短标签，按名称搜索界面，控制嵌套滚动区域；当应用没有暴露可用控件时，自动降级到通用坐标网格。

[English（默认）](README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [更多语言](README.md#navix)

## 免费体验

- 支持 Apple silicon 与 Intel 的 macOS 13+
- 免费试用 7 天，无需信用卡
- 当前 Mac 首次联网激活时开始计时
- 试用结束后可一次性购买

[下载最新版](https://github.com/RainLib/NaviX/releases/latest) · [打开产品官网](https://navix-keyboard.houshuai0816.chatgpt.site)

## 第一次操作

1. 打开 NaviX，并按 macOS 提示开启**辅助功能**和**输入监控**。
2. 在任意应用按 `⇧⌘Space`，为可见控件显示标签。
3. 输入完整标签即可执行；也可按 `Return` / `Space` 确认当前候选，按 `Esc` 退出。

## 默认快捷键

| 意图 | 快捷键 | 作用 |
| --- | --- | --- |
| 显示标签 | `⇧⌘Space` | 标记当前窗口中的可操作控件。 |
| 搜索界面 | `⇧⌘F` | 按控件名称快速查找。 |
| 滚动区域 | `⇧⌘J` | 选择并控制正确的滚动区域。 |
| 通用网格 | `⇧⌘K` | 操作自绘界面或远程桌面的任意坐标。 |
| 应用轮盘 | `⇧⌘A` | 打开或切换固定应用。 |

### 模式内按键

- **标签：**输入标签；`↑` / `↓` 或 `Control-N` / `Control-P` 移动候选；`Return` / `Space` 确认；`Esc` 取消。
- **搜索：**输入名称，`Return` 确认；在标签模式按 `/` 进入搜索；`Tab` / `Shift-Tab` 切换显示器。
- **滚动：**`H J K L`、`U D`、`gg` / `G`；按住 `Shift` 加速；`Tab` 或 `1–9/0` 切换区域。
- **网格：**最多输入三个字母缩小区域；`Backspace` 返回上一层；`Return` / `Space` 点击当前中心。
- **动作面板：**标签模式按 `;`，可选择普通点击、右击、双击、Command-click 或点击链。

快捷键可在 NaviX 设置中修改；冲突的全局组合会被拒绝。

## 工作方式与隐私

NaviX 优先使用 macOS 辅助功能控件，并在可用时融合 Chromium 的可见控件；同时支持调度中心、Dock、全屏 Space 和多显示器。如果完整扫描找不到业务控件，通用网格会自动接管。

常规导航在 Mac 本地处理。分发前请阅读[隐私说明](https://github.com/RainLib/NaviX/blob/main/PRIVACY.md)和[安全策略](https://github.com/RainLib/NaviX/blob/main/SECURITY.md)。

## 关于本仓库

Navix-Intro 只包含公开的产品介绍、用户操作说明和社区 Issue 模板。官网源代码、支付集成、试用与授权服务、签名代码、凭据和内部运维资料均保留在本介绍仓库之外的独立 NaviX 项目仓库中。

## 反馈与建议

[提交错误报告](https://github.com/RainLib/Navix-Intro/issues/new?template=bug_report.yml) · [提出功能建议](https://github.com/RainLib/Navix-Intro/issues/new?template=feature_request.yml) · [查看全部 Issues](https://github.com/RainLib/Navix-Intro/issues)

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。请勿在公开 Issue 中报告安全漏洞，请按照 NaviX 的[安全策略](https://github.com/RainLib/NaviX/blob/main/SECURITY.md)提交。macOS 版本目前处于发布前验证阶段，Windows 版本正在开发。
