# NaviX

**Every app. One keyboard.** NaviX is a keyboard-first navigation layer for macOS. It turns visible controls into short labels, lets you search an interface by name, drives nested scroll regions, and falls back to a universal coordinate grid when an app exposes no usable controls.

[English (default)](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt-PT.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Try NaviX

- macOS 13 or later, on Apple silicon or Intel
- Seven-day free trial, no credit card required
- The trial begins on the first online activation of the Mac
- One-time purchase after the trial

[Download the latest release](https://github.com/RainLib/NaviX/releases/latest) · [Open the product website](https://navix-keyboard.houshuai0816.chatgpt.site)

## Your first command

1. Open NaviX and enable **Accessibility** and **Input Monitoring** when macOS asks.
2. In any application, press `⇧⌘Space` to reveal labels on visible controls.
3. Type a complete label to act, or use `Return` / `Space` to confirm the highlighted target. Press `Esc` to close NaviX.

## Default shortcuts

| Intent | Shortcut | What it does |
| --- | --- | --- |
| Show labels | `⇧⌘Space` | Labels the actionable controls in the current window. |
| Search | `⇧⌘F` | Finds controls by the words you already recognize. |
| Scroll | `⇧⌘J` | Chooses and drives the correct scroll region. |
| Universal Grid | `⇧⌘K` | Reaches any coordinate in custom-drawn or remote interfaces. |
| App wheel | `⇧⌘A` | Opens or switches among your pinned applications. |

### Keys inside a mode

- **Labels:** type a label; use `↑` / `↓` or `Control-N` / `Control-P` to move the current candidate; `Return` or `Space` confirms; `Esc` cancels.
- **Search:** type a name; `Return` confirms; `/` opens search from Labels; `Tab` and `Shift-Tab` switch displays.
- **Scroll:** use `H J K L`, `U D`, `gg` / `G`; hold `Shift` for faster directional scrolling; use `Tab` or `1–9/0` to select another region.
- **Grid:** type up to three letters to refine the area; `Backspace` moves up one level; `Return` or `Space` clicks the current center.
- **Actions:** press `;` in Labels to choose primary click, right click, double click, Command-click, or a click chain.

Shortcuts can be changed in NaviX Settings. Conflicting global shortcuts are rejected so a command never silently disappears.

## How NaviX reaches every surface

NaviX prefers native macOS Accessibility controls and combines them with visible Chromium controls when available. It also supports Mission Control, Dock items, full-screen spaces, and multiple displays. If a complete scan finds no app controls, Universal Grid opens automatically so custom canvases and remote desktops do not become dead ends.

Normal navigation is processed locally on the Mac. Optional browser and vision fallbacks are explicit, local-first features. Read the [privacy notice](https://github.com/RainLib/NaviX/blob/main/PRIVACY.md) and [security policy](https://github.com/RainLib/NaviX/blob/main/SECURITY.md) before distribution.

## About this repository

Navix-Intro contains only public product information, user instructions, and community issue templates. Website source code, payment integration, trial and license services, signing code, credentials, and internal operations remain in separate NaviX project repositories outside this introduction repository.

## Feedback

[Report a bug](https://github.com/RainLib/Navix-Intro/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/RainLib/Navix-Intro/issues/new?template=feature_request.yml) · [View all issues](https://github.com/RainLib/Navix-Intro/issues)

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue. Do not report security vulnerabilities in public issues; follow the NaviX [security policy](https://github.com/RainLib/NaviX/blob/main/SECURITY.md).

## Project status

The macOS edition is in pre-release validation. Windows support is under development. Product claims in this repository intentionally avoid unverified performance percentages.
