# Changelog

All notable changes to **Hisab** are documented in this file.

## [1.0.0] - 2026-12-26

### Added
- **Financial Calculation Engine**: Integer-paise ledger arithmetic with deterministic largest-remainder rounding, equal/selected/percentage/custom splits, multi-payer/receiver support, profit/loss distribution, and greedy settlement simplification.
- **13 Core Application Screens**: Home, Create Group (8 categories, 8 currencies), Add Members, Group Dashboard, Member Details, Add Expense, Add Income, Split Options, Custom Split, Settlement (partial & full payments), Payment Confirmation, History (search, date/group filters, edit/delete), and Settings.
- **Responsive Desktop & Mobile Layouts**: Collapsible desktop sidebar, full-width analytics charts, responsive transaction table, and mobile floating bottom navigation.
- **Pure Black & Light Themes**: Pure black (`#000000`) dark theme, `#F5FAFD` light theme, system sync, `localStorage` persistence, and animated Sun/Moon switch.
- **Liquid Glass Refraction**: Shared GPU-accelerated WebGL2/SVG displacement and Fresnel highlight layer with automatic lightweight CSS fallback.
- **Onboarding & Admin Profile**: First-launch setup, profile photo upload, UPI ID configuration, and local PBKDF2-SHA256 PIN lock/logout.
- **Contact Management & Money Requests**: Explicit-permission device Contact Picker, manual entry, UPI deep links, scannable SVG QR codes, WhatsApp/SMS/Web Share, and verified request status tracking.
- **Offline Storage & Exports**: IndexedDB persistence, schema-validated JSON backup/restore, CSV, Excel (`.xlsx`), and PDF settlement report exports.
