# Web Page Screensaver for Windows

<p align="center">
  <strong>Turn web pages into a customizable Windows screensaver, powered by Microsoft Edge WebView2.</strong>
</p>

<p align="center">
  <a href="https://github.com/mscottsewell/WebPage-Screensaver"><img src="https://img.shields.io/github/stars/mscottsewell/WebPage-Screensaver?style=social" alt="GitHub stars"></a>
  <a href="LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-orange" alt="MIT License"></a>
</p>

Configure one or more web pages and display them as a screensaver. This repository is the maintained project home for **Web Page Screensaver**.

## Features

- **Per-display playlists**: Configure different URLs, rotation intervals, and zoom settings for each monitor.
- **Multi-monitor layouts**: Span one screensaver across the desktop, mirror the same playlist on each display, or configure displays separately.
- **Flexible rotation**: Set a display interval, optionally shuffle pages, or add a per-page duration with `URL|seconds`.
- **Privacy by default**: InPrivate browsing is enabled by default; audio is muted by default.
- **Activity control**: Choose whether mouse or keyboard activity closes the screensaver; Escape remains an exit shortcut.
- **Clock options**: Add a clock overlay in any corner, with a built-in clock fallback when a page cannot load.
- **Preview and settings backup**: Preview a selected page and export or import settings as JSON.
- **Windows-aware interface**: The settings UI follows the Windows light/dark theme and display language (English or Korean); unsupported languages use English.
- **Responsive settings window**: DPI-aware layout adapts to the available screen space.

## Requirements

- Windows 11 or later
- [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)

## Download and install

1. Download [Webview2_WebPage_Screensaver.zip](https://github.com/mscottsewell/WebPage-Screensaver/releases/download/v1.0.7-fork.1/Webview2_WebPage_Screensaver.zip) from the [v1.0.7-fork.1 release](https://github.com/mscottsewell/WebPage-Screensaver/releases/tag/v1.0.7-fork.1), not the automatically generated source archive.
2. Extract the entire ZIP to a permanent folder, keeping the supporting files alongside `Webview2_WebPage_Screensaver.scr`. Right-click the `.scr` file and select **Install** or **Test**.
3. Use **Settings...** in Windows Screen Saver Settings to configure the pages and display options.

## Build from source

1. Clone this repository: `https://github.com/mscottsewell/WebPage-Screensaver.git`
2. Open `Webview2_WebPage_Screensaver.sln` in Visual Studio with the .NET desktop development workload installed.
3. Restore the NuGet packages.
4. Build the `Release` configuration for `Any CPU` or `x64`.
5. Find `Webview2_WebPage_Screensaver.scr` in `bin\Release`.

### Settings preview

| Dark mode | Light mode |
| :---: | :---: |
| <img width="420" alt="Settings in dark mode" src="assets/screenshot_dark.png" /> | <img width="420" alt="Settings in light mode" src="assets/screenshot_light.png" /> |

## 한국어

Microsoft Edge WebView2를 사용하여 웹 페이지를 Windows 화면 보호기로 표시합니다. 이 저장소가 **Web Page Screensaver**의 유지 관리 프로젝트입니다.

### 주요 기능

- **모니터별 재생 목록**: 각 모니터에 표시할 URL, 전환 간격, 확대/축소를 개별 설정할 수 있습니다.
- **다중 모니터 레이아웃**: 전체 화면 연결(Span), 동일 화면 복제(Mirror), 모니터별 개별 설정(Separate)을 지원합니다.
- **유연한 페이지 전환**: 전환 간격과 무작위 순서를 설정하고, `URL|초` 형식으로 페이지별 표시 시간을 지정할 수 있습니다.
- **기본 개인정보 보호**: InPrivate 브라우징과 오디오 음소거가 기본으로 켜져 있습니다.
- **사용자 입력 처리**: 마우스나 키보드 입력 시 화면 보호기를 종료할지 설정할 수 있으며, Esc 키로 언제든 종료할 수 있습니다.
- **시계 기능**: 화면 모서리 네 곳 중 원하는 위치에 시계를 표시하고, 웹 페이지를 불러오지 못할 때 기본 시계를 표시합니다.
- **미리보기 및 설정 백업**: 페이지 미리보기와 JSON 설정 내보내기/가져오기를 지원합니다.
- **Windows 환경 연동**: 설정 화면이 Windows 라이트/다크 테마와 표시 언어를 따릅니다. 한국어가 아니면 영어를 사용합니다.
- **화면 크기 대응**: DPI와 화면 작업 영역에 맞춰 설정 창 레이아웃을 조정합니다.

### 요구 사항

- Windows 11 이상
- [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48)
- [Microsoft Edge WebView2 런타임](https://developer.microsoft.com/microsoft-edge/webview2/)

### 다운로드 및 설치

1. [v1.0.7-fork.1 릴리스](https://github.com/mscottsewell/WebPage-Screensaver/releases/tag/v1.0.7-fork.1)에서 자동 생성된 소스 코드 압축 파일이 아닌 [Webview2_WebPage_Screensaver.zip](https://github.com/mscottsewell/WebPage-Screensaver/releases/download/v1.0.7-fork.1/Webview2_WebPage_Screensaver.zip)을 다운로드합니다.
2. ZIP 전체를 계속 사용할 폴더에 풉니다. `Webview2_WebPage_Screensaver.scr`과 지원 파일을 같은 폴더에 두고, `.scr` 파일을 마우스 오른쪽 버튼으로 클릭해 **설치** 또는 **테스트**를 선택합니다.
3. Windows 화면 보호기 설정에서 **설정...** 버튼을 눌러 웹 페이지와 화면 옵션을 구성합니다.

### 소스 코드 빌드

1. 저장소를 복제합니다: `https://github.com/mscottsewell/WebPage-Screensaver.git`
2. Visual Studio에서 `Webview2_WebPage_Screensaver.sln`을 엽니다. .NET 데스크톱 개발 워크로드가 필요합니다.
3. NuGet 패키지를 복원합니다.
4. `Release` 구성과 `Any CPU` 또는 `x64` 플랫폼으로 빌드합니다.
5. `bin\Release` 폴더에서 `Webview2_WebPage_Screensaver.scr` 파일을 확인합니다.

### 설정 화면 미리보기

| 다크 모드 | 라이트 모드 |
| :---: | :---: |
| <img width="420" alt="다크 모드 설정 화면" src="assets/screenshot_ko_dark.png" /> | <img width="420" alt="라이트 모드 설정 화면" src="assets/screenshot_ko_light.png" /> |

