<p align="center">
  <img src="assets/navix-icon.png" alt="NaviX logo" width="112" />
</p>

<h1 align="center">NaviX</h1>

**모든 앱. 하나의 키보드.** NaviX는 macOS용 키보드 우선 탐색 계층입니다. 보이는 컨트롤에 짧은 라벨을 붙이고, 이름으로 검색하고, 중첩 스크롤 영역을 조작하며, 필요한 경우 Universal Grid로 모든 좌표에 도달합니다.

[English(기본)](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어** · [Deutsch](README.de.md) · [Français](README.fr.md) · [다른 언어](README.md#navix)

## 무료 체험

- Apple silicon 및 Intel의 macOS 13+
- 카드 없이 7일 무료 체험
- 이 Mac에서 처음 온라인 활성화할 때 시작
- 체험 후 한 번만 구매

[최신 버전 다운로드](https://navix.rainlib.com/download) · [제품 웹사이트](https://navix.rainlib.com)

<p align="center">
  <img src="assets/demos/labels.webp" alt="NaviX Labels demo" width="960" />
</p>

## 첫 명령

1. NaviX를 열고 macOS의 **손쉬운 사용**과 **입력 모니터링**을 허용합니다.
2. 어떤 앱에서든 `⇧⌘Space`를 눌러 보이는 컨트롤에 라벨을 표시합니다.
3. 라벨을 입력합니다. `Return` / `Space`로 선택하고 `Esc`로 닫습니다.

## 기본 단축키

| 목적 | 단축키 | 동작 |
| --- | --- | --- |
| 라벨 표시 | `⇧⌘Space` | 현재 창의 조작 가능한 컨트롤을 표시합니다. |
| 검색 | `⇧⌘F` | 이름으로 컨트롤을 찾습니다. |
| 스크롤 | `⇧⌘J` | 올바른 스크롤 영역을 선택하고 조작합니다. |
| Universal Grid | `⇧⌘K` | 사용자 정의 화면의 모든 좌표에 도달합니다. |
| 앱 휠 | `⇧⌘A` | 고정 앱을 열거나 전환합니다. |

### 모드 안의 키

- **라벨:** 라벨 입력, `↑` / `↓` 또는 `Control-N` / `Control-P`로 후보 이동, `Return` / `Space` 확인, `Esc` 취소.
- **검색:** 이름 입력 후 `Return`; 라벨에서 `/`로 검색; `Tab` / `Shift-Tab`으로 디스플레이 전환.
- **스크롤:** `H J K L`, `U D`, `gg` / `G`; `Shift`로 가속; `Tab` 또는 `1–9/0`으로 영역 전환.
- **그리드:** 최대 세 글자로 범위를 좁힘; `Backspace`로 한 단계 뒤로; `Return` / `Space`로 중앙 클릭.
- **동작:** 라벨에서 `;`를 눌러 우클릭, 더블클릭, Command-click 등을 선택.

단축키는 설정에서 바꿀 수 있으며 충돌하는 조합은 거부됩니다.

## 동작과 개인정보

NaviX는 macOS Accessibility를 우선 사용하고 가능한 경우 보이는 Chromium 컨트롤을 합칩니다. Mission Control, Dock, 전체 화면 Space, 여러 디스플레이도 지원합니다. 컨트롤이 없으면 Universal Grid가 자동으로 열립니다. 일반 탐색은 Mac 안에서 처리됩니다.

[개인정보](PRIVACY.md) · [보안](SECURITY.md)

## 이 저장소 소개

Navix-Intro에는 공개 제품 정보, 사용자 안내 및 Issue 템플릿만 포함됩니다. 웹사이트 소스, 결제, 체험판·라이선스 서비스, 서명 코드, 자격 증명 및 내부 운영 자료는 이 소개 저장소와 분리된 NaviX 프로젝트 저장소에 유지됩니다.

## 피드백

[버그 신고](https://github.com/RainLib/NaviX-Intro/issues/new?template=bug_report.yml) · [기능 제안](https://github.com/RainLib/NaviX-Intro/issues/new?template=feature_request.yml) · [모든 Issue 보기](https://github.com/RainLib/NaviX-Intro/issues)

Issue를 열기 전에 [CONTRIBUTING.md](CONTRIBUTING.md)를 읽어 주세요. 보안 취약점은 공개하지 말고 NaviX [보안 정책](SECURITY.md)을 따르세요. macOS 버전은 출시 전 검증 중이며 Windows 버전은 개발 중입니다.
