# 跨裝置媒體播放 電腦版（Cross-Device Media Desktop）

> 繁體中文 ｜ [English](#english)

本儲存庫為 **跨裝置媒體播放 電腦版（Cross-Device Media Desktop）** 的公開安裝檔下載、更新清單（`latest.json`）與問題回報空間。

---

## 主要功能

- **多電腦跨裝置媒體互控**：透過同區網 Wi-Fi 或 Tailscale，在登入同一個 Google 帳號的多台電腦之間即時檢視播放曲目、封面與進度，並控制播放／暫停、切歌、拖曳進度與系統音量。
  - 手機版（Android 手機、平板與 Wear OS 手錶）已在 Google Play 上架：[跨裝置媒體播放（含WearOS）](https://play.google.com/store/apps/details?id=com.dx.wearmedialike)。登入同一個 Google 帳號即可與電腦互相探索及控制。
- **Windows 原生媒體與音量整合**：支援 Windows SMTC 媒體工作階段、WASAPI 系統總音量控制，以及音樂程式白名單篩選。
- **系統匣常駐與自動啟動**：關閉視窗預設縮至右下角系統匣背景執行（右鍵可快速控制播放或結束），並可選擇是否於登入 Windows 時自動啟動。
- **17 種語言介面與字體縮放**：程式介面與系統顯示名稱依 Windows 顯示語言自動對應（支援繁體中文（台灣／香港）、簡體中文、英文、日文、韓文、西班牙文、葡萄牙文、德文、法文、俄文、印地文、印尼文、越南文、泰文、義大利文、土耳其文、阿拉伯文），內建 4 段字體大小。
- **簽章自動檢查更新**：偵測新版時顯示更新說明，經您同意後驗證簽章再安裝。

## 系統需求

- **Windows 10 / Windows 11（64 位元 x64）**
- 需安裝 Microsoft Edge WebView2 Runtime（Windows 11 內建；未安裝時安裝精靈將自動引導）
- 需登入 **Google 帳號**（用於同帳號裝置探索與試用／授權驗證）
- **macOS 版尚未提供**

## 安裝步驟與 SHA-256 核對

1. 前往本儲存庫右側 **[Releases](https://github.com/dx9901mk5/cross-device-media-desktop-releases/releases/latest)** 下載最新版本的 `Cross-Device-Media-Desktop_<版本>_x64-setup.exe` 與 `SHA256SUMS.txt`。
2. **核對 SHA-256（建議）**：於 PowerShell 執行以下指令，確認輸出雜湊值與 `SHA256SUMS.txt` 完全相符：
   ```powershell
   Get-FileHash .\Cross-Device-Media-Desktop_<版本>_x64-setup.exe -Algorithm SHA256
   ```
3. 執行安裝檔（僅安裝於目前使用者，不需要系統管理員權限）。
4. **關於 Windows SmartScreen 提示**：本安裝檔目前尚未購買商業程式碼簽章憑證，首次執行時 Windows 可能會跳出 **「Windows 已保護您的電腦」** 提示畫面。請先確認檔案來自本官方 Releases 頁面且 SHA-256 相符，再點選 **「其他資訊」→「仍要執行」** 繼續安裝。

## 試用與授權

- 內建 **7 天免費全功能試用**，試用期滿後需購買授權兌換碼方能繼續使用控制功能（每份授權最多可供 3 台電腦使用，購買日起算 1／2／3 年方案）。
- 需登入 Google 帳號以綁定授權、管理裝置席次與同步跨裝置探索資訊。

## 隱私權與問題回報

- 隱私權政策：[https://dx9901mk5.github.io/medialike/privacy.html#desktop-zh-Hant](https://dx9901mk5.github.io/medialike/privacy.html#desktop-zh-Hant)
- 問題回報與意見回饋（亦可用於申請刪除匿名試用紀錄）：[GitHub Issues](https://github.com/dx9901mk5/cross-device-media-desktop-releases/issues)

---

<a id="english"></a>

# Cross-Device Media Desktop

This repository hosts official public installers, signed updater metadata (`latest.json`), checksums (`SHA256SUMS.txt`), and issue tracking for **Cross-Device Media Desktop**.

## Key Features

- **Multi-PC Cross-Device Media Control**: View track metadata, artwork, and timeline progress, and control playback, track switching, seeking, and system master volume across multiple computers signed in to the same Google account over LAN Wi-Fi or Tailscale.
  - The mobile app (Android phones, tablets, and Wear OS watches) is now available on Google Play: [Cross-Device Media (WearOS)](https://play.google.com/store/apps/details?id=com.dx.wearmedialike). Sign in with the same Google account so your devices can find and control each other.
- **Native Windows Integration**: Uses Windows SMTC for media sessions and WASAPI for system master volume, with optional per-app whitelist filtering.
- **System Tray & Optional Autostart**: Closing the window minimizes to the system tray so remote control remains active; right-click the tray icon for quick playback controls or Quit, and optionally enable launch at login (current user only).
- **17 Languages & Adjustable Font Size**: Interface and app display name follow your Windows display language (English, Traditional Chinese for Taiwan and Hong Kong, Simplified Chinese, Japanese, Korean, Spanish, Brazilian Portuguese, German, French, Russian, Hindi, Indonesian, Vietnamese, Thai, Italian, Turkish, Arabic) with 4 font scale levels.
- **Signed Update Checks**: Displays release notes for your approval and verifies the download signature before installing.

## System Requirements

- **Windows 10 / Windows 11 (64-bit x64)**
- Microsoft Edge WebView2 Runtime (built into Windows 11; downloaded by installer if missing)
- **Google account sign-in** required (for same-account device discovery and trial/license verification)
- **macOS build is not yet available**

## Installation & SHA-256 Verification

1. Download `Cross-Device-Media-Desktop_<version>_x64-setup.exe` and `SHA256SUMS.txt` from **[Releases](https://github.com/dx9901mk5/cross-device-media-desktop-releases/releases/latest)**.
2. **Verify SHA-256 (recommended)** in PowerShell and compare with `SHA256SUMS.txt`:
   ```powershell
   Get-FileHash .\Cross-Device-Media-Desktop_<version>_x64-setup.exe -Algorithm SHA256
   ```
3. Run the installer (per-user install; no administrator privileges required).
4. **Windows SmartScreen Notice**: Because this installer is not yet signed with a commercial Authenticode certificate, Windows may show **"Windows protected your PC"**. After verifying that the file came from this official Releases page and its SHA-256 matches `SHA256SUMS.txt`, click **"More info" → "Run anyway"** to proceed.

## Trial & Licensing

- Includes a **7-day full-feature free trial**; after the trial ends, a paid license redemption code is required to continue controlling playback (up to 3 PCs per license; 1-, 2-, or 3-year plans from purchase date).
- Requires Google account sign-in for license binding, device seat management, and same-account device discovery.

## Privacy & Support

- Privacy Policy: [https://dx9901mk5.github.io/medialike/privacy.html#desktop-en](https://dx9901mk5.github.io/medialike/privacy.html#desktop-en)
- Bug Reports & Feedback (including anonymous trial record deletion requests): [GitHub Issues](https://github.com/dx9901mk5/cross-device-media-desktop-releases/issues)
