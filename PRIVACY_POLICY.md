# Privacy Policy — Hisab

**Effective Date:** December 26, 2026

Hisab is an offline-first personal and group expense management application. Your financial and personal data stays on your device.

## 1. Data Stored Locally on Your Device
All data created in Hisab is stored locally in your browser or device WebView storage (IndexedDB and `localStorage`), including:
- Profile information you enter (full name, mobile number, email, profile photo, optional UPI ID).
- Local security PIN (stored only as a salted PBKDF2-SHA256 cryptographic hash, never in plaintext).
- Groups, members, expenses, shared income, settlement records, contacts, money requests, and appearance preferences.

## 2. No Backend Servers or Automatic Uploads
- Hisab does **not** require account registration and does **not** transmit your expenses, balances, or profile data to any remote server.
- **Contacts:** Device contacts are accessed only when you explicitly tap **Import from device** and confirm the permission prompt. Only the contacts you select are saved locally; your contact book is never uploaded automatically.

## 3. Sharing, UPI Links & Exports
- Sharing settlement summaries or money requests via WhatsApp, SMS, or your device share sheet occurs only when you explicitly initiate the action.
- UPI links (`upi://pay?...`) and QR codes encode your entered payee UPI ID, name, amount, and note so the recipient's UPI app can pre-fill a transfer. Hisab does not process or intercept payments.
- JSON backups, CSV files, Excel workbooks (`.xlsx`), and PDF reports are generated locally on your device.

## 4. Data Control & Deletion
You can export, back up, restore, or permanently delete all locally stored data at any time from **Settings -> Reset data**.
