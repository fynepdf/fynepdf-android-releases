<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fynepdf/.github/main/profile/assets/fynepdf-logo-dark.svg">
  <img src="https://raw.githubusercontent.com/fynepdf/.github/main/profile/assets/fynepdf-logo.svg" alt="FynePDF" width="160" height="36">
</picture>

# FynePDF for Android (Official APK Releases)

Official **Play-signed universal APK** releases, SHA-256 checksums, and release notes for **FynePDF: PDF Editor & Scanner** (`com.fynepdf.app`) on Android phones, tablets, and foldables.

> **Note:** This repository distributes official signed binaries, checksums, and issue tracking for the Android app. It does not contain the app's source code. FynePDF's open-source PDF libraries (`fynepdf-pdfa`, `fynepdf-grayscale`, `fynepdf-mcp`, `fynepdf-sdk`) live under [github.com/fynepdf](https://github.com/fynepdf).

## Download

- **Google Play Store (recommended, ~26 MB install):** [Get FynePDF on Google Play](https://play.google.com/store/apps/details?id=com.fynepdf.app)
- **GitHub Releases (recommended for Obtainium & direct APK):** [Download the latest APK](https://github.com/fynepdf/fynepdf-android-releases/releases/latest)
- **Official Android download page:** [fynepdf.com/download/android](https://fynepdf.com/download/android)
- **Direct CDN mirror (v1.0.0):** [`FynePDF-1.0.0.apk`](https://downloads.fynepdf.com/android/FynePDF-1.0.0.apk)

Every APK published here is the exact **Google Play-signed universal APK** (`arm64-v8a`, `armeabi-v7a`, `x86_64`) with no Play Integrity locks. Installs from GitHub Releases or `fynepdf.com/download/android` support Google Sign-In, verified `fynepdf.com/scan` App Links, and seamless future updates through Obtainium, Google Play, or Aurora Store with zero signature conflicts.

## Auto-update with Obtainium

If you run GrapheneOS, LineageOS, CalyxOS, /e/OS, or prefer direct APK updates without an app store:

1. Open [Obtainium](https://obtainium.imranr.dev/) and tap **Add App**.
2. Paste this repository URL:
   ```text
   https://github.com/fynepdf/fynepdf-android-releases
   ```
3. Leave the defaults (Obtainium detects GitHub Releases and matches `FynePDF-*.apk` automatically) and tap **Add**.

## What's in FynePDF for Android

All **47 on-device PDF tools** are unlocked with no ads, no paywalls, and no watermarks:

- **Document scanner & Send to computer:** Scan up to 100 pages into a clean PDF with automatic edge detection, convert phone photos to PDF in a tap, or scan the QR code on [fynepdf.com](https://fynepdf.com) to send a scanned PDF straight to your computer.
- **Edit, annotate & sign:** Edit PDF text directly on the page, move or insert images, fill forms, sign by drawing, typing, or photographing your signature, highlight, add sticky notes and shapes, and permanently redact sensitive text.
- **On-device OCR in 30+ languages:** Extract text from scanned pages or build searchable PDFs locally using Google ML Kit (Latin, Devanagari, Chinese, Japanese, Korean) and Tesseract 5 (24 additional scripts, including Arabic, Cyrillic, Greek, Hebrew, Thai, and Indic scripts).
- **47 on-device PDF tools:** Merge, split, reorder, rotate, extract and delete pages, resize, N-up, booklet layout, find duplicates, crop margins, page numbers, Bates numbering, bookmarks, attachments, watermarks, metadata editor, password protect, unlock, permanent redact, flatten, compress, grayscale, repair, PDF/A (1b, 2b, 3b), compare, inspect, extract images, and convert to/from Word (DOCX), Excel (XLSX), PowerPoint (PPTX), EPUB, Markdown, LaTeX, images, plain text, and URLs.
- **Reader for phones, tablets & foldables:** Scroll, swipe, Focus mode, two-page book spreads on tablets and foldables, paper/sepia/night page colors, light and dark themes, full-text search, Read Aloud (device TTS), and stylus writing while your finger scrolls.
- **Optional 250 MB FynePDF Library:** One free FynePDF account (sign in with Google or a 6-digit email code) connects an optional 250 MB encrypted Library across Android, [fynepdf.com](https://fynepdf.com), and the FynePDF desktop app for Windows and Linux. Nothing uploads or syncs automatically.
- **13 UI languages (with RTL support):** English, Arabic (RTL), Chinese, French, German, Hindi, Indonesian, Japanese, Nepali, Persian (RTL), Portuguese, Russian, and Spanish.

## GrapheneOS, Huawei, LineageOS & de-Googled Android

The universal APK installs directly on Android 7.0+ devices, including GrapheneOS, Huawei (HarmonyOS and EMUI), LineageOS, CalyxOS, /e/OS, and Amazon Fire tablets (Fire OS 7+):

- **With Sandboxed Google Play (GrapheneOS) or standard Android:** Every feature works, including Google Sign-In, the ML Kit camera scanner, in-app QR scanner, and all 30+ OCR languages.
- **Completely de-Googled (no Google Play Services):** All 47 on-device PDF tools, reader, markup, signing, Photos to PDF, Read Aloud, Print, 24 Tesseract OCR languages, Library sync, and 6-digit email code sign-in work normally. Only Continue with Google, the ML Kit document scanner, the in-app QR scanner, and 5 ML Kit OCR scripts use Play Services (you can use email sign-in, Photos to PDF, and your stock camera app for QR links instead).

## Verify your download

### 1. File integrity (SHA-256)

Every release includes a `.sha256` checksum file alongside the APK. Verify it before installing:

```bash
sha256sum -c FynePDF-1.0.0.apk.sha256
```

### 2. APK signing certificate

Verify the APK signature with Android's `apksigner`:

```bash
apksigner verify --print-certs FynePDF-1.0.0.apk
```

Expected Google Play App Signing certificate SHA-256 fingerprints for `com.fynepdf.app`:

| Certificate | SHA-256 Fingerprint |
| --- | --- |
| Android 7 to 16 (Legacy, Signer #1 on universal APK) | `BD:02:C6:E7:A3:34:4B:B0:F4:38:B7:40:FD:55:42:B6:5E:8D:D1:D8:5A:30:A1:3B:94:BE:81:1A:27:5E:92:07` |
| Quantum-ready (Classical) | `13:28:05:B7:CB:6E:2B:91:6A:91:29:43:EB:6E:9B:E3:07:32:4B:63:69:51:1E:EB:E6:58:B2:DB:9B:86:EF:CE` |
| Quantum-ready (Post-quantum) | `44:EB:C6:33:FC:19:87:AB:10:73:1D:95:CD:77:F7:A1:0D:58:80:20:B9:8F:BE:C3:05:CF:08:A2:F9:72:0E:A7` |

These fingerprints match [`https://fynepdf.com/.well-known/assetlinks.json`](https://fynepdf.com/.well-known/assetlinks.json) and [fynepdf.com/download/android](https://fynepdf.com/download/android).

## Requirements & links

- **Android version:** Android 7.0 (API 24) or higher (`targetSdk 36`)
- **Architectures:** Universal (`arm64-v8a`, `armeabi-v7a`, `x86_64`)
- **Package ID:** `com.fynepdf.app`
- **Privacy Policy:** [fynepdf.com/app/privacy](https://fynepdf.com/app/privacy)
- **Terms & Legal:** [fynepdf.com/legal](https://fynepdf.com/legal)
- **Bug reports & feedback:** [Open an issue](https://github.com/fynepdf/fynepdf-android-releases/issues)
- **Security reports:** Please report privately per our [security policy](https://github.com/fynepdf/.github/blob/main/SECURITY.md)
- **Support:** [support@fynepdf.com](mailto:support@fynepdf.com)

[Website](https://fynepdf.com) · [Google Play](https://play.google.com/store/apps/details?id=com.fynepdf.app) · [Download Hub](https://fynepdf.com/download) · [X](https://x.com/fynepdf) · [LinkedIn](https://www.linkedin.com/company/fynepdf) · [Reddit](https://www.reddit.com/r/fynepdf/)

<sub>Made in Bharatpur, Nepal.</sub>
