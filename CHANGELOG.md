# Changelog

All notable changes to **ADN Browser (A Different Net)** follow Ray's `MAJOR.MINOR` versioning standard.

## 1.2 — Windows 10 Black Screen Fix, Study Hub & Power-User Upgrade (Rubolts Studios)

### Fixed
- **Windows 10 Black Screen Fix:** Removed aggressive forced Chromium flags (`--enable-gpu-rasterization --enable-zero-copy`) that caused black screens on Windows 10 WDDM 2.x, Intel HD, hybrid GPU, and VM drivers. Added safe `--safe-gpu` / `ADN_DISABLE_GPU=1` software-rendering fallback, live client-rect bounds sync + dark default background on the chrome WebView, and clear native error dialogs instead of silent startup failures.
- **Automatic WebView2 Detection & Installer Setup:** The Windows installer now detects Windows 10/11, checks all official Microsoft Edge WebView2 Evergreen Runtime registry locations (`HKLM` 32-bit/WOW6432Node, `HKLM` 64-bit, and `HKCU`), downloads and installs the official Microsoft bootstrapper automatically if missing, and re-verifies before completing setup.
- **Per-Tab Zoom, Translate & Backdrop Persistence:** Switching tabs no longer resets per-tab zoom levels, translation status, or live `CapturePreview` backdrops for other open tabs.
- **Settings Password Import Wiring:** Connected `setPasswords` after CSV password import in `Settings → Passwords`.

### Added
- **Study Hub (`Alt+N`):** 4-tab sidebar with **Notes** (Markdown preview & `.md`/`.txt` export), **Tasks** (checklist with progress bar), **Cards** (active-recall Flashcards deck with flip, SM-2-lite `Again` / `Good` / `Easy` scheduling, shuffle, and JSON import/export), and **Dict** (pure-Rust English dictionary lookup via `dict:lookup` with phonetics, examples, synonyms, and 1-click **+ Flashcard** saving).
- **Reader Mode 2.0:** `Dark` / `Sepia` / `Paper Light` themes, `Sans` / `Serif` / `Mono` fonts, `S` / `M` / `L` widths, offline OS **Read Aloud (TTS)** with speed control (`0.8×`–`1.5×`), and **Save as Markdown**.
- **Pure-Rust Offline QR Code Generator:** Built-in ISO/IEC 18004 QR encoder (`qr:svg`, Versions 1–14, EC Level M) generating crisp monochrome vector SVGs 100% locally with copy-link and save-SVG actions.
- **Tab Right-Click Context Menu & Group Controls:** Full context menu across horizontal and vertical tabs, including assigning/creating tab groups and workspace moves.
- **Site Info & Security Popover:** Click the lock/warning icon in the address bar for HTTPS status and quick toggles (ADN Shield, Mute, Force Dark, Translate, QR Code, Print, Save PDF, Copy URL, Clear Data).
- **Upgraded Focus & Study Mode:** Pomodoro presets (`15m Sprint`, `25 / 5`, `50 / 10`, `90m Exam`), focus/break cycle, daily completed-session counter, study goal, quick distraction blocklist chips, and offline Web Audio ambient soundscapes (`Brown`, `Pink`, `Rain`).
- **Omnibox Live Unit Converter & Search Engine Switcher:** Instant conversions (`10 km to mi`, `25 c to f`, `1 gb to mb`) in the address bar and inline 1-click engine switcher on the New Tab page.
- **Password Vault, Dev Toolbox 2.0 & History Upgrades:** Password generator & search, Minify JSON / SHA-256 / JWT Decode / URL Enc-Dec, History date filters (`All` / `Today` / `7 days`) with Copy/Delete, Keyboard Shortcuts cheat sheet (`Ctrl+/`), `Ctrl+D`, `Ctrl+P`, CSV password import, and JSON backup restore.

## 1.1 — Live Backdrops, Page Translate & Polish (Rubolts Studios)

### Fixed
- **Blank/Black Screen Behind Menus & Popups:** Added live in-memory WebView2 `CapturePreview` JPEG backdrop snapshots so webpages remain crisply visible behind the Overflow Menu, Extensions menu, Shield popup, Profile menu, Translate popover, Command Palette, and password/permission prompts.
- **Extensions Toolbar Popup Z-Order:** Moved `extMenuOpen` into global state so the Extensions popover renders cleanly above active websites.
- **Shield Popup Positioning:** Replaced hardcoded margin offset with responsive fixed anchoring under the toolbar Shield icon.

### Added
- **Opera GX-Style Page Translate:** Built-in in-place webpage translation (`Languages` button in the address bar + Overflow Menu) supporting 14 languages with instant **Show Original** restore, live translation counts, and full translated view fallback.
- **Per-Tab Zoom Controls & Shortcuts:** Inline `- 100% +` zoom bar inside Overflow Menu, `Ctrl+=` / `Ctrl+-` / `Ctrl+0`, **Copy Page Link**, and `Escape` to dismiss all open popovers.

## 1.0 — Public Release (Rubolts Studios)

### Added
- Fresh, colorful **Cobalt** default theme with multi-tone aurora New Tab page, colored Workspaces, rich Light & Dark modes, and customizable accent themes.
- Vibrant new **ADN Browser** icon and visual identity across the browser, taskbar, installer, and documentation.
- **ADN Shield** ad and tracker protection with automatic filter list updates, custom filter lists, custom rules, per-site exceptions, top blocked domains breakdown, and live privacy counters.
- **Automatic HTTPS Upgrade** and **Global Privacy Control (GPC / DNT)** enabled by default.
- **Smart Omnibox** with `!bang` quick searches (`!yt`, `!gh`, `!w`, `!r`, `!mdn`, `!ddg`, `!g`, `!npm`, `!rs`), real-time suggestions, and **Find in Page** (`Ctrl+F`).
- **Reading List**, **Tab Collections**, **Reopen Closed Tab** (`Ctrl+Shift+T`), **Mute All Tabs**, and **Close Duplicate Tabs**.
- **Horizontal & Vertical Tabs**, collapsible colored **Tab Groups**, **Split View**, **Quick Launch Dock**, and real website favicons across tabs and shortcuts.
- **Memory Guardian** with live RAM sparkline, **Turbo Clean**, **Eco Mode**, and automatic **Tab Sleeping** protecting active media, downloads, pinned tabs, and unsaved forms.
- Built-in **Developer Toolbox** with JSON Formatter, Base64 encoder/decoder, and Color Picker.
- **Encrypted Password Vault** with Auto-Login autofill, **One-Click Clear Browsing Data**, isolated local **Multi-Profile** manager, and persistent per-site **Permissions**.
- **Focus Mode**, **Reader Mode**, **Video PiP & Media Controls**, **Force Dark Mode**, **Save as PDF**, **Screenshot Capture**, **Offline Arcade** (including Reaction Test), and **ADN Hub**.
- **Import & Export**: Bookmark import from major browsers, HTML bookmark export, and full JSON profile backup.
- **Portable Mode** and Windows x64 installer with clean uninstall.
