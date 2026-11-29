# Changelog

woowtech smart desktop releases. The app's What's new sheet reads this file; each release gets a `## <version> - <date>` heading.

## 0.18.1 - 2026-11-29

這一版跟上 Paseo 0.18.1（上一版是 Paseo 0.8 加上部分修正），新增用量與額度、任務看板、在對話和檔案裡搜尋、外掛庫等功能，也第一次提供 Linux 版。升級會保留你的主機、設定和資料。This release moves to Paseo 0.18.1 (the previous release was Paseo 0.8 with selected fixes). It adds usage and quotas, a Tasks board, search in chat and files, a plugin gallery and more, and it is the first release for Linux. Upgrading keeps your hosts, settings and data.

### 新功能 / New

- 用量：側邊欄顯示每個帳號的用量、額度和使用速度預估（Claude、Codex 等），預設開啟，可以在主機設定關閉。它會讀取主機上已登入的帳號，向各家服務查詢額度。
  Usage: the sidebar shows each account's usage, quota and pace forecast (Claude, Codex and others). It is on by default and can be turned off in the host settings. It reads the provider logins stored on the host and asks each provider for its quota.
- 任務看板（Tasks）：所有 agent 集中在同一個看板上，電腦、手機、平板都看得到。由內建的 Better Paseo 外掛（MIT 授權）提供。
  Tasks board: every agent on one board, on your computer, phone and tablet. It comes from the built-in Better Paseo plugin (MIT license).
- 搜尋：在對話、檔案和終端機裡按 Cmd／Ctrl＋F 搜尋。
  Find: press Cmd/Ctrl+F to search in chat, files and terminals.
- 外掛庫：在 App 裡瀏覽和安裝外掛。
  Plugin gallery: browse and install plugins in the app.
- 更多 agent：新增 Antigravity、Muse Code、fx 和 Hoplite，也能在 App 裡更新各家的 CLI。
  More agents: Antigravity, Muse Code, fx and Hoplite, and you can update each provider's CLI from the app.
- 背景工作：看得到 agent 在背景執行的工作和定時喚醒，也能停止它們。
  Background work: you can see an agent's background tasks and heartbeats, and stop them.
- 工作區：可以從現有的 worktree、分支或 PR 開始；封存可以復原，也能一次封存多個。
  Workspaces: start from an existing worktree, branch or PR; undo an archive, or archive several at once.
- 對話：收合已完成的回合；選擇用 Enter 或 Cmd／Ctrl＋Enter 送出；顯示每個回合和整段對話的時間、token 與費用。
  Chat: collapse finished turns; choose Enter or Cmd/Ctrl+Enter to send; see the time, tokens and cost of each turn and of the whole session.
- 終端機：daemon 重新啟動後，終端機會繼續執行並保留捲動紀錄；也可以貼上圖片。
  Terminals keep running, with their scrollback, when the daemon restarts, and you can paste images into them.
- 變更：新增「所有變更」檢視，可以選比較基準，也能把對 diff 的意見直接交給 agent。
  Changes: an All changes view, a choice of base, and feedback on a diff sent straight to the agent.
- 通知：每台裝置可以分別設定每一種事件要不要通知，五種事件預設都開啟。
  Notifications: each device chooses which events notify it; all five events are on by default.
- 遠端：agent 可以在已連線的其他主機上工作，也可以開啟 Tailscale。
  Remote work: agents can work on connected hosts, and Tailscale can be switched on.
- 桌面版的更新方式可以選自動更新、只通知或不更新。
  The desktop app's updates can be automatic, notify only, or off.
- Linux 版：x64 的 deb、rpm、AppImage 和 tar.gz。
  Linux: deb, rpm, AppImage and tar.gz for x64.

### 變更 / Changes

- 設定分成「裝置」和「主機」兩部分；終端機、瀏覽器、編輯器和檔案的設定移到「對話與面板」頁，另外新增「通知」頁。
  Settings are split into Device and Host; Terminal, Browser, Editor and Files moved to the Chat & panes page, and there is a new Notifications page.
- AI 回覆下方的「檢舉」按鈕已經拿掉。
  The Report button under AI replies is gone.
- 指令列：`woowtech-smart plugin add owner/repo` 改成從外掛庫安裝（直接從 GitHub 安裝請用 `github:owner/repo`）；`--background` 改名為 `--no-wait`。
  CLI: `woowtech-smart plugin add owner/repo` now installs from the plugin registry (use `github:owner/repo` to install from GitHub), and `--background` is now `--no-wait`.

### 升級須知 / Upgrading

- 升級會保留主機身分、金鑰、設定和已儲存的主機（已在簽章的 Mac 版和 Windows 版實測）。
  Upgrading keeps the host identity, keys, settings and saved hosts (tested with the signed Mac and Windows apps).
- 升級後第一次打開，可能會先出現設定導覽。
  The setup guide may appear the first time you open the app after upgrading.
- 如果之後可能要退回舊版，升級前先備份 `~/.woowtech-smart/config.json`。
  If you may want to go back to an older version later, back up `~/.woowtech-smart/config.json` before upgrading.

### 系統需求 / Requirements

- macOS 13 以上，Apple 晶片或 Intel。
  macOS 13 or later, Apple silicon or Intel.
- Windows 10 或 11，64 位元（x64）。
  Windows 10 or 11, 64-bit (x64).
- Linux x64：Debian／Ubuntu 用 .deb，Fedora 等使用 rpm 的發行版用 .rpm，也可以用 AppImage 或 tar.gz。Ubuntu 24.04 執行 AppImage 前要先安裝 `libfuse2t64`。
  Linux x64: .deb for Debian and Ubuntu, .rpm for Fedora and other rpm-based distributions, or the AppImage or tar.gz. On Ubuntu 24.04, install `libfuse2t64` before running the AppImage.

## 0.10.2 - 2026-11-25

這一版讓 agent 出錯時一定通知得到你，並把 Windows 和 Mac 的安裝變簡單。This release makes sure you hear about an agent that stops with an error, and makes installing on Windows and Mac simpler.

### 新功能 / New

- agent 出錯停下時會通知你：你在電腦前，電腦跳出「需要你的注意」；不在電腦前、有配對手機，就推播到手機。以前出錯時電腦不會顯示通知，也不會推播。
  You are now told when an agent stops with an error: the computer you are using shows "Needs your attention", and when you are away from the computer, a paired phone gets a push. Before, an error showed no notice on the computer and sent no push.
- Windows 版改成一鍵安裝：只裝給目前登入的使用者，裝完自動打開；重新安裝或解除安裝都會保留你的資料。
  The Windows app now installs with one click for the signed-in user and opens when installation finishes; reinstalling or uninstalling keeps your data.
- Mac 版第一次打開時，如果 App 不在「應用程式」資料夾，會提議幫你搬過去並重新打開；已經裝好的版本不會被蓋掉。
  On first launch, the Mac app offers to move itself into the Applications folder and reopen; it never replaces an app that is already installed there.

### 變更 / Changes

- 補上更多繁體中文：Codex 的功能說明、排程表單的模式、思考過程區塊。
  More of the app is in Traditional Chinese: Codex's feature descriptions, the schedule form's mode, and the thinking block.

### 系統需求 / Requirements

- macOS 13 以上，Apple 晶片或 Intel。
  macOS 13 or later, Apple silicon or Intel.
- Windows 10 或 11，64 位元（x64）。
  Windows 10 or 11, 64-bit (x64).

## 0.10.1 - 2026-11-14

這一版修正沒有配對手機時收不到通知的問題。This release fixes missing notices when no phone is paired.

### 修正 / Fixes

- 沒有配對手機時，如果你超過 3 分鐘沒有操作電腦，agent 做完、出錯或需要你核准，以前不會有任何通知（這時通知只會推播到手機）。現在改由你最後使用的那台電腦（桌面版，或瀏覽器裡的網頁版）跳出通知。有配對手機的話，照舊推播到手機。
  Without a paired phone, if you had not used the computer for more than 3 minutes, an agent that finished, failed or needed your approval notified nobody, because at that point notices only go to a phone as a push. Now the computer you used last (the desktop app, or the web app in a browser) shows the notice. With a paired phone, notices are pushed to it as before.

### 系統需求 / Requirements

- macOS 13 以上，Apple 晶片或 Intel。
  macOS 13 or later, Apple silicon or Intel.
- Windows 10 或 11，64 位元（x64）。
  Windows 10 or 11, 64-bit (x64).

## 0.10.0 - 2026-11-06

這一版是修正和底層更新：網頁版的「連到這台電腦」改成肯多等一會兒，在 App 終端機裡跑的 Claude Code 需要你回應時會通知你，桌面版底層的 Electron 也升級了。This release brings fixes and an update under the hood: the web app's "Connect to this computer" is more patient, Claude Code running in the app's terminal now notifies you when it needs your input, and the desktop app's Electron runtime is updated.

### 變更 / Changes

- 新增 Windows 版（Windows 10、11，64 位元）。安裝檔有程式碼簽章，Windows 顯示的發行者是 WOOW TECH CO., LTD.。
  New: a Windows version (Windows 10 and 11, 64-bit). The installer is code-signed, and Windows shows WOOW TECH CO., LTD. as its publisher.
- 桌面版底層的 Electron 從 44.2.0 升到 44.5.1（含通知相關的修正），安裝檔的打包工具也跟著升級。
  The desktop app's Electron runtime moves from 44.2.0 to 44.5.1 (including a notification fix), and the tool that packs the installers is upgraded as well.

### 修正 / Fixes

- 網頁版：按「連到這台電腦」後，會多等瀏覽器的「允許存取本機」詢問，最長 30 秒（原本 6 秒就顯示找不到 daemon）；3 秒後按鈕會提示「請在瀏覽器的詢問視窗按『允許』」。剛按了「允許」卻還是失敗的話，再按一次按鈕。
  Web app: after you press "Connect to this computer" it now waits up to 30 seconds for the browser's "allow access to your computer" prompt (it used to report "daemon not found" after 6), and after 3 seconds the button tells you to choose Allow in the browser's prompt. If it still fails after you chose Allow, press the button again.
- 桌面版：電腦上沒有在跑 daemon 的時候，App 不再大約每秒啟動一次指令列去檢查狀態。
  Desktop app: while no daemon runs on the computer, the app no longer starts the command line about once a second to check its status.
- 在 App 的終端機裡跑 Claude Code 時，「需要你回應」的通知補上了：Claude Code 把原因放在 `notification_type`，以前這種通知不會觸發；現在 `idle_prompt` 和 `permission_prompt` 都會。
  Claude Code running in the app's terminal: "needs your input" notifications now fire. Claude Code reports the reason in `notification_type`, so they never fired before; `idle_prompt` and `permission_prompt` now do.

### 系統需求 / Requirements

- macOS 13 以上，Apple 晶片或 Intel。
  macOS 13 or later, Apple silicon or Intel.
- Windows 10 或 11，64 位元（x64）。
  Windows 10 or 11, 64-bit (x64).

## 0.9.0 - 2026-11-02

網頁版上線：配對連結和 QR Code 現在打開 smart.woowtech.io，在瀏覽器裡就能連到你的電腦。The web app is live: pairing links and QR codes now open smart.woowtech.io, so you can reach your computer from a browser.

### 新功能 / New

- 配對連結和 QR Code 現在打開網頁版 `https://smart.woowtech.io`，在瀏覽器裡就能連到你的電腦。原本是叫起 App；App 內掃描、貼上，以及舊的 QR Code 照樣能用。
  Pairing links and QR codes now open the web app at `https://smart.woowtech.io`, so you can reach your computer from a browser. They used to launch the app; scanning or pasting in the app, and old QR codes, still work.
- 網頁版只有分頁開著時能用瀏覽器通知；推播通知要用手機 App。
  The web app shows browser notifications only while its tab is open; push notifications need the mobile app.

### 安全 / Security

- 配對連結就是密碼：拿到連結的人就能連上你的 daemon。網頁版在加入主機前會顯示確認畫面，請和桌面版「配對裝置」顯示的指紋比對。
  A pairing link is a password: anyone who has it can connect to your daemon. Before the web app saves a host it shows a confirmation screen; compare the fingerprint with the one under "Pair device" in the desktop app.

### 變更 / Changes

- 新安裝的 daemon 預設放行 `https://smart.woowtech.io` 直連。直連要等你在桌面瀏覽器的歡迎畫面按「連到這台電腦」才會開始，這時 Chrome 和 Firefox 預期會問你要不要允許存取本機；Safari 與 iOS 的瀏覽器預期會擋掉連到本機的 `ws://`（沒有加密的直接連線），那就只能走中繼。（這些瀏覽器的行為是依瀏覽器的原始碼和說明文件整理的，我們只在桌面版 Chrome 實測過。）不想要直連的話：`woowtech-smart daemon config set daemon.cors.allowedOrigins '[]'`，再執行 `woowtech-smart daemon restart`。只改設定只擋新的連線，已經開著的直連要重啟才會斷。這只會關掉直連：已經用連結配對過的瀏覽器，仍然可以經中繼連上；要完全切斷它，要輪替配對金鑰（做法見下面「撤銷所有配對」）。
  A newly created daemon allows `https://smart.woowtech.io` to connect directly. A direct connection only starts after you press "Connect to this computer" on the welcome screen of a desktop browser; Chrome and Firefox are then expected to ask whether to allow access to your computer, while Safari and iOS browsers are expected to block `ws://` (an unencrypted direct connection) to your computer, so they can only use the relay. (This browser behaviour comes from the browsers' source code and documentation; we have only tested desktop Chrome.) To turn direct connections off, run `woowtech-smart daemon config set daemon.cors.allowedOrigins '[]'`, then `woowtech-smart daemon restart`. Changing the setting only blocks new connections; direct connections that are already open end after a restart. This turns off only the direct path: a browser you already paired through a link can still connect through the relay. To cut that off too, rotate the pairing key (see "Revoke every pairing" below).
- Hub（上游 Paseo 專案提供的選用線上服務）連線預設關閉。已經用 `woowtech-smart hub connect`（或 `hub init`）把 daemon 接上 Hub 的人，升級後 daemon 不會自動續連（daemon 的記錄檔 `daemon.log` 會有一行警告）；要繼續用，先執行 `woowtech-smart daemon config set daemon.hub.enabled true`，再執行 `woowtech-smart daemon restart`。
  Hub connections (Hub is an optional online service run by the upstream Paseo project) are now off by default. If you connected this daemon to a Hub with `woowtech-smart hub connect` (or `hub init`), it will not reconnect after the update (`daemon.log` carries one warning). To keep using it, run `woowtech-smart daemon config set daemon.hub.enabled true`, then `woowtech-smart daemon restart`.
- 上面的指令要先安裝才打得出來：在桌面版的「設定 → 整合 → 指令列」按「安裝」，再開一個新的終端機視窗。
  The commands above only work once the command-line tool is installed: in the desktop app open Settings → Integrations → Command line and press Install, then open a new terminal window.

### 修正 / Fixes

- Intel 處理器的 Mac：桌面版現在能編譯本機外掛了。0.8.1 的 Intel 版裝錯了一個元件（給 Apple 晶片用的 esbuild），外掛編譯會失敗。
  Intel Macs: the desktop app can now compile local plugins. 0.8.1's Intel build shipped a component built for Apple silicon (esbuild), so compiling a plugin failed.

### 已經安裝過的 daemon / Daemons you already installed

- 升級前就建立的 daemon，資料夾（`~/.woowtech-smart`）裡的設定不會自動更新，直連名單仍是空的，所以網頁版只能經中繼連上它（中繼要是開著的）；它的配對連結本來就會打開網頁版。要開直連，合併原本的清單，不要整份蓋掉（設定馬上生效，不用重啟）：先用 `woowtech-smart daemon config get daemon.cors.allowedOrigins` 看原本的清單，再執行 `woowtech-smart daemon config set daemon.cors.allowedOrigins '["https://smart.woowtech.io"]'`（原本有其他來源就一起列進去）。
  For a daemon created before this version, the settings in its data folder (`~/.woowtech-smart`) are not updated automatically: its direct-connection list stays empty, so the web app can reach it only through the relay (the relay must be on). Its pairing links already open the web app. To allow direct connections, merge with the current list instead of overwriting it (the change takes effect at once, no restart needed): check the list with `woowtech-smart daemon config get daemon.cors.allowedOrigins`, then run `woowtech-smart daemon config set daemon.cors.allowedOrigins '["https://smart.woowtech.io"]'` (keep any origins already listed).

### 撤銷所有配對 / Revoke every pairing

- 配對連結沒有期限，要讓所有連結和 QR Code 失效，只能輪替配對金鑰。在你的電腦上依序執行：`woowtech-smart daemon stop`（桌面版：結束 App）；`mv ~/.woowtech-smart/daemon-keypair.json ~/.woowtech-smart/daemon-keypair.json.revoked-$(date +%Y%m%d)`（把舊金鑰改名留著，不要刪）；`woowtech-smart daemon start`（桌面版：重新打開 App，會產生新的金鑰）；`woowtech-smart daemon pair`（或在桌面版按「配對裝置」）拿新的連結和 QR Code；有設直連密碼的話，用 `woowtech-smart daemon set-password` 一起換掉。
  Pairing links never expire; rotating the pairing key is the only way to make every link and QR code stop working. On your computer run, in order: `woowtech-smart daemon stop` (desktop app: quit the app); `mv ~/.woowtech-smart/daemon-keypair.json ~/.woowtech-smart/daemon-keypair.json.revoked-$(date +%Y%m%d)` (rename the old key and keep it; do not delete it); `woowtech-smart daemon start` (desktop app: open the app again; it creates a new key); `woowtech-smart daemon pair` (or press Pair device in the desktop app) for a new link and QR code; if you set a direct-connection password, change it too with `woowtech-smart daemon set-password`.
- 之後每支手機、每個瀏覽器都要先在主機設定裡按「移除主機」，再用新的連結或 QR Code 配對；沒有先移除的話，確認畫面會擋下新連結，因為金鑰不一樣。daemon 不在預設資料夾 `~/.woowtech-smart` 的話，每個指令都加 `--home "<資料夾路徑>"`。
  Afterwards, on every phone and browser, first press Remove host in the host's settings, then pair again with the new link or QR code; without removing it first, the confirmation screen blocks the new link because the key is different. If your daemon is not in the default folder `~/.woowtech-smart`, add `--home "<folder>"` to every command.

### 系統需求 / Requirements

- macOS 13 以上，Apple 晶片或 Intel。
  macOS 13 or later, Apple silicon or Intel.

## 0.8.1 - 2026-10-16

woowtech smart（渥屋智能）Mac 桌面版第一個公開版本。The first public release of the woowtech smart desktop app for Mac.

### 新功能 / New

- 在 Mac 上啟動和管理 AI 寫程式 agent：Claude Code、Codex、GitHub Copilot CLI、OpenCode、Pi。agent 要另外安裝，用你自己的帳號登入。
  Run and supervise AI coding agents on your Mac: Claude Code, Codex, GitHub Copilot CLI, OpenCode and Pi. Install the agents separately and sign in with your own accounts.
- 手機配對：用手機 App「渥屋智能」掃 QR code，在外面也能看進度、核准或拒絕修改、回覆 agent。連線端對端加密，程式碼留在你的電腦上。
  Pair your phone: scan the QR code with the 渥屋智能 (woowtech smart) mobile app to follow progress, approve or reject changes and answer your agents from anywhere. End-to-end encrypted; your code stays on your computer.
- 通知：agent 需要你回應或完成時通知你；電腦上的通知 3 分鐘沒處理，會改推到手機。通知不帶你的對話或程式內容。
  Notifications when an agent needs you or finishes; if a notification on the Mac is not handled within 3 minutes it goes to your phone. Notifications never include your conversations or code.
- 每則 AI 回覆都可以「回報」不當內容。
  Report any AI reply that looks wrong or harmful.
- 繁體中文與英文介面。
  Traditional Chinese and English interface.

### 系統需求 / Requirements

- macOS 13 以上，Apple 晶片或 Intel。
  macOS 13 or later, Apple silicon or Intel.
