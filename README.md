# LyricsOverlay-forza-horizon-6

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<br />
<p align="center">
  <a href="https://github.com/Halley0311/LyricsOverlay-forza-horizon-6">
    <img src="app.ico" alt="Logo" width="80" height="80">
  </a>
  <h3 align="center">其實是為了玩遊戲聽音樂看mv學語言又不想花錢買做的 — 桌面極簡歌詞秀 🎵✨</h3>
  <p align="center">
    Windows 桌面極簡雙行歌詞懸浮掛件，專為 Windows 版 Apple Music 與 YouTube Music 官方應用程式設計。
    也可以當作youtube影片的懸浮視窗播放器 
  </p>
</p>

---

## 🌐 Please choose your language / 請選擇您的語言

<details>
<summary>🇹🇼 繁體中文 (Traditional Chinese)</summary>

### 上手指南

#### 開發前的配置要求
*   **作業系統**：Windows 10 / 11 (64-bit)
*   **音樂播放器**：Windows Microsoft Store 版的 Apple Music 官方應用程式 或 YouTube Music
*   **執行元件**：WebView2 Runtime 執行階段 (Windows 11 已內建)
*   **編譯環境 (僅開發者需要)**：.NET SDK 10.0 或更高版本

#### 安裝與執行步驟
##### 方式 A：直接下載使用 (免安裝免編譯)
1. 前往 GitHub **Releases** 頁面，下載最新的打包壓縮檔 `LyricsOverlay_Release.zip`。
2. 將壓縮檔解壓縮至任意資料夾（例如 `C:\Program Files\LyricsOverlay`）。
3. 雙擊執行資料夾內的 **`LyricsOverlay.Launcher.exe`**。
   * 程式會在背景啟動，並在 Windows 右下角系統匣（Tray）顯示應用程式圖標。
   * 開啟 Apple Music 開始播放音樂時，歌詞懸浮窗便會自動出現在最上層。
   * 欲關閉程式，在系統匣圖標按右鍵，選擇 **Exit Program**。

##### 方式 B：從原始碼自行編譯
1. 克隆此倉庫：
   ```sh
   git clone https://github.com/Halley0311/LyricsOverlay-forza-horizon-6.git
   ```
2. 雙擊執行專案根目錄底下的 **`build-all.bat`** 進行一鍵編譯與打包。
3. 進入 `publish\output` 資料夾，雙擊執行 **`LyricsOverlay.Launcher.exe`** 即可啟動。

---

### 文件目錄說明
```text
.
├── .gitignore
├── app.ico                            # 專案預設圖示
├── build-all.bat                      # 一鍵自動編譯發佈批次檔
├── create-desktop-lnk.ps1             # 建立桌面啟動捷徑的 PowerShell 腳本
├── README.md                          # 專案說明文件
│
├── AppleMusicLyricsOverlay/           # WPF 懸浮視窗主專案
│   └── Views/                         # 歌詞懸浮窗與 MV 視窗 UI 邏輯
└── LyricsOverlay.Launcher/            # 免控制台背景系統匣啟動器專案
```

---

### 功能特色
*   **左右分欄 (Side-by-Side) 排版**：左側常駐顯示當前歌曲名稱與歌手名，右側為歌詞滾動欄與隱藏式控制面板。
*   **高品質立體陰影字體 (DropShadow)**：所有文字皆套用 WPF 陰影效果，亮色桌面上也極清晰。
*   **適應型尺寸切換**：視窗寬度可在 `500px`、`560px` 與 `620px` 之間循環切換並自動置中。
*   **MV 模式與智慧型 CC 字幕系統**：內嵌 WebView2 YouTube 播放器，可循環切換字幕軌語系。
    *   ⚠️ **MV 模式使用建議**：建議開啟 Chrome 瀏覽器並以播放 YouTube 影片的方式進行，以確保影音完全同步。使用 YouTube Music 應用程式播放時，由於音源差異可能會有不同步的情況。
*   **微調控制與鎖定**：提供面板微調歌詞延遲時間（`-3000ms` 至 `+3000ms`），並可鎖定掛件防止誤觸拖動。
*   ⚠️ **控制器限制**：目前版本暫時還不支援使用遊戲手把（控制器）來控制曲目的功能。

---

### 使用到的框架與技術
*   **WPF (Windows Presentation Foundation)** - 核心視窗渲染與桌面置頂掛件
*   **Microsoft.Web.WebView2** - MV 模式下嵌入高效 YouTube IFrame API 播放器
*   **Windows SMTC** - 監聽 Windows 系統媒體廣播以精準獲取 Apple Music 的進度與曲目
*   **LRCLIB API** - 免費、免金鑰的高品質同步歌詞庫

---

### 貢獻者與授權
1. Fork 本項目
2. 創建您的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交您的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 開啟一個 Pull Request

#### 作者
*   **Halley0311** - *Initial work & Project Lead* - [GitHub Profile](https://github.com/Halley0311)

#### 鳴謝
*   [Best-README-Template](https://github.com/shaojintian/Best_README_template) - 專案文件範本提供者
*   [LRCLIB](https://lrclib.net/) - 提供高品質同步歌詞資料庫
*   [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) - 支援高效嵌入 YouTube IFrame
*   [Shields.io](https://shields.io/) - 提供美觀的專案徽章

</details>

<details>
<summary>🇺🇸 英語 (English)</summary>

### Getting Started

#### Prerequisites
*   **Operating System**: Windows 10 / 11 (64-bit)
*   **Music Player**: Official Apple Music app from Windows Microsoft Store, or YouTube Music.
*   **Prerequisites**: [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (Pre-installed on Windows 11)
*   **Build Environment (Developers Only)**: .NET SDK 10.0 or higher.

#### Installation and Running
##### Option A: Direct Download (Ready to use)
1. Go to the GitHub Releases page and download the latest zip package `LyricsOverlay_Release.zip`.
2. Extract the package to any folder.
3. Double-click **`LyricsOverlay.Launcher.exe`**.
   * The program will run in the background, with an icon appearing in the system tray.
   * Play music in Apple Music, and the lyrics overlay window will automatically display on top.
   * To close, right-click the system tray icon and select **Exit Program**.

##### Option B: Build from Source Code
1. Clone this repository:
   ```sh
   git clone https://github.com/Halley0311/LyricsOverlay-forza-horizon-6.git
   ```
2. Double-click **`build-all.bat`** in the root directory to compile.
3. Go to `publish\output` and run **`LyricsOverlay.Launcher.exe`**.

---

### Directory Structure
```text
.
├── .gitignore
├── app.ico                            # Default application icon
├── build-all.bat                      # One-click build script
├── create-desktop-lnk.ps1             # PowerShell script to create desktop shortcut
├── README.md                          # Project documentation
│
├── AppleMusicLyricsOverlay/           # WPF Main Lyrics Overlay Project
│   └── Views/                         # Overlay UI & MV window logic
└── LyricsOverlay.Launcher/            # Console-free background system tray launcher
```

---

### Key Features
*   **Minimalist Side-by-Side Layout**: Left panel displays track info; right panel shows scrollable double-line lyrics.
*   **High-Quality DropShadow Font**: All text features WPF drop shadow effects, ensuring clarity on light-colored desktops.
*   **Adaptive Size Toggling**: Cycle window width among `500px`, `560px`, and `620px` with auto-centering.
*   **MV Mode & Smart CC Subtitles**: Embeds a WebView2 YouTube player with cyclic subtitle language switching.
    *   ⚠️ **Usage Tip for MV Mode**: It is highly recommended to use Chrome and play songs as YouTube videos to ensure perfect audio-video synchronization. Playing in the YouTube Music app may cause desync.
*   **Fine-tuning & Window Lock**: Adjust lyric offset manually (`-3000ms` to `+3000ms`) and lock the widget to prevent dragging.
*   ⚠️ **Controller Limitations**: Gamepad/controller track controls are currently not supported in this version.

---

### Technologies
*   **WPF** - Core window rendering and desktop overlay layout.
*   **Microsoft.Web.WebView2** - Embedded YouTube IFrame API player for MV mode.
*   **Windows SMTC** - Media broadcasting listener to sync playback state.
*   **LRCLIB API** - Free, keyless high-quality synchronized lyrics database.

---

### Contributing & License
1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

#### Authors
*   **Halley0311** - *Initial work & Project Lead* - [GitHub Profile](https://github.com/Halley0311)

#### Acknowledgements
*   [Best-README-Template](https://github.com/shaojintian/Best_README_template) - Project documentation template provider.
*   [LRCLIB](https://lrclib.net/) - Free high-quality synchronized lyrics API database.
*   [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) - Fast YouTube IFrame embedding support.
*   [Shields.io](https://shields.io/) - Beautiful project status badges.

</details>

<details>
<summary>🇯🇵 日本語 (Japanese)</summary>

### スタートガイド

#### 動作環境と要件
*   **OS**：Windows 10 / 11 (64-bit)
*   **音楽プレイヤー**：Windows Microsoft Store版の Apple Music 公式アプリ または YouTube Music
*   **必須ランタイム**：WebView2 Runtime (Windows 11には標準搭載されています)
*   **開発環境 (ビルド用)**：.NET SDK 10.0 以降

#### インストールと実行手順
##### 方法 A：ダウンロードして使用する (ビルド不要)
1. 最新の圧縮ファイル `LyricsOverlay_Release.zip` をダウンロードします。
2. 圧縮ファイルを任意のフォルダに解凍します。
3. フォルダ内の **`LyricsOverlay.Launcher.exe`** をダブルクリックして実行します。
   * アプリはバックグラウンドで起動し、システムトレイにアイコンが表示されます。
   * 音楽を再生すると、歌詞ウィジェットが自動的に最前面に表示されます。
   * アプリを終了するには、システムトレイのアイコンを右クリックし、**Exit Program** を選択します。

##### 方法 B：ソースコードからビルドする
1. リポジトリをクローンします：
   ```sh
   git clone https://github.com/Halley0311/LyricsOverlay-forza-horizon-6.git
   ```
2. **`build-all.bat`** を実行してビルドします。
3. `publish\output` フォルダの **`LyricsOverlay.Launcher.exe`** を実行します。

---

### フォルダ構成
```text
.
├── .gitignore
├── app.ico                            # デフォルトアイコン
├── build-all.bat                      # ワンクリックビルド用バッチファイル
├── create-desktop-lnk.ps1             # デスクトップショートカット作成用PowerShellスクリプト
├── README.md                          # プロジェクト説明ドキュメント
│
├── AppleMusicLyricsOverlay/           # WPFメインウィジェットプロジェクト
│   └── Views/                         # ウィジェットUIおよびMVウィンドウのロジック
└── LyricsOverlay.Launcher/            # タスクトレイ常駐型ランチャープロジェクト
```

---

### 機能と特徴
*   **左右分割レイアウト (Side-by-Side)**：左側に曲名とアーティスト名、右側に同期スクロールする2行の歌詞を表示します。
*   **高品質ドロップシャドウフォント**：テキストにWPF의シャドウ効果を適用しており、明るいデスクトップ上でも非常にクリアに表示されます。
*   **サイズ適応切り替え**：ウィンドウ幅を `500px`、`560px`、`620px` に切り替え可能です。
*   **MVモードと字幕システム**：WebView2によるYouTubeプレイヤーを内蔵し、字幕言語の切り替えをサポート。
    *   ⚠️ **MVモードに関する推奨事項**：音と映像を完全に同期させるため、Chromeブラウザを開いてYouTube動画として再生することを強く推奨します。YouTube Musicアプリ再生時には同期がずれる場合があります。
*   **微調整コントロールとロック**：歌詞のディレイ時間を手動微調整（`-3000ms` から `+3000ms`）でき、誤操作を防ぐロック機能も備えています。
*   ⚠️ **コントローラー制限**：現時点では、ゲームパッド（コントローラー）による曲操作機能には対応していません。

---

### 使用技術
*   **WPF** - メインウィンドウのレンダリング。
*   **Microsoft.Web.WebView2** - MVモードにおけるYouTube IFrame APIの組み込み。
*   **Windows SMTC** - 曲情報を監視するためのシステムメディアコントロール。
*   **LRCLIB API** - 同期歌詞の無料データベース。

---

### コントリビューター
1. プロジェクトをForkします
2. フィーチャーブランチを作成します (`git checkout -b feature/AmazingFeature`)
3. 変更をコミットします (`git commit -m 'Add some AmazingFeature'`)
4. ブランチをプッシュします (`git push origin feature/AmazingFeature`)
5. Pull Requestを作成します

#### 開発者
*   **Halley0311** - *Initial work & Project Lead* - [GitHub Profile](https://github.com/Halley0311)

#### 謝辞
*   [Best-README-Template](https://github.com/shaojintian/Best_README_template) - ドキュメントテンプレートの提供
*   [LRCLIB](https://lrclib.net/) - 高品質な同期歌詞データベースAPIの提供
*   [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) - YouTube IFrameのシームレスな統合のサポート
*   [Shields.io](https://shields.io/) - 美しいプロジェクトステータスバッジの提供

</details>

<details>
<summary>🇰🇷 한국어 (Korean)</summary>

### 시작 가이드

#### 시스템 요구 사양
*   **운영 체제**: Windows 10 / 11 (64-bit)
*   **음악 플레이어**: Windows Microsoft Store 버전 Apple Music 공식 앱 또는 YouTube Music
*   **필수 런타임**: WebView2 Runtime (Windows 11 기본 탑재)
*   **개발자 도구 (빌드용)**: .NET SDK 10.0 이상

#### 설치 및 실행 방법
##### 방법 A: 직접 다운로드하여 사용하기 (빌드 불필요)
1. 최신 배포 압축 파일인 `LyricsOverlay_Release.zip`을 다운로드합니다.
2. 압축 파일을 원하는 위치에 해제합니다.
3. **`LyricsOverlay.Launcher.exe`**를 더블 클릭하여 실행합니다.
   * 프로그램이 백그라운드에서 실행되며 시스템 트레이에 아이콘이 나타납니다.
   * 음악을 재생하면 가사 위젯 창이 화면 가장 맨 위에 자동으로 나타납니다.
   * 종료하려면 시스템 트레이 아이콘을 우클릭한 후 **Exit Program**을 선택하세요.

##### 방법 B: 소스 코드에서 직접 빌드하기
1. 리포지토리를 클론합니다:
   ```sh
   git clone https://github.com/Halley0311/LyricsOverlay-forza-horizon-6.git
   ```
2. **`build-all.bat`** 파일을 실행하여 컴파일합니다.
3. `publish\output` 폴더에서 **`LyricsOverlay.Launcher.exe`**를 실행합니다.

---

### 디렉토리 구조
```text
.
├── .gitignore
├── app.ico                            # 기본 프로그램 아이콘
├── build-all.bat                      # 원클릭 컴파일 및 빌드 배치 파일
├── create-desktop-lnk.ps1             # 데스크톱 바로가기 생성을 위한 PowerShell 스크립트
├── README.md                          # 프로젝트 문서 설명서
│
├── AppleMusicLyricsOverlay/           # WPF 메인 위젯 프로젝트
│   └── Views/                         # 위젯 UI 화면 및 MV 제어 로직
└── LyricsOverlay.Launcher/            # 런처 프로젝트
```

---

### 주요 기능
*   **좌우 분할 미니멀 레이아웃 (Side-by-Side)**: 왼쪽에는 곡 정보, 오른쪽에는 동기화되어 스크롤되는 두 줄 가사를 표시합니다.
*   **고품질 입체 그림자 폰트 (DropShadow)**: WPF 그림자 효과를 적용하여 밝은 배경화면 위에서도 가독성이 뛰어납니다.
*   **가변형 크기 조절**: 위젯 너비를 `500px`, `560px`, `620px` 중 선택할 수 있습니다.
*   **MV 모드 및 스마트 CC 자막 시스템**: 자막 언어 설정을 자유롭게 순환 전환할 수 있습니다.
    *   ⚠️ **MV 모드 사용 권장 사항**: 동기화를 보장하기 위해 Chrome 브라우저를 열어 YouTube 동영상으로 감상하는 것을 권장합니다. YouTube Music 앱 재생 시 싱크가 일치하지 않을 수 있습니다.
*   **가사 미세 조정 및 클릭 방지 잠금**: 가사 싱크 오프셋을 수동 미세 조정(`-3000ms` ~ `+3000ms`)할 수 있으며 창 잠금을 지원합니다.
*   ⚠️ **컨트롤러 제약 사항**: 현재 버전에서는 게임 패드(컨트롤러)를 이용한 곡 제어 기능은 지원하지 않습니다.

---

### 사용된 기술
*   **WPF** - 핵심 윈도우 렌더링 및 데스크톱 플로팅 위젯 제어.
*   **Microsoft.Web.WebView2** - YouTube IFrame 플레이어 내장.
*   **Windows SMTC** - 재생 정보 모니터링을 위한 시스템 미디어 제어 연동.
*   **LRCLIB API** - 무료 동기화 가사 데이터베이스.

---

### 기여자 및 라이선스
1. 프로젝트를 Fork 합니다.
2. 새로운 기능 브랜치를 만듭니다 (`git checkout -b feature/AmazingFeature`).
3. 수정 사항을 커밋합니다 (`git commit -m 'Add some AmazingFeature'`).
4. 브랜치에 푸시합니다 (`git push origin feature/AmazingFeature`).
5. Pull Request를 신청합니다.

#### 개발자
*   **Halley0311** - *Initial work & Project Lead* - [GitHub Profile](https://github.com/Halley0311)

#### 감사의 글
*   [Best-README-Template](https://github.com/shaojintian/Best_README_template) - 문서 템플릿 레이아웃 제공
*   [LRCLIB](https://lrclib.net/) - 고품질 동기 가사 API 데이터베이스 지원
*   [Microsoft WebView2](https://developer.microsoft.com/microsoft-edge/webview2/) - 원활한 YouTube IFrame 연동 지원
*   [Shields.io](https://shields.io/) - 프로젝트 상태 배지 이미지 제공

</details>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/Halley0311/LyricsOverlay-forza-horizon-6.svg?style=flat-square
[contributors-url]: https://github.com/Halley0311/LyricsOverlay-forza-horizon-6/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/Halley0311/LyricsOverlay-forza-horizon-6.svg?style=flat-square
[forks-url]: https://github.com/Halley0311/LyricsOverlay-forza-horizon-6/network/members
[stars-shield]: https://img.shields.io/github/stars/Halley0311/LyricsOverlay-forza-horizon-6.svg?style=flat-square
[stars-url]: https://github.com/Halley0311/LyricsOverlay-forza-horizon-6/stargazers
[issues-shield]: https://img.shields.io/github/issues/Halley0311/LyricsOverlay-forza-horizon-6.svg?style=flat-square
[issues-url]: https://github.com/Halley0311/LyricsOverlay-forza-horizon-6/issues
[license-shield]: https://img.shields.io/github/license/Halley0311/LyricsOverlay-forza-horizon-6.svg?style=flat-square
[license-url]: https://github.com/Halley0311/LyricsOverlay-forza-horizon-6/blob/master/LICENSE
