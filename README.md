# Hisab — Personal & Group Expense Manager

<p align="center">
  <img src="assets/logo.png" alt="Hisab Logo" width="96" height="96" />
</p>

<p align="center">
  <strong>Zero-sum group expense splitting, profit/loss settlement, UPI money requests, and offline-first financial tracking.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-008681?style=for-the-badge" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/Platform-Android%20%7C%20Web%20PWA-00A89D?style=for-the-badge" alt="Platform Android & Web PWA" />
  <img src="https://img.shields.io/badge/Storage-100%25%20Offline%20IndexedDB-101719?style=for-the-badge" alt="Offline IndexedDB" />
  <img src="https://img.shields.io/badge/License-Proprietary-1F262C?style=for-the-badge" alt="Proprietary License" />
</p>

<p align="center">
  <a href="https://github.com/patelkrish5125-ux/Hisaab/releases/latest">
    <img src="https://img.shields.io/badge/Download%20APK-Latest%20Release-008681?style=for-the-badge&logo=android&logoColor=white" alt="Download Latest APK" />
  </a>
</p>

---

## Overview

**Hisab** simplifies financial distribution between friends, college project teams, roommates, families, and travel groups. It handles shared expenses, project sales, refunds, sponsorships, partial settlements, and UPI money requests using exact integer-paise arithmetic so every group balances strictly to zero.

## Implemented Features

- **Exact Integer-Paise Calculation Engine**: Deterministic largest-remainder rounding, greedy debtor-to-creditor settlement minimization, and zero-sum balance verification.
- **Flexible Splitting**: Equal, selected-member, percentage, and exact custom-amount splits with live validation, plus multi-payer and multi-receiver support.
- **Expenses, Income & Profit/Loss**: Track both shared expenses and shared income (project sales, refunds, sponsorships) with automatic net cost or net profit distribution.
- **Partial & Full Settlements**: Record partial or full payments via UPI, Cash, or Bank transfer with instant remaining-balance updates.
- **Money Request System & UPI QR**: Create personalized payment requests with due dates, scannable UPI QR codes, pre-send confirmation, and status tracking (`Pending`, `Overdue`, `Paid`, `Declined`) requiring explicit payment verification.
- **Contact Management**: Add contacts manually or via the device Contact Picker (only after explicit permission), with duplicate prevention and search.
- **Onboarding & Local Security**: First-launch profile setup (name, phone, email, photo, UPI ID), personal admin dashboard, and local PBKDF2-SHA256 PIN lock/logout.
- **Offline Persistence & Exports**: Local IndexedDB storage, JSON backup/restore with schema validation, CSV export, multi-sheet Excel (`.xlsx`) export, PDF settlement reports, and WhatsApp/SMS/Web Share integration.
- **Adaptive Interface**: Pure black (`#000000`) dark mode, light mode, system theme sync, real-time liquid glass refraction with automatic lightweight fallback, collapsible desktop sidebar, analytics charts, transaction tables, and mobile bottom navigation.

## Screenshots

<p align="center">
  <img src="assets/screenshots/desktop-dashboard.png" alt="Hisab Desktop Dashboard" width="100%" />
</p>

<p align="center">
  <img src="assets/screenshots/mobile-dashboard.png" alt="Group Dashboard" width="32%" />
  <img src="assets/screenshots/mobile-settlement.png" alt="Settlement Summary" width="32%" />
  <img src="assets/screenshots/mobile-request-qr.png" alt="UPI Request QR" width="32%" />
</p>

## Installation

### Android (APK)
1. Download `Hisaab-v1.0.0.apk` from [GitHub Releases](https://github.com/patelkrish5125-ux/Hisaab/releases/latest).
2. Verify the SHA-256 checksum against the `.sha256` file attached to the release.
3. Open the APK on your Android device and allow installation from your browser/file manager if prompted.

### Web / Desktop / iOS (PWA)
1. Open the hosted Hisab web app in Chrome, Edge, or Safari.
2. **Chrome / Edge**: Click **Install Hisab** in the address bar or in **Settings -> Install application**.
3. **iPhone / iPad (Safari)**: Tap **Share** -> **Add to Home Screen**.

## Documentation & Legal

- [Release Notes (v1.0.0)](RELEASE_NOTES.md)
- [Changelog](CHANGELOG.md)
- [Privacy Policy](PRIVACY_POLICY.md)
- [Proprietary License](LICENSE)
