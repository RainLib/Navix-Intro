<p align="center">
  <img src="assets/navix-icon.png" alt="NaviX 标志" width="112" />
</p>

<h1 align="center">NaviX</h1>

<p align="center"><strong>每个应用，一套键盘。</strong></p>
<p align="center">停止追逐鼠标指针，让可见意图直接变成操作。</p>

<p align="center">
  <a href="https://navix.rainlib.com/download"><strong>下载 NaviX</strong></a>
  · <a href="https://navix.rainlib.com">产品官网</a>
  · <a href="https://navix.rainlib.com/account">管理许可证</a>
  · <a href="https://github.com/RainLib/NaviX-Intro/issues">反馈建议</a>
</p>

[English（默认）](README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [更多语言](README.md#navix)

## 一种更直接的电脑交互方式

日常电脑操作不断重复同一条路径：手离开键盘、寻找鼠标指针、在界面中搜索目标、点击，再回到键盘。NaviX 把这条路径缩短为“看到目标、输入标签、完成操作”，让注意力继续停留在内容和想法上。

<p align="center">
  <img src="assets/demos/labels.webp" alt="NaviX 为可见控件显示键盘标签" width="960" />
</p>

NaviX 不依赖某一个应用。它优先读取 macOS 原生辅助功能信息，并在可用时融合 Chromium 的可见控件。当应用完全没有暴露有意义的控件时，NaviX 会自动降级到通用坐标网格，不让自绘画布、远程桌面或串流界面成为操作死角。

## 六类界面，一套操作逻辑

### 标签模式：看到、输入、完成

按 `⇧⌘Space`，当前窗口中可操作的控件会获得简短且稳定的标签。输入完整标签即可执行；也可以用键盘移动当前候选，或打开动作面板执行右击、双击、Command-click 和点击链。

### 搜索模式：用你已经认识的文字定位

按 `⇧⌘F`，或在标签模式中按 `/`。输入控件名称，按 `Return` 执行高亮结果，适合按钮很多、层级复杂的界面。

<p align="center">
  <img src="assets/demos/search.webp" alt="NaviX 按名称搜索可见控件" width="960" />
</p>

### 通用网格：有语义时理解，无语义时定位

按 `⇧⌘K`，NaviX 会把当前界面划分成稳定的键盘区域。连续输入字母缩小范围，`Backspace` 返回上一层，`Return` 或 `Space` 点击当前区域中心。

如果一次完整的标签扫描没有找到可用业务控件，同一套网格会自动打开。因此 NaviX 能覆盖自绘界面、远程桌面、游戏串流和没有辅助功能树的内容。

<p align="center">
  <img src="assets/demos/grid.webp" alt="NaviX 通用网格操作没有辅助功能控件的界面" width="960" />
</p>

### 调度中心与 Dock：控制整个工作空间

NaviX 会在确认进入 Mission Control 或 App Exposé 后，为可见窗口、桌面空间和 Dock 项生成标签；普通桌面不会误触发总览扫描。

<p align="center">
  <img src="assets/demos/mission-control.webp" alt="NaviX 在 macOS 调度中心显示标签" width="960" />
</p>

### 应用轮盘：常用应用一步到达

按 `⇧⌘A` 打开应用轮盘。最多固定 20 个应用，通过标签、方向键、Tab 或滚轮快速启动和切换。

<p align="center">
  <img src="assets/demos/app-wheel.webp" alt="NaviX 常用应用轮盘" width="960" />
</p>

### 设置：把交互调整成你的习惯

你可以重新录制全局快捷键，调整标签主题、尺寸、偏移和动画，配置网格预览与颜色，改变滚动速度，管理忽略应用，查看兼容状态，并选择跟随系统语言。

<p align="center">
  <img src="assets/demos/settings.webp" alt="NaviX 设置与外观选项" width="960" />
</p>

## 默认快捷键

| 意图 | 快捷键 | 作用 |
| --- | --- | --- |
| 显示标签 | `⇧⌘Space` | 标记当前前台窗口中的可操作控件。 |
| 搜索界面 | `⇧⌘F` | 按名称查找可见控件。 |
| 滚动区域 | `⇧⌘J` | 选择并控制正确的嵌套滚动区域。 |
| 通用网格 | `⇧⌘K` | 在缺少控件语义时定位任意坐标。 |
| 应用轮盘 | `⇧⌘A` | 打开或切换固定应用。 |

### 模式内按键

- **标签：**输入标签；`↑` / `↓` 或 `Control-N` / `Control-P` 移动候选；`Return` / `Space` 确认；`Esc` 关闭。
- **搜索：**输入名称并按 `Return`；标签模式按 `/` 进入搜索；`Tab` / `Shift-Tab` 切换显示器。
- **滚动：**使用 `H J K L`、`U D`、`gg` / `G`；按住 `Shift` 加速；使用 `Tab` 或 `1–9/0` 切换区域。
- **网格：**输入字母缩小区域；`Backspace` 返回上一层；`Return` / `Space` 点击当前中心。
- **动作面板：**标签模式按 `;`，选择普通点击、右击、双击、Command-click 或点击链。

所有全局快捷键都可以在 NaviX 设置中修改。发生冲突时会明确拒绝，不会悄悄覆盖已有命令。

## 三步开始使用

1. 在 macOS 13 或更高版本的 Mac 上[下载 NaviX](https://navix.rainlib.com/download)。
2. 打开应用，并按系统提示允许**辅助功能**和**输入监控**。未使用 Developer ID 公证的 Early Access 构建还可能需要进入**系统设置 → 隐私与安全性 → 仍要打开**。
3. 在任意应用按 `⇧⌘Space`，输入屏幕上显示的标签。

macOS 包支持 Apple silicon 和 Intel；Windows 版本仍在开发中。

## 试用、购买与许可证

- 完整试用期为 7 个自然日，无需信用卡。
- 计时从当前 Mac 首次联网激活开始，而不是从下载开始。
- 试用结束后可一次性购买；Stripe 结账页会在付款前显示当前地区适用的价格与条款。
- 购买会关联到结账时使用的已验证 Google 账户；账号页可查看许可证与已激活设备。
- NaviX 在后台续签设备租约。短暂断网不会中断仍在有效离线期内的设备；已退款或撤销的许可证无法继续续签。

请把付款后显示的私密购买令牌保存在密码管理器中。不要在公开 Issue 中提交令牌、Checkout 会话、邮箱或设备标识。

## 本地优先的隐私设计

常规导航所需的辅助功能数据、键盘交互、可见几何信息和可选本地视觉识别均在 Mac 上处理。普通导航不需要上传界面文字、输入内容或截图。账号、支付、试用、许可证和更新服务只处理提供相应功能所必需的服务信息。

使用或分发产品前，请阅读公开的 [NaviX 隐私政策](PRIVACY.md)和[安全策略](SECURITY.md)。

## 本仓库的边界

`NaviX-Intro` 只包含：

- 公开产品定位和功能介绍；
- 默认快捷键和用户操作说明；
- 经过隐私检查的轻量演示素材；
- 多国语言文档；
- 社区错误报告与功能建议模板。

应用源码、官网源码、Stripe 支付、试用与许可证服务、签名代码、凭据、私有发布运维和客户数据均不进入本仓库，继续保留在独立的 NaviX 私有项目中。

## 反馈与支持

[提交错误报告](https://github.com/RainLib/NaviX-Intro/issues/new?template=bug_report.yml) · [提出功能建议](https://github.com/RainLib/NaviX-Intro/issues/new?template=feature_request.yml) · [查看全部 Issues](https://github.com/RainLib/NaviX-Intro/issues)

提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。请勿在公开 Issue 中披露安全漏洞、私密账户信息、购买信息或许可证令牌；安全问题请使用 [SECURITY.md](SECURITY.md) 中的私密渠道。

## 项目状态

macOS 版本目前处于 Early Access 验证阶段，Windows 版本正在开发中。本仓库不会使用未经验证的性能百分比作为产品宣传。
