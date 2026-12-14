# MultiChart-TradingView 🚀
### Professional multi-chart TradingView desktop terminal
### ترمینال پیشرفته دسکتاپ چند چارته تریدینگ‌ویو با چیدمان اسپلیت و همگام‌سازی

[![Version](https://img.shields.io/badge/version-1.5.8-blue.svg)](https://github.com/XUtility/MultiChart-TradingView/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6.svg)](https://github.com/XUtility/MultiChart-TradingView/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary-red.svg)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/XUtility/MultiChart-TradingView/total?color=success)](https://github.com/XUtility/MultiChart-TradingView/releases)
[![Download Portable](https://img.shields.io/badge/Download-Portable%20zip-success?style=for-the-badge&logo=windows)](https://github.com/XUtility/MultiChart-TradingView/releases/latest)
[![Donate](https://img.shields.io/badge/Donate-NOWPayments-ff7da0?style=for-the-badge&logo=bitcoin&logoColor=white)](https://nowpayments.io/donation/XUtility)

![A tour of the terminal: split layouts, the master bar, synchronised crosshairs, the shared drawing toolbar, global look and saved templates, live symbol search, real per-profile sign-in with account names you can hide, the in-app updater, the eight-account grid, the crypto support panel and an app-native backtest replay](assets/multichart-tour.gif)

> **Source repository.** The application source lives here; the public download channel at [XUtility/MultiChart-TradingView](https://github.com/XUtility/MultiChart-TradingView) carries only this documentation, the [LICENSE](LICENSE), the demo GIF, the donation artwork and the release packages.

**Contents:** [English documentation](#-english-documentation) · [راهنمای فارسی](#-راهنمای-فارسی) · [Download](#-download--installation) · [Support](#-support-the-project) · [FAQ](#-frequently-asked-questions) · [License](#-license--copyright)

---

## 🌐 English Documentation

### 📌 Overview

**MultiChart-TradingView** is a standalone Windows desktop terminal for active traders and technical analysts. It puts many TradingView charts on one screen — up to a 16-pane grid in a single window — and keeps symbols, crosshairs and drawings in step, **without paid layout locks and without browser extensions**.

It is one native executable: a Rust/Tauri v2 shell on the outside, one WebView2 chart page per pane on the inside. Sign-in happens in a real TradingView page inside an isolated profile, so passkeys, OAuth and two-factor authentication work exactly as they do in a browser.

### 🆕 What's new in 1.5.8

* 📏 **Draggable Oscillator Sub-Pane Heights & Per-Symbol Indicator Presets** — drag the top divider of any oscillator sub-pane (`MACD`, `RSI`, `Stochastic`, custom Pine sub-panes) to resize its height smoothly (double-click to reset) with persisted per-indicator heights, and save/restore per-symbol indicator presets cleanly.
* 📜 **Pine Script™ v4–v6 Engine Upgrades & Live Preview Diagnostics** — added Pine v4 bare `security()` and helper-mediated `request.security` HTF evaluation, tuple indexing, `math.log10`, `ta.adosc` / `ta.anchored_vwap`, `var bgcolor` & Boitoki-style library helpers, plus `previewPineIndicator` drawable diagnostics, empty-gate warnings, and unsupported-function reporting.

### 🆕 What's new in 1.5.7

* ↔️ **Every chart divider is now draggable** — rows, columns, nested splits and every grid layout (up to 16 panes) get the same grab-and-resize divider as TradingView. The seam stays a slim 1px line with a forgiving 6px hit area, charts resize live while you drag, double-click restores an even split, and each workspace remembers its own pane sizes.
* 🏷️ **PDL/PWL labels no longer float without their line** — previous-day and previous-week levels only render their tag when the horizontal line is actually inside the visible time and price range, so panning or zooming can no longer leave a stray `PDL`/`PWL` label pinned to the chart edge.

### 🆕 What's new in 1.5.6

* 🏷️ **Candle prices are back — in the place you choose** — the `O · H · L · C` row returns as a live readout that follows the crosshair and snaps back to the newest bar when the pointer leaves. Pick the placement once in **Settings → Toolbar**: **next to the symbol** (TradingView's own legend row, exactly like the web chart) or **inside the Chart Info strip** we added ourselves. Precision comes from the symbol itself (five digits for EURUSD, two for XAUUSD), the close and the change are coloured by candle direction, and one click turns it off.

### 🆕 What's new in 1.5.5

* 📈 **Unlimited Built-In Indicators & Local Rendering Engine** — add **40+ technical indicators** (EMA, SMA, Ichimoku Cloud, Bollinger Bands, Supertrend, RSI, MACD, VWAP, ATR, ADX, and more) directly onto every chart or sub-pane with zero TradingView free-plan indicator limits.
* 📜 **Pine Script™ v4 / v5 / v6 Compiler & Custom Importer (`+ کد Pine`)** — paste any TradingView indicator script (including TradingFinder / SMC library imports like `OBRefiner`, `OBDrawing`, `FVGDetector`, `LiquidityFinder`, plus `type`, `method`, `enum`, `matrix`, `polyline`, `map`, `table`, `box`, `line`, `label`, `linefill`, `request.security`, `time_close()`, `input.enum`, and `input.timeframe`) and run it natively on-chart with full `chart.bg_color` / theme awareness.
* 🎛️ **TradingView-Exact 3-Tab Indicator Settings (`Inputs` · `Style` · `Visibility`)** — every built-in and Pine indicator features three dedicated tabs:
  * **Inputs**: grouped collapsible parameters (`group`), tooltips, inline controls, and custom scrollable dropdown menus that flip upward cleanly when near the viewport edge.
  * **Style**: per-plot visibility toggles, color/opacity swatches, 1–4px stroke width & solid/dashed/dotted line pickers, Kumo/fill/background styling, plus `OUTPUT VALUES` (`Precision`, `Labels on price scale`, `Values in status line`) and `INPUT VALUES` (`Inputs in status line`).
  * **Visibility**: per-timeframe range filters (`Ticks`, `Seconds 1–59`, `Minutes 1–59`, `Hours 1–24`, `Days 1–366`, `Weeks 1–52`, `Months 1–12`, `Ranges`) enforced dynamically per pane, plus `Defaults` and `Ok`.
* 🪟 **Tray Toggle, Overlay Scroll & Live Typing UX** — single-click the system tray icon to show or hide all terminal windows cleanly, enjoy full `Quit` process cleanup across WebView2 panes, and get synchronized two-way wheel/scrollbar scrolling plus live text carets/selections inside transparent popup menus.

#### 📸 New Feature Screenshots

![Unlimited Built-In Indicators Catalog & Pine Script v4/v5/v6 Overlay](assets/feature-indicators-pine.png)

![TradingView-Exact 3-Tab Indicator Settings: Inputs, Style & Visibility](assets/feature-3tab-settings.png)

![MetaTrader-Style Active Position Lines & Expert Pro Corner HUD](assets/feature-expert-mt5-hud.png)

### 🆕 What's new in 1.5.1

* 📈 **MetaTrader-Style Active Position & Pending Lines** — opened trades and active pending orders now switch from heavy pre-trade pill boxes into clean 1px dash-dot MetaTrader lines (`#<ticket> buy/sell <lot>`, `sl`, `tp`, `be`, `pc`) with automatic light/dark chart text contrast and hover-only close buttons.
* 🖱️ **One-Click `Open` Directly on Chart & Zero Sticky Preview Lines** — clicking **`Open`** directly on the on-chart preview line now executes the trade immediately, and stale mid-drag overlay states or focused inputs no longer leave preview/setup lines behind when `Keep Lines` is off.

### 🆕 What's new in 1.5.0

* 🤖 **Expert Pro Standalone Corner HUD & Demo Trading Engine** — separated Risk & Demo Trading into an independent always-on-top corner HUD window (`Plan A/B/C`, `Risk % / Money $ / Lot`, `NB` multi-trade split, `Buy / Sell / Buy.P / Sell.P` preview lines, Auto-TP `1:3`, accurate Lot sizing across Forex & USD-base pairs like `USDJPY`, live chart price fetch, automatic `Keep Lines` cleanup, and responsive `Partial %` & `Break Even` on live ticks and open-trade lines).
* 🛡️ **Black Screen & Ad-Overlay Stability Fixes** — reuses a single top-right non-activating alert toast window, strips TradingView toast ads cleanly without leaving stray `✕` close buttons, hardens WebView2 against Windows occlusion/EcoQoS/MPO dropouts, purges stale GPU shader caches across upgrades, and adds zero-reload DirectComposition recovery.
* 📊 **Reliable Single-Chart & MTF Presets** — fixed Single (`[data-layout="1"]`) layout switching and enforced MTF timeframes across panes without stale timeframe snapbacks.

### 🆕 What's new in 1.4.8

* 🚫 **No more frozen charts from empty/image promo backdrops** — TradingView's image-only and hidden-card promo overlays in `#overlap-manager-root` are now detected and removed along with their full-screen gray backdrop, without touching real dialogs (search, indicators, settings).
* 🎮 **Clocks stay out of games and fullscreen apps** — the floating clock only displays while MultiChart-TradingView is active in the foreground, and the taskbar clock hides automatically whenever a fullscreen game or video is active.

### 🆕 What's new in 1.4.7

* 🛠️ **Risk-to-Journal & Alert Center fixes** — logging a trade directly from the Risk Calculator now formats large position sizes without grouping commas so journal validation always succeeds, deleting alerts one-by-one no longer closes the quick-tools popover, and enabling the floating clock syncs the active symbol/price right away.

### 🆕 What's new in 1.4.6

* 🕒 **Draggable floating clock with radial arc menu** — a standalone always-on-top monitor clock that remembers its dragged position (`Pin` to lock), and expands into a semi-circle menu showing Persian/Gregorian dates, active chart symbol/price, a `5m / 15m / 1H` candle countdown, quick timezone switching (`Sys / IR / NY / LON`), and optional ICT/candle chime alerts.
* 🌍 **On-chart ICT Killzones** — tracks `Asia`, `London`, `NY AM`, and `London Close` (`America/New_York`), shown in the top-right corner of the chart with next-session countdowns and a quick on/off toggle.
* 📊 **Multi-Timeframe (MTF) presets** — five one-click MTF layouts (`4H/15m/5m`, `1D/4H/1H`, `1H/15m/1m`, `15m/5m/1m`, and `1D/4H/15m/5m`) with symbol sync.
* 🧰 **Quick trading tools popover on the chart** — access the Risk Calculator (auto-fetches live chart price, draws Entry/SL/TP lines, and logs directly to the Trading Desk Journal with a chart screenshot), Alert Center (recurring alerts, sound toggle, and on-chart alert lines), and Per-Symbol Sticky Notes without leaving the chart.
* 📅 **Journal PnL Calendar & Best ICT Session** — monthly R-multiple calendar heatmap and session performance insights inside the Trading Desk journal.
* 🔒 **Layout Lock, Auto-Sleep Tabs & New App Icon** — lock splitters and tabs against accidental changes, auto-hibernate idle background tabs after 15 minutes, and customize header tool visibility.

### 🆕 What's new in 1.4.0

* 🖥️ **The trading desk became a command center** — **میز کار** now has five sections. The dashboard shows journal statistics, open risk, the market-session clock and one-click shortcuts; the journal carries entry/exit, size, fees and tags with win rate, expectancy in R and a drawn equity curve; a risk calculator turns balance, risk percent and stop distance into position size; workspaces can be duplicated; and the settings backup shows exactly what a file contains before anything is restored.
* 🧾 **Journal entries that hold real numbers** — each trade stores entry and exit price, position size, fees and free-form tags; lists can be searched and filtered by outcome, and the insights strip totals R, profit factor and open exposure without leaving the desk.
* 🧮 **Risk before every order** — choose the direction, type balance, risk percent, entry and stop, and the calculator returns the risk amount and position size for forex, crypto or indices; the last values are kept for the next session.

### 🆕 What's new in 1.3.25

* 📦 **Updates try both routes and only give up when both fail** — the update check retries the checksum download before reporting a missing checksum, and the installer is fetched from the GitHub API first and from the ordinary release link second. Whichever route answers wins, so an intermittent block of one host no longer stops an in-app update.

### 🆕 What's new in 1.3.24

* 📦 **Updates run entirely over the GitHub API** — on networks where github.com and its release-download redirect are unreachable, the API host still answers. The update check reads the SHA-256 checksums from the release description and the API's own asset endpoint, and the installer is downloaded and verified through that same endpoint; the public download link is kept only as a fallback. Updating from the app now works without any manual download.

### 🆕 What's new in 1.3.23

* 🎯 **The synced horizontal line sits on the right price** — TradingView's price and time scales work in the chart canvas' own coordinates, and the canvas starts a toolbar height below the window. The relay treated window pixels as chart pixels, so the price line in the other pane was shifted by that offset. Both directions now convert through the canvas origin.
* ⌨️ **Typing in dialogs always reaches the field** — WebView2 parked keyboard focus inside the mirrored popup on some machines, so text appeared in the copy of the dialog while the real field stayed empty and "Create" was refused. Clicks now hand focus back to the app before they are replayed, mirror fields can no longer take focus, and typed characters echo to the mirror within 60 ms.
* 📦 **Update checks no longer stop on a blocked download host** — the updater also reads SHA-256 checksums from the release description, which is delivered over the GitHub API, so verification works even when the package host is unreachable.

### 🆕 What's new in 1.3.22

* 🖱️ **Buttons inside dialogs register again on scaled screens** — in-app dialogs ride a transparent mirror window so they can sit above the native charts. On a 13-inch laptop at 150% scaling that mirror rendered at a different scale, so a click on "Create watchlist" landed beside the real button and the dialog never confirmed. The mirror now scales itself to its window and maps every click and wheel back into the app's own coordinates.

### 🆕 What's new in 1.3.21

* 💻 **Built for a 13-inch screen** — under 1400 px the master bar stays on one 44 px row instead of wrapping into two, returning about 26 px of chart height at 1280×720. Panels and dialogs are capped to the window and scroll inside; the accounts grid drops to two columns; a window saved larger than its monitor (common on a 13-inch at 150% scaling) is shrunk to 96% × 90% and centred instead of opening partly off screen.
* 🪶 **Lighter on weak machines** — hidden panes no longer scan their drawings, looks and chart state every tick, and the menu mirror publishes on change instead of cloning the page eight times a second.

### 🆕 What's new in 1.3.20

* 🛑 **Charts no longer reload themselves** — two automatic paths could recycle healthy panes: the black-pane watchdog read a failed screen capture as a blank chart on some GPU/driver setups, and the account probe could read a blocked session check as a sign-out and reload that account's charts. Both are gone. A pane whose renderer really stops is still rebuilt from the heartbeat watchdog, and **Reload charts** in the Accounts panel reloads on demand.
* 👤 **Account names no longer flip on a bad answer** — a session check that fails or is blocked can no longer clear a name by itself; the page has to agree that the profile is signed out.

### 🆕 What's new in 1.3.19

* 👤 **Account names follow the real session** — a profile's user was read from a value the page snapshots at load, so a chart opened before sign-in stayed "Guest" forever and a sign-out in another pane kept the old green name. The app now asks TradingView's own session endpoint from inside the profile, and it takes two signed-out answers in a row before clearing a name, so a network hiccup cannot erase one.
* 🎯 **Crosshair sync is exact on every timeframe** — the relay used to send the snapped bar time and whole-pixel coordinates, so the other pane sat up to half a bar plus a pixel away, most visible where bars are wide. The pointer's fractional position is now relayed and the second pane places the line proportionally inside its own bar slot.

### 🆕 What's new in 1.3.18

* 🖤 **Charts stop staying black after a new tab or a tab switch** — WebView2 tears a pane's presented surface down while the pane is parked hidden and does not always paint a fresh frame when it comes back, which is why a reload was the only cure. A returning pane now gets its geometry applied and is woken, and the watchdog heals a stuck pane the same way you did by hand — it reloads the page in place first and only rebuilds the webview if that fails, with a much shorter wait.
* 📋 **Creating a watchlist always sticks** — an empty name used to close the dialog and create nothing, a click a few pixels off the card could cancel it, and a failed write was silent. The dialog now stays open on an empty field, ignores backdrop clicks, verifies the new list was saved, and leaves the panel open on the new chip.
* 👤 **Account names follow sign-in and sign-out** — a chart signed in from its own page now reports its TradingView user, and signing out clears the green name instead of leaving the old one behind.
* 🧹 **Updates clean up after themselves** — once per version, the WebView2 GPU and compositor caches of the shell and every account profile, plus downloaded installers, are removed. Cookies, local storage (layouts, watchlists, templates) and IndexedDB are untouched, so no new sign-in or setup is needed.

### 🆕 What's new in 1.3.17

* 📋 **Every watchlist you create is reachable** — the list chips used to sit on one hidden scroll rail, so a new watchlist landed out of sight and could not be picked. The chips now wrap onto extra rows with a thin scrollbar, and the active list is scrolled into view whenever the panel opens.
* 🖤 **Black chart panes heal themselves again** — the watchdog sampled the page's offscreen render, and a pane whose *presented* surface had died (a GPU reset, a monitor switch, Windows parking the window) still rendered perfectly offscreen, so the watchdog saw a healthy chart while the screen showed black. It now reads the pixels actually on screen, and a pane that shows one flat colour for two probes in a row is rebuilt. A pane that paints again gets its rebuild budget back.
* 🔐 **Google sign-in opens its own popup** — the previous build replayed Google's popup URL inside the sign-in window; after choosing an account Google returned to a page with no opener and the consent flow ended on white. WebView2 now opens the popup itself, in the same profile and with the opener intact, exactly like a normal browser.

### 🆕 What's new in 1.3.16

* 🧷 **The watchlist "+" no longer freezes the terminal** — it opened the browser's native name prompt, which sits underneath the transparent mirror window that carries every menu, so the prompt could not be clicked or dismissed and the whole window went dead until a restart. It is now an in-app dialog: type a name, **Enter** creates it, **Esc** cancels, and the rest of the terminal keeps working.
* 🔐 **Google sign-in finishes inside the account profile** — a Google consent window opened from a chart was handed to the system browser, which has none of that profile's cookies, so after choosing the Google account the consent page stayed blank. Google and TradingView auth windows now open inside the account's own sign-in window and use the same WebView2 profile as its charts, and the panes on that account reload themselves once the sign-in completes. Ordinary links still open in your browser.
* 🖤 **Charts no longer go black after a few minutes** — two copies of the terminal running at once share one WebView2 profile, which WebView2 cannot host; the second runtime blanks chart surfaces and corrupts the sign-in. Starting the terminal a second time now brings the existing window forward instead of opening a competing copy.
* ✍️ Watchlist names typed in Persian are shown whole in the toolbar title instead of being cut at the first word.

### 🆕 What's new in 1.3.15

* 🎯 **The synchronized crosshair holds still** — with Sync on, a pane that received a relayed point answered with that same point, that answer was relayed back, and every round trip landed on a truncated pixel, so the horizontal line climbed about 18 pixels a second while the pointer stayed put. Applied points are now rounded onto the pane's real pixel grid and a pane stays quiet for a moment after it receives one, so the crosshair sits exactly where the pointer is.
* 🗂️ **A trading desk: named workspaces, a settings backup and a visual journal** — the new **میز کار** button opens a Persian panel beside the charts. Save the current tab's layout and symbols under a name ("فارکس · سشن لندن") and bring it back later, export every layout, watchlist, workspace and look into one backup file and restore it only after seeing what the file contains, or keep a journal where each entry carries a PNG captured from a chart you pick, the entry price and stop, the outcome and your notes.
* 🧰 **The whole drawing catalogue in the rail** — the Persian tool palette now lists the pattern and Elliott tools (ABCD, Cypher, head-and-shoulders, three-drivers, impulse/correction/triangle/combo waves), Gann, pitchfork, Fibonacci time-zone, circles, spiral, wedge and the remaining Gann and projection tools beside the existing shapes.

*From 1.3.13:* the setup installs itself with one click.

### 🆕 What's new in 1.3.13

* ⏱️ **One-click setup — no wizard, no repeated Next** — the installer used to walk through welcome, license, install-location, "already installed" and finish pages, each waiting for a click. It now opens straight onto its progress window, installs for the current user where the previous copy lives, shows every step as it happens, creates the desktop and Start-menu shortcuts, launches the terminal and closes on its own. Only **Cancel** is left on the window.
* 🖤 **A progress window that belongs to the app** — the setup is painted in the terminal's dark palette: a blue accent progress bar on a dark track and a step log in the terminal's own colours, instead of the stock white dialog.

*From 1.3.12:* a chart pane that stops painting now heals itself within about half a minute.

### 🆕 What's new in 1.3.12

* 🩹 **A chart that went blank now heals itself** — Windows can stop a chart surface from painting after it is covered (another app, the terminal minimised, the monitor waking up) while the page keeps running, so the pane sat on a flat background and nothing brought it back. The terminal now reads the real pixels of every pane, and a pane that stays blank is rebuilt automatically within half a minute. Chromium's occlusion tracker is also switched off so the blanks happen far less often.

### 🆕 What's new in 1.3.11

* 🧲 **The magnet-mode and global-look buttons respond again** — both menus used to open *inside* the horizontally scrolling drawings bar, where the bar's overflow clipped them away, so clicking either icon looked like nothing happened. They now open as floating panels anchored under their button, above the toolbar and the chart, and stay fully clickable.
* 🚫 **Bottom-left promo cards close themselves** — TradingView's referral/ad card (a Google ad slot whose × lives in a cross-origin frame) is hidden automatically as soon as it appears, so it no longer covers the corner of the chart.
* 🪟 *From 1.3.10:* **A drawing settings panel that stays out of your way** — it opens beside the selected shape and its floating toolbar instead of covering them, can be dragged by its header, remembers that position for next time, and folds down to its title bar with one click. Double-click the header to snap it back to the automatic spot, `Ctrl+Enter` applies the changes and `Esc` closes only the panel.
* ↩️ **Undo and redo for every drawing action** — add, move, reshape, restyle, duplicate, lock, delete or clear; two new arrows in the drawing rail do it, or `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`). Each symbol keeps the last 60 steps.
* ⧉ **Duplicate a drawing** from the floating toolbar or with `Ctrl+D` — the copy is offset two bars to the right and selected straight away.
* 🖥️ *From 1.3.9:* **Charts fill their pane on every monitor and scaling** — the native chart surface is now sized in real device pixels and re-measured after every layout, DPI or monitor change. On 19" screens, high-DPI displays and Windows "override high DPI scaling" setups the chart used to shrink into the top-left corner with dark space around it; it now always fills its pane exactly.
* 📐 **A master bar that fits narrow windows** — under 1990 px the right-hand actions collapse to icons, under 1400 px the bar takes a second row, and under 1000 px the extra labels disappear. No button is clipped or unreachable at 1280×720, 1366×768 or 1024×600.
* 🎨 *From 1.3.8:* **TradingView-style drawing tools in the replay studio** — select any drawing and a floating white toolbar appears above it, with the object's style, text, line width, dash, lock, delete and a full settings dialog. The settings dialog carries the four TradingView tabs — **Style**, **Text**, **Coordinates** and **Visibility** — so a line can be recoloured, given a price tag, extended, bent at its midpoint, labelled with a stats chip or hidden on chosen timeframes without ever leaving the chart.
* 🔵 **Real selection and resize handles** — TradingView blue rings on line and shape points, and eight handles on a rectangle (four corners plus four edge midpoints), each of which drags only the edge it belongs to.
* ✏️ **Per-drawing text and labels** — choose size, bold, italic, colour and alignment; price labels ride the right scale of every point; the stats chip shows price and percent move, green or red.
* 🔒 **Lock and per-timeframe visibility** — a locked drawing refuses to move, reshape or delete until you unlock it, and the Visibility tab decides which timeframes each drawing is shown on.
* ⏮️ *From 1.3.7:* **Backtest / bar replay** — pick a date and every later candle is covered with a veil the colour of your chart; step the frontier with `←` / `→`, one candle or 5 / 10 at a time. Single-chart only, and the price scale, legend and last-price tag are fitted to the revealed bars so the hidden future never leaks.

### ✨ Key features

#### 🖥️ One window, many charts
* Build the grid you need and keep your tabs, layout and charts exactly where you left them.
* Window size, position and maximised state are remembered; a monitor that is no longer attached falls back to the default placement.
* A tray icon keeps the terminal one click away, even when the window is minimised.

#### 🔀 48 split layouts, from one chart to a 16-pane grid
* 1, 2 (vertical / horizontal), 3 (rows, columns, dominant side, dominant top or bottom), 4 (grid, rows, columns, mixed), 5, 6, 7, 8, 9, 10, 12 and 16 panes.
* The layout picker lives in the master bar and shows a thumbnail of every arrangement; the button itself previews the active layout.
* Smooth draggable splitters; double-click a splitter to snap back to an even ratio.

#### 👤 Up to 8 isolated TradingView accounts
* Every tab runs in one of eight separate browser profiles (`acc_1`…`acc_8`), each with its own WebView2 data folder — sessions, layouts and drawings never leak between accounts.
* Tabs that share a profile may stay open together: only the visible tab keeps its chart connections alive, and background tabs of that profile are reopened when you switch back. This keeps one account under TradingView's concurrent-tab limit.
* If TradingView still shows its multi-tab / plan-limit dialog, the terminal dismisses it automatically and releases the profile's background tabs instead of clicking **Restore connection**, which would steal the session from the visible chart.
* The **Accounts** button opens the profile grid; each profile has its own sign-in window and shows the TradingView account it is signed in as (or **Open sign-in** if not yet).
* **Hide names** in the Accounts header replaces every username with dots and drops its tooltip — useful when sharing your screen; the setting is remembered.
* Click a tab's `[A#]` badge to move it to another profile, then **Reload charts** to pick up that profile's session.
* Switch tabs with `Ctrl+Tab` or `Ctrl+1`…`Ctrl+9`, open a new one with `Ctrl+T`, close with `Ctrl+W`.

#### 🛠️ Floating, customisable drawing master bar
* One shared toolbar for your favourite drawing tools — trend line, horizontal line, arrow marks, fib retracement, brush, text, gann box, long/short position and more.
* Choose exactly which tools the bar shows so it stays short, and set the magnet mode from the same bar.
* A tool armed from the master bar belongs to the tab you clicked it on and to the one drawing you are making — it does not follow you across every chart.

#### 🎨 Global look & shared templates
* Open the palette button in the master bar to choose the **source account** (`All` or `A1`…`A8`).
* **Sync chart appearance** copies the source chart's background, grid, scales and candle colours to every linked chart; the source account keeps its own look and keeps reporting changes.
* Apply a template from TradingView's **Templates** menu on the source account and it appears in the global-look menu, grouped by tool. One click makes it the style for new drawings in the active tab.
* Captured templates are stored locally and can be applied across accounts, so a style you built on one profile is available on all of them.

#### 🔍 Live symbol search and watchlist
* Type a ticker and get results from every connected broker and exchange, each badged with its venue (Binance, OANDA, FXCM, CME, Bitstamp, Vantage…).
* Apply a symbol to all linked charts in one click, with a persistent watchlist for fast switching.

#### 📊 Chart clarity controls
* **Symbol** sync and **Crosshair** sync toggles, **Chart Info**, **Sync** (`Ctrl+S`, save and sync drawings to the TradingView cloud), **Drawings** (show or hide the left drawing toolbar), **Max Space** (strips TradingView chrome so the candles own the screen), **Legend** (show or hide indicator values on every chart).
* Crosshair sync mirrors the pointer across every chart in the active tab by **bar time and price**, not by screen pixels, so panes with different timeframes, sizes or zoom levels stay aligned. Same-symbol panes share the price line; a different symbol gets the time line only. It pauses while a drawing tool is armed, stays off for maximized panes, and the **Crosshair** button turns it off for everyone.
* **Per-pane maximize** — `Alt+Enter`, `Alt+click` on a chart, or TradingView's own fullscreen button grows that pane over its siblings and restores it again.

#### ⏮️ Backtest / bar replay
* Pick a date in the **Backtest** panel; every later candle is covered by a veil painted in the chart's own background colour.
* `←` / `→` step the frontier back or forward — one candle at a time, or switch the step to 5 or 10.
* The compact readout tracks the frontier bar's local time and OHLC, plus how many candles are revealed and hidden; `Esc` ends the run and restores the chart exactly as it was.
* The run is single-chart only, so a veil is never broadcast to sibling panes. The price scale, legend, price line, countdown and last-price tag are hidden and fitted to the revealed bars, so the veiled future never leaks through the axis.

**How far back can I go?** The replay covers the candles the chart already holds, and TradingView decides how much history a chart may load — that limit comes from your plan, not from the terminal. Measured on a free (non-Pro) account on `OANDA:GBPUSD` in November 2026:

| Timeframe | Oldest candle | Bars available |
| :--- | :--- | ---: |
| `1m` | 2026-10-25 (~10 days) | 11,017 |
| `5m` | 2026-10-11 (~24 days) | 5,094 |
| `15m` | 2026-08-02 (~3 months) | 6,498 |
| `1h` | 2026-01-01 (~10 months) | 5,249 |
| `4h` | 2023-01-01 (~2.8 years) | 5,981 |
| `1D` | 2002-05-05 (start of the symbol) | 6,365 |
| `1W` | 2002-05-05 (start of the symbol) | 1,279 |

In short: a free plan gives a couple of weeks of 1-minute data and about ten months of hourly data, while daily and weekly candles reach the symbol's full history. Scroll the chart back towards older candles before opening the Backtest panel so it can offer those dates, or switch to a higher timeframe for older ranges. A paid TradingView plan or another venue can expose more; the terminal never works around TradingView's limits.

#### 🔄 In-app updates
* The **Update** button checks the newest GitHub release against the version you are running and flags itself when something newer exists.
* It lists the packages for this platform — installer, MSI or portable zip — with their size and whether a checksum was published, and downloads with a live progress bar.
* **Nothing is downloaded without a published SHA-256, and nothing is executed until the hash of the file on disk matches it**; a mismatch deletes the file and says so. When you are already on the newest release the panel simply says so.

#### 🔐 Accounts and persistence
* Sign-in happens in a real TradingView page inside a dedicated profile, so passkeys, OAuth and two-factor all work the way TradingView expects. The profile's account name is reported back to the Accounts grid and can be masked with **Hide names**.
* Drawings, indicators, templates and chart settings persist per account, because they belong to the profile's own session.
* Window placement, tabs, layouts and the global-look source are remembered by the terminal itself.

#### 🛡️ Locked-down surface
* Chart pages can only talk to the terminal through a one-way `document.title` channel; they hold no IPC permission, so a page cannot call into the shell.
* Pop-ups and `window.open` calls never open inside the terminal — they go to your default browser.
* Symbol and timeframe input is validated before it reaches a chart, and the tab/layout identifiers sent to the native chart layer come from a fixed, checked set.

#### ⚡ Clean by default
* No sidebars, no promotional banners, no bottom clutter — the screen belongs to the charts.

#### 🧩 Pine Script support matrix (custom indicators)

The in-app Pine engine (`src/pine-engine.js`) covers the price/volume surface used by the
vast majority of published indicators:

| Area | Supported |
| :--- | :--- |
| `ta.*` | 70+ functions: sma/ema/rma/wma/hma/vwma/swma/alma/dema/tema, rsi, atr, macd, bb/bbw, kc/kcw, stoch, cci, supertrend, dmi, vwap/anchored_vwap, obv/mfi/accdist/adosc, pivots, highest/lowest(+bars), crossover/crossunder/cross, change, barssince, valuewhen, linreg, sar, tsi, cmo, rci, kvo, percentrank/percentiles, correlation/covariance, cum, stdev/dev/variance/median/mode, iii/nvi/pvi/pvt/wad, roc/mom/wpr, cog, range |
| `math.*` / `str.*` | Full common sets (abs/max/min/sqrt/pow/log/log10/exp/round*/trig/hyperbolic/sign/avg/sum/median/random; tostring/tonumber/format/split/trim/pos/substring/replace*/repeat/match/length/case/starts·ends·contains) |
| `array.*` / `matrix.*` / `map.*` | Broad standard sets incl. method syntax (`a.push(x)`) |
| Drawings | plot/plotshape/plotchar/plotarrow/hline/fill/bgcolor + line/box/label/table/polyline objects with getters/setters |
| Data | `request.security` incl. the Pine v4 bare `security()` spelling, helper-function mediated calls, lookahead on/off; `request.security_lower_tf` (approximate: chart-resolution values) |
| Language | v1–v6 surface used in practice: var/varip, ternary, if/for/while/switch, tuples + destructuring, UDTs + methods, history `x[n]`, inputs of every type, `import` of TradingView/ta & ZigZag, common community libraries (TradingFinder SMC family) |
| Not supported | Fundamental/market-data requests (`request.financial/dividends/earnings/splits/quandl/economic/footprint`) — no data feed; full `strategy.*` backtest execution in indicator mode |

Anything unsupported is reported on the chart as **“Unsupported Pine function(s): …”**
instead of silently drawing nothing, and the importer dry-runs your script on sample bars
before saving so you see the failure (or the “all master inputs are off” warning) up front.

### 🏗️ How it works

| Layer | What it does |
| :--- | :--- |
| **Shell** | Rust + Tauri v2 window, layout engine, master bar, tabs, updater, tray |
| **Chart pane** | One native WebView2 child per pane, loading TradingView with its own profile |
| **Profiles** | Eight isolated WebView2 data folders (`acc_1`…`acc_8`) |
| **Bridge** | Charts report to the shell through `document.title`; the shell drives charts through a validated eval channel |
| **Storage** | TradingView session data inside each profile; terminal settings and captured templates under your Windows user profile |

The terminal collects no telemetry of its own. The charts inside it are TradingView pages and behave like TradingView in a browser.

### ⌨️ Keyboard shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + T` / `Ctrl + W` | New account tab / close the current tab |
| `Ctrl + Tab` | Cycle between account tabs |
| `Ctrl + 1` … `Ctrl + 9` | Jump straight to a tab |
| `Ctrl + S` | Save drawings to the TradingView cloud account |
| `←` / `→` | Backtest: hide or reveal the next candle (or 5 / 10 steps) |
| `F11` | Toggle fullscreen |
| `Alt + Enter` / `Alt + click pane` | Maximize or restore that chart pane |
| `Enter` (in search) | Apply the symbol to all linked charts |
| `Esc` | Close the open menu, panel or backtest |
| `Double-click splitter` | Reset that divider to an even ratio |

### ⚡ Performance & specifications

| | |
| :--- | :--- |
| **Distribution** | One portable ZIP or installer — no admin rights needed for the portable build |
| **Terminal process** | A few tens of MB of its own memory, independent of chart count |
| **Per chart** | ~250 MB — that is TradingView's own web runtime, not the terminal |
| **Startup** | Under half a second to the first chart |
| **Architecture** | Rust + Tauri v2, one WebView2 page per chart pane |
| **Requires** | Windows 10 or 11, x64, with the WebView2 runtime (shipped with Windows 11 and current Windows 10) |

### 📥 Download & installation

1. Open the [Releases](https://github.com/XUtility/MultiChart-TradingView/releases/latest) page and download from the newest release.
2. Pick one of:
   * `MultiChart-TradingView-<version>-Portable.zip` — unzip anywhere and run `MultiChart-TradingView.exe`.
   * `MultiChart-TradingView_<version>_x64-setup.exe` — NSIS installer (per-user, no elevation prompt).
   * `MultiChart-TradingView_<version>_x64_en-US.msi` — MSI for managed machines.
3. Verify the download if you wish:

```powershell
Get-FileHash .\MultiChart-TradingView-1.5.8-Portable.zip -Algorithm SHA256
# compare with the matching line in SHA256SUMS.txt
```

4. From then on, keep the terminal current with the **Update** button inside the app.

Every release publishes `SHA256SUMS.txt` next to the packages; the updater refuses to download a package that has no checksum and re-verifies the file on disk before launching it.

*Sign-in, layouts and drawings are stored under your Windows user profile, so the same account state is reused by the portable and the installed build.*

### ❓ Frequently asked questions

**Where is the source code?**
This repository is the public download channel. The application source is proprietary and is not published here; the repository contains documentation, the license and the demo GIF only.

**Do I need a paid TradingView plan?**
The terminal arranges charts with its own layout engine, so many charts can share one window. Your TradingView account and plan still govern what TradingView itself allows (data, indicators, alerts, simultaneous sessions). The terminal is not affiliated with TradingView and does not bypass their terms.

**How many accounts can I use?**
Up to eight isolated profiles. Each profile signs in separately and keeps its own session and data. TradingView's own plan limits still apply to each account.

**Does the terminal see my password?**
No. Sign-in happens in a genuine TradingView page inside the profile, and the terminal does not read or store credentials. Sessions live in that profile's WebView2 data folder under your Windows user profile.

**Does it send telemetry?**
The terminal itself collects none. The embedded TradingView pages behave as TradingView does in a browser.

**Why does one chart use around 250 MB?**
That is TradingView's web runtime per chart page, not the terminal shell. The shell stays in the tens of MB no matter how many panes you open.

**Windows shows a SmartScreen warning — is that expected?**
The executable may not be code-signed. Verify the SHA-256 against `SHA256SUMS.txt` first; if it matches, use **More info → Run anyway**. Never run a package whose hash does not match.

**My antivirus quarantined the installer — what should I do?**
A self-extracting installer that was just published and has not been seen much yet can trip heuristic detections even though it is harmless. Do not skip verification: compare the file's SHA-256 with `SHA256SUMS.txt`, and restore it from quarantine only when they match. Then report the false positive together with the file and its hash — for Microsoft Defender at [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/en-us/wdsi/filesubmission); these reports are normally cleared within a day or two. If your product keeps blocking the installer, use the Portable ZIP instead.

**Does it run on macOS or Linux?**
No. It requires Windows 10/11 x64 and the WebView2 runtime.

### 💖 Support the project

[![Donate crypto with NOWPayments](assets/nowpayments-banner.png)](https://nowpayments.io/donation/XUtility)

If MultiChart saves you time, you can support its development with crypto. Donations are handled by **NOWPayments** — BTC, ETH, USDT and 300+ coins. The pink heart in the app's master bar opens the same page in your browser.

**Donation page:** [nowpayments.io/donation/XUtility](https://nowpayments.io/donation/XUtility)

### ⚠️ Disclaimer

TradingView is a trademark of TradingView, Inc. This project is not affiliated with, endorsed by or sponsored by TradingView. Trading involves substantial risk; this software is a window-management tool, not investment advice. Use it at your own risk and in accordance with TradingView's terms of service.

---

## 🇮🇷 راهنمای فارسی

### 📌 معرفی

**MultiChart-TradingView** یک ترمینال دسکتاپ مستقل و سریع برای ویندوز است که چندین چارت تریدینگ‌ویو را روی یک صفحه می‌چیند و نماد، کراسهیر و رسم‌ها را بین چارت‌ها هماهنگ نگه می‌دارد — **بدون قفل چیدمان پولی و بدون هیچ اکستنشن مرورگر**. خروجی برنامه یک فایل اجرایی نیتیو است: بدنه با Rust/Tauri v2 و هر چارت در یک WebView2 مستقل.

ورود به حساب در یک صفحه واقعی تریدینگ‌ویو داخل پروفایل اختصاصی انجام می‌شود، پس OAuth، پس‌کی و ورود دومرحله‌ای همان‌طور که تریدینگ‌ویو انتظار دارد کار می‌کند.

> **این ریپو فقط کانال دانلود و مستندات است.** سورس برنامه در اینجا منتشر نمی‌شود؛ فایل‌های نصبی در بخش [Releases](https://github.com/XUtility/MultiChart-TradingView/releases/latest) قرار دارند.

### 🆕 تازه در نسخه ۱.۵.۸

* 📏 **تنظیم ارتفاع اوسیلاتورها با موس و پریست اندیکاتور برای هر نماد:** خط بالای هر ساب‌پنل اوسیلاتور (`MACD`، `RSI` و اندیکاتورهای Pine) قابل گرفتن و کشیدن با موس برای تغییر ارتفاع است (با دابل‌کلیک به اندازهٔ پیش‌فرض برمی‌گردد) و تنظیمات هر نماد به‌صورت جداگانه ذخیره می‌شود.
* 📜 **ارتقای موتور Pine Script نسخه ۴ تا ۶ و عیب‌یابی پیش‌نمایش:** پشتیبانی کامل از `security()` نسخه ۴ و فراخوانی‌های `request.security` از طریق توابع کمکی، ایندکس تاپل‌ها، `math.log10`، `ta.adosc`، `ta.anchored_vwap`، متغیرهای هم‌نام دستورات (`var bgcolor`)، توابع سبک Boitoki و نمایش دقیق آمار رسم و خطاهای پیش‌نمایش اندیکاتورها.

### 🆕 تازه در نسخه ۱.۵.۶

* 🏷️ **قیمت کندل برگشت — هرجا که خودتان انتخاب کنید:** ردیف `O · H · L · C` دوباره روی چارت می‌آید، به‌صورت زنده با کراس‌هیر روی کندل‌ها حرکت می‌کند و با بیرون رفتن موس به آخرین کندل برمی‌گردد. محلش را یک‌بار در **تنظیمات ← نوار ابزار** انتخاب می‌کنید: **کنار نماد** (همان ردیف راهنمای خود تریدینگ‌ویو، دقیقاً مثل نسخه وب) یا **داخل نوار اطلاعات چارت** که خودمان اضافه کردیم. تعداد اعشار از خود نماد خوانده می‌شود (EURUSD پنج رقم، XAUUSD دو رقم)، مقدار بسته و درصد تغییر بر اساس جهت کندل رنگ می‌گیرند و با یک کلیک هم خاموش می‌شود.

### 🆕 تازه در نسخه ۱.۵.۵

* 📈 **موتور اندیکاتورهای داخلی بدون محدودیت (بیش از ۴۰ اندیکاتور):** افزودن همزمان اندیکاتورهای پرکاربرد روی چارت اصلی و ساب‌پنل (`EMA`، `Ichimoku Cloud`، `Bollinger Bands`، `Supertrend`، `RSI`، `MACD`، `VWAP`، `ATR` و ...) بدون محدودیت تعداد اندیکاتور در پلن رایگان تریدینگ‌ویو.
* 📜 **کامپایلر اختصاصی Pine Script نسخه ۴ / ۵ / ۶ (`+ کد Pine`):** امکان وارد کردن مستقیم کد اندیکاتورهای تریدینگ‌ویو (از جمله کتابخانه‌های سبک TradingFinder / SMC مثل `OBRefiner`، `OBDrawing`، `FVGDetector`، `LiquidityFinder`، ساختارهای `type`/`method`/`enum`/`matrix`/`polyline`/`map`، جدول `table`، باکس/خط/لیبل/فیل، `request.security`، تابع `time_close()`، `input.enum` و `input.timeframe`) همراه با تشخیص خودکار تم روشن و تیره چارت (`chart.bg_color`).
* 🎛️ **منوی تنظیمات ۳ تبه اندیکاتورها دقیقاً مشابه تریدینگ‌ویو (`Inputs` · `Style` · `Visibility`):**
  * **Inputs:** دسته‌بندی خودکار تنظیمات بر اساس `group` همراه با منوهای کشویی روان و پرش خودکار به بالا در لبه صفحه.
  * **Style:** چک‌باکس مخفی/آشکارسازی هر خط و ابر، تنظیم رنگ و شفافیت (`Opacity`)، انتخاب ضخامت (`1..4px`) و نوع خط (`Solid` / `Dashed` / `Dotted`)، به‌علاوه تنظیمات `Precision`، نمایش برچسب قیمت و مقادیر در نوار وضعیت (`Status line`).
  * **Visibility:** فیلتر دقیق نمایش اندیکاتور در هر تایم‌فریم (`Ticks`، ثانیه، دقیقه، ساعت، روز، هفته، ماه و `Ranges`) همراه با دکمه‌های **Defaults** و **Ok**.
* 🪟 **بهبود آیکون سینی (Tray)، بسته‌شدن کامل و اسکرول دوطرفه:** باز و بسته شدن یک‌کلیکی برنامه از آیکون کنار ساعت (Tray)، خروج تمیز تمام پروسه‌های WebView2 با `Quit`، و هماهنگی کامل اسکرول دوطرفه و نشانگر تایپ در منوهای شناور.

#### 📸 تصاویر امکانات جدید

![کاتالوگ اندیکاتورهای بدون محدودیت و اجرای Pine Script روی چارت](assets/feature-indicators-pine.png)

![منوی تنظیمات ۳ تبه Inputs، Style و Visibility دقیقاً مشابه تریدینگ‌ویو](assets/feature-3tab-settings.png)

![پنجره مستقل Expert Pro HUD و خطوط پوزیشن باز متاتریدری](assets/feature-expert-mt5-hud.png)

### 🆕 تازه در نسخه ۱.۵.۱

* 📈 **خطوط پوزیشن باز و سفارش فعال با ظاهر متاتریدر:** پس از باز شدن معامله یا ثبت سفارش معلق، باکس‌های تنظیم اولیه جمع شده و خطوط با استایل خط‌چین‌نقطه‌ای نازک متاتریدر (`#<ticket> buy/sell <lot>`، `sl`، `tp`، `be`، `pc`) با کنتراست خودکار متن روی چارت روشن یا تیره نمایش داده می‌شوند.
* 🖱️ **باز کردن سریع با کلیک مستقیم روی `Open` و رفع ماندن خطوط پیش‌نمایش:** امکان کلیک مستقیم روی بخش `Open` در خط پیش‌نمایش روی چارت برای اجرای فوری معامله اضافه شد و تداخل درگ ناتمام یا فوکوس ورودی‌ها هنگام خاموش بودن `Keep Lines` به‌طور کامل برطرف گردید.

### 🆕 تازه در نسخه ۱.۵.۰

* 🤖 **پنجره مستقل گوشه صفحه Expert Pro و موتور معاملاتی دمو:** جداسازی کامل بخش ریسک و معامله دمو به یک پنجره حرفه‌ای همیشه-رو با پلن‌های `A / B / C`، محاسبه دقیق حجم بر اساس `Lot` و درصد ریسک (شامل جفت‌ارزهای پایه دلاری مثل `USDJPY`)، گرفتن قیمت دقیق زنده از چارت، پیش‌نمایش و درگ خطوط معامله، هدف خودکار `1:3`، پاک‌سازی خودکار خطوط تنظیم هنگام خاموش بودن `Keep Lines`، و اجرای واقعی `Break Even` و `Partial` هم به‌صورت خودکار و هم دستی.
* 🛡️ **رفع صفحه سیاه و حذف کامل تبلیغات روی چارت:** بهینه‌سازی پنجره اعلان بالا-راست، حذف کامل تبلیغات و دکمه‌های `✕` اضافی در تریدینگ‌ویو، پاک‌سازی کش GPU بین آپدیت‌ها و بازیابی خودکار سطح گرافیکی WebView2 بدون ریلود چارت.
* 📊 **اصلاح حالت تک‌چارته و قالب‌های MTF:** اعمال دقیق حالت تک‌چارته (`Single`) و تایم‌فریم‌های قالب‌های `MTF` در همه چارت‌ها.

### 🆕 تازه در نسخه ۱.۴.۸

* 🚫 **رفع فریز شدن چارت و لایه خاکستری تبلیغات:** تبلیغات تصویری و لایه‌های خاکستری خالی در `#overlap-manager-root` بلافاصله به همراه پس‌زمینه‌شان حذف می‌شوند تا چارت قفل نشود.
* 🎮 **مخفی شدن ساعت‌ها در بازی و برنامه‌های تمام‌صفحه:** ساعت شناور فقط زمانی که پنجره اصلی برنامه فعال است نمایش داده می‌شود و ساعت تسک‌بار هم هنگام اجرای بازی یا ویدیو تمام‌صفحه مخفی می‌گردد.

### 🆕 تازه در نسخه ۱.۴.۷

* 🛠️ **رفع باگ ثبت ژورنال و حذف هشدارها:** ثبت معامله از ماشین‌حساب ریسک در ژورنال برای حجم‌های بالای ۱۰۰۰ اصلاح شد، حذف تک‌تک هشدارها با دکمه `×` دیگر منوی سریع را نمی‌بندد و ساعت شناور بلافاصله پس از روشن شدن با نماد و قیمت چارت فعال همگام می‌شود.

### 🆕 تازه در نسخه ۱.۴.۶

* 🕒 **ساعت شناور با منوی نیم‌دایره و ذخیره موقعیت:** ساعت همیشه-رو و قابل جابه‌جایی با ماوس (با دکمه `Pin` برای قفل موقعیت) که با کلیک رویش منوی نیم‌دایره شامل تاریخ شمسی/میلادی، نماد و قیمت لحظه‌ای، شمارش معکوس کندل (`5m / 15m / 1H`)، تغییر سریع تایم‌زون (`Sys / IR / NY / LON`) و زنگ هشدار باز می‌شود.
* 🌍 **ساعت سشن‌های ICT روی خود چارت:** نمایش کیل‌زون‌های `Asia`، `London`، `NY AM` و `London Close` (به وقت نیویورک) در گوشه بالا سمت راست چارت با شمارش معکوس سشن بعدی و کلید خاموش/روشن.
* 📊 **قالب‌های آماده چندتایم‌فریمی (MTF):** ۵ چیدمان آماده (`4H/15m/5m`، `1D/4H/1H`، `1H/15m/1m`، `15m/5m/1m` و `1D/4H/15m/5m`) با همگام‌سازی خودکار نماد.
* 🧰 **ابزارهای سریع روی چارت:** ماشین‌حساب ریسک (دریافت خودکار قیمت چارت + دکمه **ثبت در ژورنال همراه با اسکرین‌شات چارت**)، مرکز هشدارها (حالت تکرارشونده، زنگ هشدار و خطوط سطح هشدار روی چارت) و یادداشت چسبان اختصاصی برای هر نماد.
* 📅 **تقویم سود و زیان (PnL Calendar) در ژورنال میز کار:** نمایش رنگی روزهای معاملاتی بر اساس مجموع `R` و شناسایی بهترین سشن ICT.
* 🔒 **قفل چیدمان، خواب خودکار تب‌های غیرفعال و لوگوی جدید:** جلوگیری از تغییر تصادفی اسپلیترها و تب‌ها، آزادسازی خودکار تب‌های غیرفعال پس از ۱۵ دقیقه و آیکون جدید برنامه.

### 🆕 تازه در نسخه ۱.۳.۲۵

* 📦 **آپدیت هر دو مسیر را امتحان می‌کند و فقط وقتی هر دو شکست بخورند تسلیم می‌شود:** بررسی آپدیت دانلود فایل هش را چند بار تلاش می‌کند، و نصب‌کننده ابتدا از API گیت‌هاب و بعد از لینک معمولی انتشار گرفته می‌شود؛ هر کدام پاسخ داد همان برنده است. قطعی موقت یک هاست دیگر آپدیت داخل برنامه را متوقف نمی‌کند.

### 🆕 تازه در نسخه ۱.۳.۲۴

* 📦 **آپدیت کاملاً از مسیر API گیت‌هاب انجام می‌شود:** در شبکه‌هایی که `github.com` و ریدایرکت دانلود انتشار در دسترس نیست، هاست API پاسخ می‌دهد. بررسی آپدیت هش SHA-256 را از متن انتشار و از مسیر اَسِت API می‌خواند و خود نصب‌کننده هم از همان مسیر دانلود و تأیید می‌شود؛ لینک عمومی فقط پشتیبان است. از این نسخه به بعد آپدیت داخل برنامه بدون هیچ دانلود دستی انجام می‌شود.

### 🆕 تازه در نسخه ۱.۳.۲۳

* 🎯 **خط افقی هم‌گام روی قیمت درست می‌نشیند:** مقیاس قیمت و زمان تریدینگ‌ویو در مختصات بوم چارت کار می‌کند و بوم یک قد نوار ابزار پایین‌تر از بالای پنجره شروع می‌شود. رله پیکسل پنجره را پیکسل چارت فرض می‌کرد و خط قیمت در پنل مقابل به همان اندازه جابه‌جا می‌شد؛ حالا هر دو طرف از مبدأ بوم تبدیل می‌کنند.
* ⌨️ **تایپ در دیالوگ‌ها همیشه به فیلد اصلی می‌رسد:** WebView2 روی بعضی سیستم‌ها فوکوس کیبورد را داخل پنجرهٔ آینه می‌برد؛ متن در نسخهٔ آینه دیده می‌شد ولی فیلد واقعی خالی می‌ماند و «Create» رد می‌شد. حالا قبل از بازپخش هر کلیک، فوکوس به برنامه برمی‌گردد، فیلدهای آینه فوکوس نمی‌گیرند و تایپ ظرف ۶۰ میلی‌ثانیه در آینه دیده می‌شود.
* 📦 **بررسی آپدیت با مسدود بودن هاست دانلود متوقف نمی‌شود:** آپدیتر هش SHA-256 را از متن توضیحات انتشار هم می‌خواند که از API گیت‌هاب می‌آید؛ پس حتی وقتی هاست بستهٔ نصب در دسترس نیست، تأیید انجام می‌شود.

### 🆕 تازه در نسخه ۱.۳.۲۲

* 🖱️ **دکمه‌های داخل دیالوگ‌ها روی صفحهٔ مقیاس‌دار دوباره کار می‌کنند:** دیالوگ‌های برنامه روی یک پنجرهٔ شفاف آینه‌ای می‌نشینند تا بالای چارت‌های نیتیو دیده شوند. در لپ‌تاپ ۱۳ اینچ با مقیاس ۱۵۰٪، این آینه با مقیاس دیگری رندر می‌شد و کلیک روی «Create watchlist» کنار دکمهٔ واقعی می‌نشست؛ دیالوگ بسته نمی‌شد و ساخت واچ‌لیست انجام نمی‌شد. حالا آینه خودش را با پنجره‌اش هم‌اندازه می‌کند و هر کلیک و اسکرول را به مختصات واقعی برنامه برمی‌گرداند.

### 🆕 تازه در نسخه ۱.۳.۲۱

* 💻 **بهینه برای صفحهٔ ۱۳ اینچ:** زیر ۱۴۰۰ پیکسل، نوار ابزار روی یک ردیف ۴۴ پیکسلی می‌ماند و دو ردیف نمی‌شود؛ در ۱۲۸۰×۷۲۰ حدود ۲۶ پیکسل ارتفاع بیشتر به چارت می‌رسد. پنل‌ها و دیالوگ‌ها به اندازهٔ پنجره محدود و داخلشان اسکرول می‌شوند، جدول اکانت‌ها دو ستونه می‌شود، و پنجره‌ای که بزرگ‌تر از مانیتور ذخیره شده باشد (رایج در ۱۳ اینچ با مقیاس ۱۵۰٪) به ۹۶٪ عرض و ۹۰٪ ارتفاع مانیتور کوچک و وسط‌چین باز می‌شود.
* 🪶 **سبک‌تر روی سیستم ضعیف:** پنل‌های مخفی دیگر در هر تیک رسم‌ها، ظاهر و وضعیت چارت را نمی‌کاوند و آینهٔ منوها به‌جای کلون‌کردن صفحه هشت بار در ثانیه، فقط هنگام تغییر منتشر می‌شود.

### 🆕 تازه در نسخه ۱.۳.۲۰

* 🛑 **چارت‌ها دیگر خودشان رفرش نمی‌شوند:** دو مسیر خودکار می‌توانستند پنل سالم را بازسازی کنند — نگهبان چارت سیاه، تصویر ناموفق صفحه را روی بعضی درایورها «چارت سیاه» می‌دید، و بررسی اکانت پاسخ خطای نشست را «خروج از حساب» تلقی می‌کرد و چارت‌های آن اکانت را رفرش می‌کرد. هر دو حذف شدند. پنلی که رندررش واقعاً از کار بیفتد هنوز از طریق ضربان بازسازی می‌شود و دکمهٔ **Reload charts** در پنل اکانت‌ها رفرش دستی می‌دهد.
* 👤 **نام اکانت با یک پاسخ خطا عوض نمی‌شود:** بررسی ناموفق یا مسدودشدهٔ نشست به‌تنهایی نمی‌تواند نام را پاک کند؛ باید خود صفحه هم تأیید کند که پروفایل خارج شده است.

### 🆕 تازه در نسخه ۱.۳.۱۹

* 👤 **نام اکانت بر اساس نشست واقعی است:** نام از مقداری خوانده می‌شد که فقط هنگام بارگذاری صفحه ثبت می‌شد؛ چارتی که قبل از لاگین باز شده بود تا همیشه «Guest» می‌ماند و خروج از حساب در پنل دیگر، نام سبز قبلی را باقی می‌گذاشت. حالا برنامه وضعیت نشست را از خود تریدینگ‌ویو داخل همان پروفایل می‌پرسد و فقط با دو پاسخ پیاپی «بدون نشست» نام را پاک می‌کند تا اختلال شبکه نام را از بین نبرد.
* 🎯 **همگام‌سازی کراس‌هیر در همهٔ تایم‌فریم‌ها دقیق است:** رله قبلاً زمان کندلِ اسنپ‌شده و مختصات پیکسل کامل می‌فرستاد و پنل مقابل تا نصف کندل به‌علاوهٔ یک پیکسل جابه‌جا می‌شد؛ در تایم‌فریم‌هایی که کندل پهن است بیشتر به چشم می‌آمد. حالا موقعیت کسری نشانگر منتقل می‌شود و پنل دوم خط را به‌تناسب جای خودش داخل همان کندل می‌گذارد.

### 🆕 تازه در نسخه ۱.۳.۱۸

* 🖤 **چارت بعد از تب جدید یا جابه‌جایی بین تب‌ها سیاه نمی‌ماند:** WebView2 سطح نمایش پنل را وقتی مخفی است جمع می‌کند و در بازگشت همیشه فریم تازه نمی‌سازد؛ برای همین تنها راه رفرش دستی بود. حالا پنل برگشته هندسه‌اش را دوباره می‌گیرد و بیدار می‌شود، و نگهبان همان کاری را می‌کند که دستی می‌کردید: اول صفحه را در جا رفرش می‌کند و فقط اگر جواب نداد پنل را از نو می‌سازد، با انتظار بسیار کوتاه‌تر.
* 📋 **ساخت واچ‌لیست همیشه ثبت می‌شود:** نام خالی دیالوگ را می‌بست و چیزی نمی‌ساخت، کلیک چند پیکسل بیرون کارت آن را لغو می‌کرد و خطای ذخیره بی‌صدا بود. حالا دیالوگ با فیلد خالی باز می‌ماند، کلیک روی زمینه لغو نمی‌کند، ذخیره‌شدن بررسی می‌شود و پنل روی چیپ جدید باز می‌ماند.
* 👤 **نام اکانت با ورود و خروج هماهنگ است:** چارتی که از صفحهٔ خودش وارد شده باشد کاربرش را گزارش می‌کند و خروج از حساب نام سبز را پاک می‌کند.
* 🧹 **به‌روزرسانی، باقی‌مانده‌های خودش را پاک می‌کند:** یک بار برای هر نسخه، کش‌های GPU/ترکیب‌بندی پوسته و همهٔ پروفایل‌ها و نصب‌کننده‌های دانلودشده پاک می‌شوند. کوکی‌ها، Local Storage (چیدمان، واچ‌لیست، قالب‌ها) و IndexedDB دست‌نخورده می‌مانند، پس نه لاگین دوباره لازم است نه تنظیم مجدد.

### 🆕 تازه در نسخه ۱.۳.۱۷

* 📋 **همهٔ واچ‌لیست‌هایی که می‌سازید در دسترس‌اند:** چیپ‌های لیست‌ها روی یک ریل پنهان می‌نشستند و لیست تازه بیرون از دید می‌افتاد و انتخاب‌شدنی نبود. حالا چیپ‌ها در چند ردیف می‌پیچند، نوار باریک اسکرول دارند و لیست فعال هربار که پنل باز می‌شود به دید می‌آید.
* 🖤 **پنل سیاه چارت دوباره خودش درمان می‌شود:** نگهبان قبلاً خروجی رندرِ آفسکرین صفحه را می‌خواند و پنلی که سطح نمایش‌داده‌شده‌اش از کار افتاده بود (ریست GPU، جابه‌جایی بین مانیتورها، پارک‌شدن پنجره توسط ویندوز) هنوز آفسکرین کامل رندر می‌شد؛ برای همین نگهبان چارت را سالم می‌دید درحالی‌که صفحه سیاه بود. حالا پیکسل‌های واقعی روی صفحه خوانده می‌شوند و پنلی که دو بار پیاپی یک‌رنگ بماند بازسازی می‌شود. پنلی که دوباره نقاشی کند سهمیهٔ بازسازی‌اش برمی‌گردد.
* 🔐 **ورود گوگل پنجرهٔ پاپ‌آپ خودش را باز می‌کند:** نسخهٔ قبلی نشانی پاپ‌آپ گوگل را داخل پنجرهٔ ورود باز می‌کرد؛ بعد از انتخاب اکانت، گوگل به صفحه‌ای برمی‌گشت که opener نداشت و جریان تأیید روی صفحهٔ سفید می‌ماند. حالا خود WebView2 پاپ‌آپ را در همان پروفایل و با opener باز می‌کند، درست مثل یک مرورگر معمولی.

### 🆕 تازه در نسخه ۱.۳.۱۶

* 🧷 **دکمهٔ + واچ‌لیست دیگر برنامه را قفل نمی‌کند:** دیالوگ بومی نام در ویندوز باز می‌شد و زیر پنجرهٔ شفاف واسط می‌افتاد؛ نه قابل کلیک بود و نه قابل بستن، و کل برنامه تا ری‌استارت بی‌استفاده می‌ماند. حالا یک دیالوگ داخل خود برنامه است: نام را بنویسید، **Enter** می‌سازد و **Esc** لغو می‌کند.
* 🔐 **ورود گوگل داخل پروفایل خود اکانت کامل می‌شود:** پنجرهٔ تأیید گوگل که از چارت باز می‌شد به مرورگر پیش‌فرض سیستم سپرده می‌شد و کوکی‌های آن پروفایل را نداشت، برای همین بعد از انتخاب اکانت صفحهٔ تأیید سفید می‌ماند. حالا پنجره‌های ورود گوگل و تریدینگ‌ویو داخل پنجرهٔ ورود همان اکانت و با همان پروفایل WebView2 چارت‌ها باز می‌شوند و بعد از تکمیل ورود، پنل‌های آن اکانت خودکار بارگذاری دوباره می‌شوند. لینک‌های معمولی همچنان در مرورگر باز می‌شوند.
* 🖤 **چارت‌ها دیگر بعد از چند دقیقه سیاه نمی‌شوند:** دو نسخهٔ هم‌زمان از برنامه یک پروفایل WebView2 را شریک می‌شوند و WebView2 دو رانتایم روی یک پروفایل را پشتیبانی نمی‌کند؛ نتیجه‌اش چارت سیاه و خرابی ورود است. حالا اجرای دوم برنامه، پنجرهٔ باز را جلو می‌آورد و نسخهٔ رقیب نمی‌سازد.
* ✍️ نام فارسی واچ‌لیست در عنوان نوار ابزار کامل نمایش داده می‌شود.

### 🆕 تازه در نسخه ۱.۳.۱۳

* ⏱️ **ستاپ یک‌کلیکی — بدون ویزارد و بدون Nextهای تکراری:** نصب‌کننده قبلاً صفحه‌های خوش‌آمد، لایسنس، مسیر نصب، «قبلاً نصب شده» و پایان را یکی‌یکی نشان می‌داد و هر کدام یک کلیک می‌خواست. حالا مستقیم روی پنجرهٔ پیشرفت باز می‌شود، همان‌جایی که نسخهٔ قبلی نصب بوده نصب می‌کند، هر مرحله را همان لحظه نشان می‌دهد، شورتکات دسکتاپ و منوی استارت را می‌سازد، ترمینال را باز می‌کند و خودش بسته می‌شود. از دکمه‌ها فقط **Cancel** مانده است.
* 🖤 **پنجرهٔ پیشرفتی هم‌رنگ خود برنامه:** ستاپ با پالت تیرهٔ ترمینال کشیده می‌شود — نوار پیشرفت آبی روی زمینهٔ تیره و لاگ مراحل با رنگ‌های خود برنامه، به‌جای دیالوگ سفید پیش‌فرض ویندوز.

*از نسخهٔ ۱.۳.۱۲:* پنل چارتی که نقاشی‌اش متوقف شود ظرف حدوداً نیم دقیقه خودش درمان می‌شود.

### 🆕 تازه در نسخه ۱.۳.۱۲

* 🩹 **چارتِ سیاه‌شده خودش درمان می‌شود:** ویندوز می‌تواند نقاشی یک سطح چارت را بعد از پوشیده‌شدن (باز شدن برنامه‌ای دیگر، مینیمایز شدن ترمینال، بیدار شدن مانیتور) متوقف کند، در حالی که صفحه هنوز زنده است؛ نتیجه‌اش پنلی بود که روی یک پس‌زمینه یکدست می‌ماند و هیچ‌چیز آن را برنمی‌گرداند. حالا ترمینال پیکسل واقعی هر پنل را می‌خواند و پنلی که سیاه بماند ظرف نیم دقیقه خودکار بازسازی می‌شود. ردیاب اشغال‌شدن پنجره در Chromium هم خاموش شده تا این اتفاق خیلی کمتر بیفتد.

### 🆕 تازه در نسخه ۱.۳.۱۱

* 🧲 **دکمهٔ مگنت و ظاهر سراسری دوباره جواب می‌دهند:** منوی این دو دکمه داخل نوار ابزارِ افقی‌اسکرول‌شونده باز می‌شد و همان نوار آن را می‌برید؛ برای همین کلیک روی آیکن‌ها بی‌اثر به نظر می‌رسید. حالا منو به‌صورت شناور زیر دکمه، بالای نوار ابزار و چارت باز می‌شود و کامل قابل کلیک است.
* 🚫 **کارت تبلیغاتی پایین-چپ چارت خودکار بسته می‌شود:** کارت دعوت/تبلیغ تریدینگ‌ویو (یک اسلات تبلیغاتی گوگل که دکمهٔ × آن داخل iframe جداافتاده است) بلافاصله پنهان می‌شود و دیگر گوشهٔ چارت را نمی‌پوشاند.
* 🪟 *از نسخه ۱.۳.۱۰:* **پنجرهٔ تنظیمات رسم دیگر روی کار شما نمی‌افتد:** کنار خود شکل و نوار ابزار شناورش باز می‌شود، با کشیدن هدر جابه‌جا می‌شود، جای آن برای بار بعد ذخیره می‌شود و با یک کلیک تا نوار عنوان جمع می‌شود. دوبار کلیک روی هدر آن را به جای خودکار برمی‌گرداند، `Ctrl+Enter` تغییرات را تأیید می‌کند و `Esc` فقط همین پنجره را می‌بندد.
* ↩️ **واگرد و ازنو برای همهٔ کارهای رسم:** ساخت، جابه‌جایی، تغییر شکل، تغییر سبک، تکثیر، قفل، حذف و پاک‌کردن؛ یا با دو فلش جدید در نوار ابزار ترسیم یا با `Ctrl+Z` / `Ctrl+Y` (`Ctrl+Shift+Z`). برای هر نماد ۶۰ مرحله نگه داشته می‌شود.
* ⧉ **تکثیر رسم** از نوار ابزار شناور یا با `Ctrl+D` — نسخهٔ کپی دو کندل جلوتر قرار می‌گیرد و همان لحظه انتخاب می‌شود.
* 🖥️ *از نسخه ۱.۳.۹:* **چارت روی هر مانیتور و هر مقیاسی اندازه کامل می‌گیرد:** سطح چارت نیتیو حالا بر اساس پیکسل واقعی دستگاه اندازه‌گیری می‌شود و بعد از هر تغییر چیدمان، DPI یا مانیتور دوباره محاسبه می‌شود. روی مانیتورهای ۱۹ اینچ، نمایشگرهای با مقیاس بالا و ویندوزهایی که گزینه «Override high DPI scaling» روشن دارند، قبلاً چارت کوچک می‌شد و گوشه بالا-چپ می‌ماند و اطرافش فضای تیره دیده می‌شد؛ حالا همیشه دقیقاً کل پنل خودش را پر می‌کند.
* 📐 **نوار ابزار روی پنجره‌های باریک جا می‌شود:** زیر ۱۹۹۰ پیکسل دکمه‌های سمت راست آیکونی می‌شوند، زیر ۱۴۰۰ پیکسل نوار دو ردیفه می‌شود و زیر ۱۰۰۰ پیکسل برچسب‌های اضافی حذف می‌شوند. در ۱۲۸۰×۷۲۰، ۱۳۶۶×۷۶۸ و ۱۰۲۴×۶۰۰ هیچ دکمه‌ای بریده یا غیرقابل‌کلیک نمی‌ماند.
* 🎨 *از نسخه ۱.۳.۸:* **ابزارهای رسم مثل خود تریدینگ‌ویو:** روی هر رسم کلیک کنید تا نوار ابزار شناور سفید بالای آن باز شود — استایل، متن، ضخامت خط، نوع خط، قفل، حذف و پنجره تنظیمات کامل. پنجره تنظیمات همان چهار تب تریدینگ‌ویو را دارد: **Style**، **Text**، **Coordinates** و **Visibility**؛ پس رنگ، برچسب قیمت، امتداد خط، خم شدن از نقطه میانی، چیپ آمار حرکت و مخفی‌کردن رسم روی تایم‌فریم‌های دلخواه همه از روی خود چارت انجام می‌شود.
* 🔵 **دستگیره‌های انتخاب و تغییر اندازه واقعی:** حلقه‌های آبی تریدینگ‌ویو روی نقاط خطوط و شکل‌ها، و هشت دستگیره روی مستطیل (چهار گوشه و چهار وسط ضلع) که هر کدام فقط همان ضلع را جابه‌جا می‌کند.
* ✏️ **متن و برچسب برای هر رسم:** اندازه، بولد، ایتالیک، رنگ و تراز؛ برچسب قیمت روی مقیاس راست هر نقطه؛ چیپ آمار با قیمت و درصد حرکت، سبز یا قرمز.
* 🔒 **قفل و نمایش بر اساس تایم‌فریم:** رسم قفل‌شده تا باز نشود جابه‌جا، تغییر شکل یا حذف نمی‌شود، و تب Visibility تعیین می‌کند هر رسم روی کدام تایم‌فریم‌ها دیده شود.
* ⏮️ *از نسخه ۱.۳.۷:* **بک‌تست / پخش مجدد کندل** — تاریخ را انتخاب می‌کنید و همه کندل‌های بعد از آن با پرده‌ای هم‌رنگ پس‌زمینه چارت پوشیده می‌شوند؛ با `←` / `→` مرز را جلو یا عقب می‌برید — یک کندل یا ۵ / ۱۰ کندل. فقط در چیدمان تک‌چارت و مقیاس قیمت، لجند و تگ قیمت آخر به کندل‌های آشکار محدود می‌شوند تا آینده مخفی لو نرود.

### ✨ قابلیت‌های کلیدی

* 🖥️ **یک پنجره، چندین چارت:** شبکه چارت دلخواهت را بساز و تب‌ها، چیدمان و چارت‌ها را همان‌طور که رها کردی برگردان. اندازه و موقعیت پنجره بعد از بستن به یاد می‌ماند و آیکون سینی (Tray) ترمینال را همیشه در دسترس نگه می‌دارد.
* 🔀 **۴۸ چیدمان، از تک‌چارت تا گرید ۱۶ خانه‌ای:** ۱، ۲ (عمودی/افقی)، ۳، ۴، ۵، ۶، ۷، ۸، ۹، ۱۰، ۱۲ و ۱۶ چارت با پیش‌نمایش بصری در نوار بالا؛ خطوط تقسیم قابل کشیدن و با دابل‌کلیک روی حالت برابر برمی‌گردند.
* 👤 **تا ۸ حساب تریدینگ‌ویو مستقل:** هر تب در یکی از هشت پروفایل (`acc_1` تا `acc_8`) اجرا می‌شود و هر پروفایل پوشه داده WebView2 خودش را دارد؛ نشست، چیدمان و رسم‌ها بین حساب‌ها قاطی نمی‌شود. تب‌هایی که یک پروفایل دارند می‌توانند کنار هم باز بمانند: فقط تب فعال اتصال چارت‌ها را نگه می‌دارد و تب‌های پس‌زمینه همان پروفایل هنگام برگشتن دوباره باز می‌شوند، تا یک حساب از محدودیت چند تب تریدینگ‌ویو رد نشود. اگر باز هم پنجره محدودیت پلن ظاهر شد، خودکار بسته می‌شود و تب‌های پس‌زمینه آزاد می‌شوند (به‌جای زدن دکمه Restore connection که اتصال را از چارت مقابل می‌قاپد). دکمه **Accounts** شبکه پروفایل‌ها را باز می‌کند؛ هر پروفایل پنجره ورود مستقل خودش را دارد و نام کاربری حساب همان پروفایل را نشان می‌دهد (یا دکمه **Open sign-in** اگر هنوز وارد نشده). دکمه **Hide names** در سربرگ، همه نام‌ها را با نقطه جایگزین و تولتیپ را حذف می‌کند و انتخابش ذخیره می‌شود. با کلیک روی نشان `[A#]` هر تب، آن تب را به پروفایل دیگری ببرید و سپس **Reload charts** بزنید.
* 🛠️ **نوار ابزار رسم شناور و شخصی‌سازی‌شدنی:** خط روند، افقی، پیکان، فیبوناچی، براش، متن، گن باکس و پوزیشن معاملاتی؛ فقط ابزارهای مورد علاقه‌تان را روی نوار نگه دارید و حالت آهنربا را از همان نوار انتخاب کنید. ابزاری که انتخاب می‌کنید فقط به همان تب و همان رسم مربوط است و به بقیه چارت‌ها سرایت نمی‌کند.
* 🎨 **ظاهر سراسری و قالب‌های مشترک:** از دکمه پالت در نوار ابزار، حساب منبع را انتخاب کنید. گزینه **Sync chart appearance** پس‌زمینه، گرید، مقیاس‌ها و رنگ کندل‌ها را به همه چارت‌های متصل می‌برد؛ حساب منبع ظاهر خودش را نگه می‌دارد. قالب‌هایی که روی حساب منبع در منوی Templates تریدینگ‌ویو ذخیره می‌کنید در همین منو ظاهر می‌شوند و با یک کلیک استایل رسم‌های جدید در تب فعال می‌شوند.
* 🔍 **جستجوی زنده نماد + واچ‌لیست:** نتایج همه بروکرها و صرافی‌ها با برچسب نام آن‌ها، و اعمال نماد روی همه چارت‌های متصل با یک کلیک.
* 📊 **دکمه‌های نمایش روی نوار بالا:** Symbol، Crosshair (همگام‌سازی نشانگر بین چارت‌ها)، Chart Info، Sync (`Ctrl+S` برای ذخیره و همگام‌سازی رسم‌ها در فضای ابری)، Drawings (نمایش/مخفی‌سازی نوار ابزار رسم سمت چپ)، Max Space (حذف تمام عناصر اضافی تریدینگ‌ویو) و Legend (نمایش/مخفی‌سازی مقادیر اندیکاتورها).
* 🎯 **همگام‌سازی کراسهیر بین چارت‌ها:** نشانگر موس بر اساس **زمان کندل و قیمت** (نه پیکسل صفحه) بین چارت‌های تب فعال منتقل می‌شود، پس با تایم‌فریم، اندازه و زوم متفاوت هم دقیق می‌ماند. چارت‌های هم‌نماد خط قیمت را هم نشان می‌دهند و نماد متفاوت فقط خط زمان را می‌گیرد؛ هنگام انتخاب ابزار رسم متوقف می‌شود و با دکمه **Crosshair** خاموش/روشن می‌شود.
* ⛶ **بزرگ‌کردن تکی پنل:** با `Alt+Enter`، `Alt+کلیک` روی چارت یا دکمه fullscreen خود تریدینگ‌ویو، آن پنل روی بقیه باز می‌شود و دوباره برمی‌گردد.
* ⏮️ **بک‌تست (پخش مجدد کندل):** از دکمه **Backtest** در نوار بالا تاریخ را انتخاب کنید؛ کندل‌های بعد از آن با پرده‌ای هم‌رنگ پس‌زمینه چارت پوشیده می‌شوند. با `←` / `→` یک‌یکی (یا ۵ و ۱۰ تایی) جلو بروید، زمان و OHLC هر کندل را ببینید و با `Esc` خارج شوید. فقط در چیدمان تک‌چارت، و مقیاس قیمت هم به کندل‌های آشکار محدود می‌شود تا سقف/کف آینده لو نرود.
* 🎨 **رسم حرفه‌ای در بک‌تست:** خط روند، مستطیل، فیبوناچی، پوزیشن لانگ/شورت، براش و متن با دستگیره‌های آبی انتخاب و تغییر اندازه، نوار شناور تنظیمات، برچسب قیمت، چیپ آمار، قفل و نمایش بر اساس تایم‌فریم — رسم‌ها روی نماد ذخیره می‌شوند و بعد از باز کردن دوباره همان‌جا هستند.
* 🔄 **آپدیت از داخل برنامه:** دکمه Update آخرین ریلیز گیت‌هاب را با نسخه فعلی مقایسه می‌کند و بسته مناسب را با نوار پیشرفت دانلود می‌کند. **بسته‌ای که چک‌سام SHA-256 منتشرشده نداشته باشد اصلاً دانلود نمی‌شود، و فایل دانلودشده تا وقتی هش آن روی دیسک با چک‌سام مطابقت نکند اجرا نمی‌شود**؛ اگر به‌روز باشید همین را اعلام می‌کند.
* 🔐 **ورود به حساب و ماندگاری:** ورود در صفحه واقعی تریدینگ‌ویو داخل هر پروفایل انجام می‌شود و نام حساب همان پروفایل به شبکه Accounts گزارش می‌شود (قابل پنهان‌سازی با **Hide names**)؛ رسم‌ها، اندیکاتورها، قالب‌ها و تنظیمات هر حساب در همان نشست پروفایل باقی می‌ماند. ترمینال خودش هیچ تله‌متری جمع نمی‌کند؛ چارت‌های داخل آن صفحات تریدینگ‌ویو هستند و مثل مرورگر رفتار می‌کنند.
* 🛡️ **سطح تماس محدود:** صفحه چارت‌ها فقط از طریق کانال یک‌طرفه `document.title` با ترمینال حرف می‌زنند و هیچ دسترسی IPC ندارند؛ پس یک صفحه نمی‌تواند به بدنه برنامه فرمان بدهد. پنجره‌های pop-up و `window.open` هرگز داخل ترمینال باز نمی‌شوند و به مرورگر پیش‌فرض می‌روند. ورودی نماد و تایم‌فریم قبل از رسیدن به چارت اعتبارسنجی می‌شود.
* ⚡ **محیط تمیز:** بدون سایدبار، تبلیغ و شلوغی — کل صفحه مال چارت‌هاست.

#### 🧩 ماتریس پشتیبانی Pine Script (اندیکاتورهای سفارشی)

موتور Pine داخلی (`src/pine-engine.js`) سطح قیمتی/حجمی رایج در بیشتر اندیکاتورهای منتشرشده را پوشش می‌دهد: بیش از ۷۰ تابع `ta.*` (میانگین‌ها، RSI، MACD، بولینگر، سوپرترند، VWAP و anchored VWAP، پیوت‌ها و…)، مجموعه‌ی کامل `math.*` و `str.*`، بخش عمده‌ی `array.*`/`matrix.*`/`map.*`، همه‌ی رسم‌ها (plot، خط، باکس، لیبل، جدول، fill و…)، ‏`request.security` از جمله املای قدیمی `security()` در Pine v4 و فراخوانی از طریق توابع کمکی، و سطح زبان v1 تا v6 در عمل (var، حلقه، switch، تاپل، UDT و متد، import کتابخانه‌های TradingView و خانواده‌ی SMC در TradingFinder).

پشتیبانی نمی‌شوند: درخواست‌های داده‌ی بنیادی (`request.financial`، سود تقسیمی، earnings و…) چون فید داده نداریم، و اجرای کامل بک‌تست `strategy.*` در حالت اندیکاتور. هر تابع پشتیبانی‌نشده به‌جای سکوت، روی چارت با پیام «Unsupported Pine function» مشخص می‌شود و هنگام Import هم اسکریپت روی داده‌ی نمونه تست می‌شود تا قبل از افزودن، نتیجه را ببینید.

### ⏮️ تاریخچه داده برای بک‌تست

بک‌تست همان کندل‌هایی را نشان می‌دهد که چارت از قبل بارگذاری کرده، و مقدار تاریخچه‌ای که یک چارت می‌تواند لود کند را تریدینگ‌ویو بر اساس پلن شما تعیین می‌کند، نه ترمینال. اندازه‌گیری‌شده روی حساب رایگان (غیر Pro) با نماد `OANDA:GBPUSD` در نوامبر ۲۰۲۶:

| تایم‌فریم | قدیمی‌ترین کندل | تعداد کندل |
| :--- | :--- | ---: |
| `1m` | 2026-10-25 (حدود ۱۰ روز) | 11,017 |
| `5m` | 2026-10-11 (حدود ۲۴ روز) | 5,094 |
| `15m` | 2026-08-02 (حدود ۳ ماه) | 6,498 |
| `1h` | 2026-01-01 (حدود ۱۰ ماه) | 5,249 |
| `4h` | 2023-01-01 (حدود ۲.۸ سال) | 5,981 |
| `1D` | 2002-05-05 (شروع تاریخچه نماد) | 6,365 |
| `1W` | 2002-05-05 (شروع تاریخچه نماد) | 1,279 |

خلاصه اینکه در پلن رایگان از تایم‌فریم ۱ دقیقه حدود دو هفته و از ۱ ساعته حدود ده ماه عقب‌تر نمی‌روید، اما کندل‌های روزانه و هفتگی تا ابتدای تاریخچه نماد می‌رسند. برای بازه‌های قدیمی‌تر، پیش از باز کردن پنل بک‌تست چارت را به سمت کندل‌های قدیمی‌تر اسکرول کنید تا داده بیشتری لود شود، یا تایم‌فریم بالاتری انتخاب کنید. پلن پولی تریدینگ‌ویو یا بروکر دیگر می‌تواند تاریخچه بیشتری بدهد؛ ترمینال هیچ‌وقت محدودیت‌های تریدینگ‌ویو را دور نمی‌زند.

### ⌨️ کلیدهای میانبر

| میانبر | عملکرد |
| :--- | :--- |
| `Ctrl + T` / `Ctrl + W` | تب حساب جدید / بستن تب فعلی |
| `Ctrl + Tab` | جابه‌جایی بین تب‌های حساب |
| `Ctrl + 1` … `Ctrl + 9` | پرش مستقیم به تب شماره‌دار |
| `Ctrl + S` | ذخیره رسم‌ها در فضای ابری تریدینگ‌ویو |
| `←` / `→` | بک‌تست: مخفی/آشکار کردن کندل بعدی (یا ۵ / ۱۰ تایی) |
| `F11` | تمام‌صفحه |
| `Alt + Enter` / `Alt + کلیک روی پنل` | بزرگ‌کردن یا بازگرداندن همان پنل |
| `Enter` (در کادر جستجو) | اعمال نماد روی چارت‌های متصل |
| `Esc` | بستن منو، پنل یا بک‌تست |
| `دابل‌کلیک روی خط تقسیم` | بازگشت به نسبت برابر |

### 🚀 دانلود و نصب

1. به صفحه [Releases](https://github.com/XUtility/MultiChart-TradingView/releases/latest) بروید و از جدیدترین ریلیز دانلود کنید.
2. یکی را انتخاب کنید:
   * فایل **Portable zip** را استخراج کنید و `MultiChart-TradingView.exe` را اجرا کنید — بدون نصب و بدون دسترسی ادمین.
   * یا نصب‌کننده `setup.exe` / فایل `msi`.
3. برای به‌روزرسانی‌های بعدی از همان دکمه **Update** داخل برنامه استفاده کنید. هر ریلیز فایل `SHA256SUMS.txt` را کنار بسته‌ها منتشر می‌کند؛ آپدیت‌ر بسته بدون چک‌سام را دانلود نمی‌کند و قبل از اجرا، هش فایل روی دیسک را دوباره بررسی می‌کند.

### ❓ پرسش‌های متداول

**سورس برنامه کجاست؟**
این ریپو فقط کانال دانلود عمومی است. سورس برنامه اختصاصی است و اینجا منتشر نمی‌شود؛ اینجا فقط مستندات، لایسنس و گیف نمایشی قرار دارد.

**آیا به اشتراک پولی تریدینگ‌ویو نیاز دارم؟**
ترمینال چیدمان چارت‌ها را با موتور خودش می‌سازد، پس چند چارت در یک پنجره جا می‌شوند. اما حساب و پلن تریدینگ‌ویو شما همچنان تعیین می‌کند خود تریدینگ‌ویو چه چیزی را مجاز می‌داند (داده، اندیکاتور، هشدار، نشست همزمان). این پروژه وابسته به تریدینگ‌ویو نیست و قوانین آن‌ها را دور نمی‌زند.

**چند حساب می‌توانم داشته باشم؟**
تا هشت پروفایل مستقل؛ هر پروفایل جداگانه وارد می‌شود و نشست و داده خودش را دارد. محدودیت‌های پلن خود تریدینگ‌ویو برای هر حساب همچنان برقرار است.

**آیا برنامه رمز من را می‌بیند؟**
نه. ورود در صفحه واقعی تریدینگ‌ویو داخل پروفایل انجام می‌شود و ترمینال رمز را نمی‌خواند یا ذخیره نمی‌کند. نشست در پوشه داده همان پروفایل در پروفایل ویندوز شما می‌ماند.

**آیا تله‌متری ارسال می‌شود؟**
خود ترمینال هیچ داده‌ای جمع نمی‌کند. صفحات تریدینگ‌ویو داخل آن مثل تریدینگ‌ویو در مرورگر رفتار می‌کنند.

**چرا هر چارت حدود ۲۵۰ مگابایت مصرف می‌کند؟**
این مصرف مربوط به موتور وب تریدینگ‌ویو برای هر چارت است، نه بدنه برنامه. بدنه ترمینال مستقل از تعداد پنل‌ها در حد چند ده مگابایت می‌ماند.

**ویندوز هشدار SmartScreen می‌دهد؛ طبیعی است؟**
ممکن است فایل اجرایی امضای دیجیتال نداشته باشد. اول SHA-256 را با `SHA256SUMS.txt` مقایسه کنید؛ اگر یکی بود، **More info → Run anyway** را بزنید. هرگز بسته‌ای که هش آن مطابقت ندارد اجرا نکنید.

**آنتی‌ویروس فایل نصب را به عنوان ویروس پاک کرده؛ چه کنم؟**
فایل نصبی self-extracting که تازه منتشر شده و هنوز در اینترنت زیاد دیده نشده، ممکن است به اشتباه توسط موتورهای اکتشافی آنتی‌ویروس علامت بخورد، در حالی که سالم است. اول صحت فایل را بررسی کنید: SHA-256 آن را با `SHA256SUMS.txt` مقایسه کنید و فقط در صورت تطابق از قرنطینه بازیابی کنید. سپس آن را همراه با فایل و هش آن به عنوان False Positive گزارش دهید — برای Microsoft Defender از [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/en-us/wdsi/filesubmission)؛ این گزارش‌ها معمولاً ظرف یکی دو روز پاک می‌شوند. اگر همچنان مسدود ماند، از نسخه Portable ZIP استفاده کنید.

**روی مک یا لینوکس اجرا می‌شود؟**
نه. ویندوز ۱۰/۱۱ نسخه ۶۴ بیتی و WebView2 لازم است.

### 💖 حمایت از پروژه

[![کمک مالی با کریپتو از طریق NOWPayments](assets/nowpayments-banner.png)](https://nowpayments.io/donation/XUtility)

اگر MultiChart برایتان وقت ذخیره می‌کند، می‌توانید با کریپتو از توسعه‌اش حمایت کنید. پرداخت‌ها توسط **NOWPayments** انجام می‌شود — بیت‌کوین، اتریوم، تتر و بیش از ۳۰۰ ارز دیگر. دکمه قلب صورتی در نوار بالای برنامه همین صفحه را باز می‌کند.

**صفحه دونیت:** [nowpayments.io/donation/XUtility](https://nowpayments.io/donation/XUtility)

### ⚠️ سلب مسئولیت

TradingView نام تجاری TradingView, Inc. است. این پروژه وابسته به تریدینگ‌ویو نیست و توسط آن تأیید یا حمایت نشده است. معامله ریسک قابل توجه دارد؛ این نرم‌افزار یک ابزار مدیریت پنجره است، نه توصیه سرمایه‌گذاری. استفاده از آن با مسئولیت خود شما و مطابق شرایط استفاده تریدینگ‌ویو است.

---

## 📜 License & Copyright

**Copyright (c) 2026 XUtility. All rights reserved.**

This software is **Proprietary**. You are authorized to download, execute, and use the binary releases of this software for personal and professional trading purposes. Decompilation, reverse engineering, redistribution, or unauthorized modification of the code is strictly prohibited. For inquiries, please refer to the [LICENSE](LICENSE) file or contact the repository maintainers.
