<p align="center">
  <img src="assets/navix-icon.png" alt="NaviX logo" width="112" />
</p>

<h1 align="center">NaviX</h1>

<p align="center"><strong>Every app. One keyboard.</strong></p>
<p align="center">Stop chasing pixels. Turn visible intent into direct action.</p>

<p align="center">
  <a href="https://navix.rainlib.com/download"><strong>Download NaviX</strong></a>
  · <a href="https://navix.rainlib.com">Product website</a>
  · <a href="https://navix.rainlib.com/account">Manage license</a>
  · <a href="https://github.com/RainLib/NaviX-Intro/issues">Feedback</a>
</p>

[English (default)](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Bahasa Indonesia](README.id.md) · [Bahasa Melayu](README.ms.md) · [ไทย](README.th.md) · [Tiếng Việt](README.vi.md) · [العربية](README.ar.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt-PT.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## A faster relationship with your computer

Most desktop work repeats the same loop: leave the keyboard, find a pointer, search for a target, click, and return. NaviX shortens that loop. It reads the controls already visible on your screen, assigns compact keyboard labels, and lets you act without breaking focus.

<p align="center">
  <img src="assets/demos/labels.webp" alt="NaviX placing keyboard labels on visible controls" width="960" />
</p>

NaviX is not limited to one application or one kind of interface. It combines native macOS Accessibility information with visible Chromium controls when available. When an application exposes no meaningful controls, NaviX automatically falls back to a universal coordinate grid instead of leaving you at a dead end.

## One interaction model, six surfaces

### Labels — see it, type it, done

Press `⇧⌘Space`. Every actionable control receives a short, deterministic label. Type the full label to execute it, move through candidates with the keyboard, or open the action palette for right click, double click, Command-click, and click chains.

### Search — use the words you already recognize

Press `⇧⌘F`, or press `/` while Labels is open. Search a crowded interface by accessible name and press `Return` to act on the highlighted result.

<p align="center">
  <img src="assets/demos/search.webp" alt="NaviX searching visible controls by name" width="960" />
</p>

### Universal Grid — coordinates when meaning is unavailable

Press `⇧⌘K` to divide the active surface into stable keyboard regions. Refine with letters, use `Backspace` to move up, and press `Return` or `Space` to click the current center. Grid mode works with custom canvases, remote desktops, streamed interfaces, and other surfaces that do not expose a semantic control tree.

If a complete Labels scan finds no useful application controls, this same Grid opens automatically. NaviX prefers meaning when available and coordinates when not.

<p align="center">
  <img src="assets/demos/grid.webp" alt="NaviX Universal Grid reaching an interface without accessible controls" width="960" />
</p>

### Mission Control and Dock — command the whole workspace

NaviX recognizes confirmed Mission Control and App Exposé surfaces, labels visible windows, desktops, and Dock items, and keeps the normal desktop path isolated from overview-only scanning.

<p align="center">
  <img src="assets/demos/mission-control.webp" alt="NaviX labels in macOS Mission Control" width="960" />
</p>

### App Wheel — your working set, one gesture away

Press `⇧⌘A` to open the application wheel. Pin up to twenty apps, then launch or switch by label, arrow keys, Tab, or scrolling.

<p align="center">
  <img src="assets/demos/app-wheel.webp" alt="NaviX favorite application wheel" width="960" />
</p>

### Settings — make the interaction yours

Record custom global shortcuts, tune label appearance and motion, configure Grid previews and colors, adjust scrolling, manage ignored apps, inspect compatibility, and choose whether NaviX follows the system language.

<p align="center">
  <img src="assets/demos/settings.webp" alt="NaviX settings and appearance controls" width="960" />
</p>

## Default shortcuts

| Intent | Shortcut | What it does |
| --- | --- | --- |
| Show Labels | `⇧⌘Space` | Labels actionable controls in the current foreground window. |
| Search | `⇧⌘F` | Finds visible controls by name. |
| Scroll | `⇧⌘J` | Selects and drives the correct nested scroll region. |
| Universal Grid | `⇧⌘K` | Reaches any coordinate when controls are unavailable. |
| App Wheel | `⇧⌘A` | Opens or switches among pinned applications. |

### Keys inside a mode

- **Labels:** type a label; use `↑` / `↓` or `Control-N` / `Control-P` to change the candidate; `Return` or `Space` confirms; `Esc` closes.
- **Search:** type a name and press `Return`; `/` opens Search from Labels; `Tab` and `Shift-Tab` switch displays.
- **Scroll:** use `H J K L`, `U D`, `gg` / `G`; hold `Shift` for faster directional scrolling; use `Tab` or `1–9/0` to choose another region.
- **Grid:** type letters to refine the area; `Backspace` moves up; `Return` or `Space` clicks the current center.
- **Actions:** press `;` in Labels to choose primary click, right click, double click, Command-click, or a click chain.

All global shortcuts are editable in NaviX Settings. Conflicting shortcuts are rejected instead of silently replacing an existing command.

## Start in three steps

1. [Download NaviX](https://navix.rainlib.com/download) on a Mac running macOS 13 or later.
2. Open the app and allow **Accessibility** and **Input Monitoring** when macOS asks. Early Access builds without Developer ID notarization may also require **System Settings → Privacy & Security → Open Anyway**.
3. Press `⇧⌘Space` in any application and type a visible label.

Apple silicon and Intel are supported by the macOS package. The Windows edition remains under development.

## Trial, purchase, and license

- The full trial lasts seven calendar days and requires no credit card.
- The timer begins at the first online activation of that Mac, not at download.
- After the trial, NaviX is offered as a one-time purchase; current regional price and terms appear in Stripe Checkout before payment.
- Purchases are linked to the verified Google account used for Checkout. The account portal shows licenses and active devices.
- NaviX renews a signed device lease in the background. A temporary network interruption does not interrupt an already-valid offline lease; a revoked or refunded license cannot renew.

Keep the private purchase token shown after payment in a password manager. Never post a token, Checkout session, email address, or device identifier in a public issue.

## Local-first by design

Normal navigation processes Accessibility data, keyboard interaction, visible geometry, and optional local visual recognition on the Mac. NaviX does not need to upload interface text, typed content, or screenshots for ordinary navigation. Account, payment, trial, licensing, and update services process only the service information needed for those features.

Read the public [NaviX Privacy Policy](PRIVACY.md) and [Security Policy](SECURITY.md) before using or distributing the product.

## What belongs in this repository

`NaviX-Intro` is the public home for:

- product positioning and feature explanations;
- default shortcuts and user instructions;
- lightweight, privacy-reviewed product demonstrations;
- translations; and
- community bug reports and feature requests.

It intentionally contains no application source, website source, Stripe integration, trial or license service, signing code, credentials, private release operations, or customer data. Those remain in separate private NaviX repositories.

## Feedback and support

[Report a bug](https://github.com/RainLib/NaviX-Intro/issues/new?template=bug_report.yml) · [Request a feature](https://github.com/RainLib/NaviX-Intro/issues/new?template=feature_request.yml) · [View all issues](https://github.com/RainLib/NaviX-Intro/issues)

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue. Do not disclose security vulnerabilities, private account information, purchase details, or license tokens in public; use the private channel described in [SECURITY.md](SECURITY.md).

## Project status

The macOS edition is in Early Access validation. Windows support is under development. Product claims in this repository intentionally avoid unverified performance percentages.
