# SiftFolio (档觅)

**A lightweight, local-first Windows visual file brain — offline OCR screenshot search, smart receipt/invoice archiver, cross-folder duplicate sweeper, and offline PDF/redaction toolbox.**

[中文说明](./README.md) · [Changelog](./CHANGELOG.md) · [Privacy & EULA](./PRIVACY_AND_EULA.md) · [License (Personal Freeware / Non-Commercial)](./LICENSE)

> **9.56 MB single portable executable (4.72 MB zip)** · **Native Rust + Tauri 2** · **Built-in Windows WinRT Offline OCR** · **Zero telemetry, zero cloud uploads by default, zero admin elevation**

---

## Screenshots (Synthetic Demo Data)

| Smart Organizer (Invoice Rename & Duplicate Flag) | A4 Reimbursement Sheet Builder (2-up / 4-up) |
|---|---|
| ![Smart Organizer demo](./docs/screenshots/01_organizer.png) | ![Reimbursement builder demo](./docs/screenshots/02_reimburse.png) |

| Instant Visual Search (Full-Text & OCR Preview) | Duplicate Sweeper (SHA-256 & Recycle Bin) |
|---|---|
| ![Instant search demo](./docs/screenshots/03_search.png) | ![Duplicate sweeper demo](./docs/screenshots/04_dedup.png) |

> Note: All screenshots use synthetic demo data created by the developer (captured from internal build `v0.3.0`; `v0.3.1` ships with all security/compliance hardening and multi-client chat folder detection, and placeholder `Pro` labels visible in the UI impose no paywall or feature locks for personal non-commercial use).

---

## Highlights (7 Local Workspaces)

1. **Smart Organizer**: Batch-scan PDF/OFD invoices, payment screenshots, work screenshots, and Office/Markdown documents locally. Auto-extracts dates, vendors, amounts, and invoice numbers; exports live-formula Excel ledgers, detects cross-month duplicate expense claims, and builds print-ready A4 2-up / 4-up reimbursement cover PDFs.
2. **Instant Visual Search & Screen Capture OCR**: Sub-millisecond bilingual SQLite FTS5 search across text inside screenshots, PDFs, OFDs, DOCX, XLSX, and PPTX. Press `Alt+Shift+X` for native Win32 offline screen capture OCR with auto-copy and auto-indexing.
3. **Local Toolbox**: Offline PDF merge, page-range extraction, single-page split, images-to-PDF, A4 invoice imposition, plus WinRT word-level PII redaction (Chinese ID with checksum validation, phone, Luhn bank card, email + manual boxes; never modifies the original image).
4. **Duplicate Sweeper & Chat Storage Cleaner**: Multi-threaded 3-stage exact SHA-256 duplicate finder (byte size → 128 KB head/tail quick hash → full SHA-256) with one-click clean to the **Windows Recycle Bin** (recoverable, never shredded) or atomic quarantine. Includes an independent local **Chat Storage Cleaner** that discovers local chat folders (WeChat v3/v4, WeCom, QQ/TIM, DingTalk, Feishu, or any custom folder) with strictly reversible quarantine.
5. **Background Sentinel**: Quietly watches selected local folders to auto-index or archive new screenshots and receipts offline. Lives in the system tray with `Alt+Shift+Space` quick-search summon.
6. **Time Machine Undo**: Every archive and quarantine batch logs original paths and SHA-256 checksums for one-click lossless rollback and byte-level integrity verification.
7. **Privacy & Engine**: Transparent local vault path (`%LOCALAPPDATA%\SiftFolio\`), protected system-directory guardrails, and an **opt-in (disabled by default)** AI assistant supporting local Ollama or BYOK HTTPS OpenAI-compatible endpoints (API keys encrypted locally with Windows DPAPI).

---

## Download & Quick Start

1. Download `SiftFolio_v0.3.1_win_x64_portable.zip` from **[Releases](../../releases/latest)**.
2. Extract to any local folder and launch **`siftfolio.exe`** (Windows 10 21H2+ / Windows 11 x64).
3. Verify download integrity with PowerShell:
   ```powershell
   Get-FileHash .\SiftFolio_v0.3.1_win_x64_portable.zip -Algorithm SHA256
   ```

> **Windows SmartScreen Note**: Because this early preview binary is unsigned, Windows SmartScreen may show a blue prompt on first launch. Click **More info → Run anyway** after verifying the SHA-256 checksum.
> - **VirusTotal Reports (`v0.3.1`, scanned 2026-12-28)**:
>   - `SiftFolio_v0.3.1_win_x64_portable.zip` (**0 / 67**): https://www.virustotal.com/gui/file/29fd4f28a94a82cad2fb2fb914f8759bac0473262d7392e2d2c4b1b91aa57254
>   - `siftfolio.exe` (**1 / 69** — only `Trapmine` heuristic ML false positive; Microsoft Defender, Kaspersky, BitDefender, ESET, CrowdStrike, Huorong, etc. all clean): https://www.virustotal.com/gui/file/8325e166c4349d326d036724a5a239827b55ccde992c64f017f857a1493d0f78

### Known Limitations
- **Windows 10/11 64-bit only** (relies on built-in WinRT OCR and WebView2).
- **Manual review recommended**: Blurry scans or low-resolution photos can cause OCR inaccuracies; always verify amounts before submitting expenses.
- **Formatting helper only**: Reimbursement PDFs do not perform official tax verification. `.ofd` invoices are parsed into the organizer table and Excel export, and automatically skipped (and excluded from cover totals) when generating A4 PDF reimbursement packs.

---

## License

This repository is a **Releases-Only distribution & feedback repository** for closed-source proprietary freeware governed by the **[SiftFolio Personal Non-Commercial Freeware License](./LICENSE)**:
- **Allowed**: Free download and personal, non-commercial use on your own Windows devices.
- **Not Allowed**: Commercial use, organizational/corporate deployment, resale, re-uploading/mirroring binaries, or reverse engineering without written permission.

Third-party open-source attributions are documented in [THIRD_PARTY_NOTICES.txt](./THIRD_PARTY_NOTICES.txt) (zero GPL/AGPL components).
