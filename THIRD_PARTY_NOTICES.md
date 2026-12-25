# ADN Browser — Third-Party Notices

ADN Browser incorporates or links against the following open-source software and platform SDKs:

| Component | License | Author / Project | Role in ADN Browser |
|---|---|---|---|
| `adblock` (`adblock-rust`) | MPL-2.0 | Brave Software | Native network-level & cosmetic ad/tracker blocking |
| `tao` | Apache-2.0 | Tauri Programme / Commons Conservancy | Cross-platform native windowing & event loop |
| `webview2-com` | MIT | Microsoft / Tauri | Rust COM bindings for Microsoft Edge WebView2 |
| `windows` / `windows-core` | MIT OR Apache-2.0 | Microsoft Corporation | Win32 APIs (DPAPI, DWM, Process Metrics, Registry, Shell) |
| Microsoft Edge WebView2 Loader | Microsoft Software License | Microsoft Corporation | Evergreen WebView2 runtime loader (`WebView2Loader.dll`) |
| `serde` / `serde_json` | MIT OR Apache-2.0 | Serde Contributors | Serialization and JSON persistence |
| `ureq` + `rustls` | MIT OR Apache-2.0 | ureq / rustls Contributors | Pure-Rust HTTPS client for filter lists & update checks |
| `rust-embed` | MIT | pyros2097 | Compiles `ui-dist/` directly into the binary |
| `uuid`, `url`, `base64`, `chrono`, `directories`, `mime_guess` | MIT / Apache-2.0 | Rust Ecosystem | Core utility crates |
| `winres` | MIT | mxre | Windows icon & VERSIONINFO embedding (build-time) |
| React & React DOM | MIT | Meta Open Source | Embedded UI chrome framework |
| Zustand | MIT | pmndrs | Lightweight UI state management |
| Lucide Icons (`lucide-react`) | ISC | Lucide Contributors | Vector interface icons |
| Tailwind CSS | MIT | Tailwind Labs | Utility CSS styling (compiled at build time) |
| EasyList & EasyPrivacy | CC BY-SA 3.0 / GPLv3 | EasyList Authors | Default downloadable filter lists (not bundled inline) |
| Peter Lowe's Ad & Tracking List | CC BY 3.0 / Free | Peter Lowe | Default downloadable host filter list |

> Note: Please verify license compatibility (notably **MPL-2.0** for `adblock-rust`, which permits linking in larger works while keeping modifications to MPL-2.0 files under MPL-2.0) before distributing compiled binaries.
