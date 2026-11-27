# Privacy Policy for Scanwise

**Effective Date:** November 27, 2026

**Last Updated:** November 27, 2026

At **Scanwise** ("we," "our," or "us"), your financial and personal paperwork is strictly private. Scanwise is built on an **offline-first, privacy-by-design architecture**. We do not sell, rent, trade, or monetize your personal data, nor do we display third-party advertisements.

This Privacy Policy explains how Scanwise handles information when you use our mobile and tablet application ("App").

---

### 1. Our Privacy Pledge

Your receipts, tax invoices, utility bills, contracts, and expense records are sensitive personal information. All document scanning, Optical Character Recognition (OCR), Small Language Model (SLM) data extraction, and ledger calculations are processed and stored locally on your device.

### 2. Information Processed Locally on Your Device

Scanwise requests certain device permissions only when you use the corresponding feature. Your documents and extracted metadata remain inside your device's local sandboxed storage and are never transmitted to external servers:

* **Camera & Photo Library / Files (Optional / Local Processing Only):** Used exclusively when you capture physical documents via native OS scanners (`VNDocumentCameraViewController` / ML Kit Document Scanner) or import existing PDFs and images from your Photo Library, Files app, or Share Sheet. Images and PDFs are processed locally and are never uploaded to any cloud server operated by us.
* **On-Device OCR & AI Extraction:** Text recognition, GSTIN/tax ID validation, line-item extraction, and contract summaries run strictly on-device via native Vision/ML Kit frameworks and local Small Language Models. We do not log, read, or profile your documents.
* **Microphone & Speech Recognition (Optional):** Used solely when you tap **Voice Entry** or **Voice Search** to dictate expenses or search queries using on-device speech recognition (`SFSpeechRecognizer` / Android `SpeechRecognizer`). Audio is never sent to external servers.
* **Biometrics — Face ID / Touch ID / Fingerprint (Optional):** Used to unlock the app or your **Encrypted Document Vault** via native OS authentication (`LocalAuthentication` / `BiometricPrompt`). Scanwise never accesses or stores your raw biometric data.
* **Financial & Ledger Data:** Your scanned receipts, expense categories, custom tags, signatures/stamps (stored encrypted in Keychain / Android Keystore), base currency settings, and warranty/bill reminders are stored locally on your device (or within your personal iCloud Drive / Google Drive only if you manually export a backup).

### 3. Information We Do Not Collect

* **No Account Required:** You do not need to register an account, provide your name, phone number, or email address to use Scanwise.
* **No Third-Party Ad Trackers:** Scanwise contains zero third-party advertising SDKs, behavioral trackers, or data brokers.

### 4. In-App Purchases & Subscriptions

If you choose to upgrade to **Scanwise Pro** (monthly, annual, or lifetime), transactions are processed directly by **Apple Inc.** via the App Store (StoreKit) or **Google LLC** via Google Play Billing.

* We do not have access to your credit card numbers, billing address, Apple ID, or Google account payment credentials.
* We only receive an anonymized cryptographic receipt/token from Apple or Google to verify your active subscription status on your device.

### 5. Optional AI Model Downloads & Network Requests

While Scanwise operates completely offline out of the box, optional network connections occur only when you initiate them:

* **On-Demand AI Model Downloads:** If you choose to download quantized local AI model weights inside the **AI Model Manager**, the app connects over HTTPS solely to fetch the model package and verify its SHA-256 integrity checksum, without sending any user or document data.
* **User-Controlled Backups & Exports:** If you manually export an encrypted `.scanwise` backup archive, PDF, or CSV report to iCloud Drive, Google Drive, or another app via your device’s native Share Sheet, that transfer is governed by the privacy policy of the service you choose.

### 6. Children’s Privacy

Scanwise is a general productivity and expense-tracking utility and complies with the Children’s Online Privacy Protection Act (COPPA) and international equivalents. We do not knowingly collect personal information from children under 13 (or the applicable age in your jurisdiction).

### 7. Your Rights & Data Deletion

Because all of your documents, extracted fields, and expense records are stored locally on your device, you have complete control over them:

* You can edit, export (as PDF, CSV, or ZIP), or permanently delete individual documents and expense entries inside Scanwise at any time—even if a Pro subscription expires.
* Uninstalling the Scanwise App from your device permanently deletes all locally stored app data (unless you previously saved a backup externally).

### 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect new app features or regulatory requirements. Any updates will be posted on this page with an updated revision date.

### 9. Contact Us

If you have any questions or concerns about this Privacy Policy or Scanwise's privacy practices, please contact us at:

* **Developer / Publisher:** Kasvix
* **Email:** kajal4works@gmail.com

---

Let me know if you also want a matching **Terms of Use / EULA** for **Scanwise** under **Kasvix** (`kajal4works@gmail.com`)!
