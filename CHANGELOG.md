# Changelog

All notable changes to **ADN Browser (A Different Net)** follow Ray's `MAJOR.MINOR` versioning standard.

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
