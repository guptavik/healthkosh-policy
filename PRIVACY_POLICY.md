# Privacy Policy

**HealthKosh**
*Last updated: December 3, 2026*

## Our Promise

HealthKosh is built on one principle: **your health data belongs to you and only you.** We do not operate servers, do not collect data, and have no way to access anything you store in the app.

---

## 1. Information We Collect

**We collect nothing.** HealthKosh does not collect, transmit, or store any personal data on external servers.

All information you enter into HealthKosh — including voice recordings, doctor visit notes, medicine lists, prescriptions, lab reports, and family member profiles — is stored exclusively on your device, encrypted with AES-256-GCM.

## 2. How Your Data Is Stored

- All data is stored **locally on your device** in an encrypted database (SQLCipher with AES-256-GCM encryption).
- File attachments (photos, documents, voice recordings) are encrypted at rest in a secure vault on your device's storage.
- Encryption keys are derived from device-level secure storage and never leave your phone.
- HealthKosh does not have a backend server. There is no account, no login, and no user identifier.

## 3. Backups

- Backups are **user-initiated only** — HealthKosh never backs up data automatically.
- When you create a backup, the encrypted backup file is saved to your own cloud storage account (Google Drive on Android, iCloud on iOS).
- The backup file is encrypted before it leaves your device. HealthKosh does not have access to your cloud storage account beyond the specific backup file.
- We cannot read, access, or recover your backups.

## 4. Data Sharing

**HealthKosh does not share your data with anyone.**

- No data is sent to our servers (we do not operate servers).
- No data is shared with third-party analytics, advertising, or tracking services.
- No data is shared with AI services or language models.
- When you use the "Share" feature to send a visit summary to a family member, the sharing is performed directly from your device using your phone's built-in sharing mechanism (e.g., WhatsApp, email). HealthKosh does not process or store the shared content on any server.

## 5. Third-Party Services

HealthKosh does not integrate any third-party SDKs for analytics, advertising, crash reporting, or user tracking.

The only external services HealthKosh interacts with are:
- **Google Drive / iCloud** — only when you explicitly initiate a backup, and only to store/retrieve your encrypted backup file.
- **Google Play Billing** — only to process in-app purchases for premium features. Purchase records are managed by Google Play, not by HealthKosh. See [Google's Privacy Policy](https://policies.google.com/privacy) for how Google handles billing data.

## 6. Permissions

HealthKosh requests the following device permissions, each used only for the stated purpose:

| Permission | Purpose |
|---|---|
| **Microphone** | Record voice notes after doctor visits. Audio is stored locally and encrypted. |
| **Camera** | Photograph prescriptions and medical reports. Photos are stored locally and encrypted. |
| **Notifications** | Send medicine reminders and follow-up appointment alerts. All notifications are generated locally on your device. |
| **Biometric (Fingerprint / Face)** | Unlock the app using biometric authentication. Biometric data is handled by your device's secure hardware and is never accessed by HealthKosh. |

No permission is used to collect or transmit data off your device.

## 7. Children's Privacy

HealthKosh does not knowingly collect any personal information from anyone, including children under the age of 13. Since HealthKosh does not collect data at all, no special provisions for children's data are necessary. The app's family profiles feature is intended for parents and guardians to manage their children's health records locally.

## 8. Data Retention and Deletion

- Since all data is stored on your device, **you have full control** over retention and deletion.
- You can delete individual visits, voice recordings, documents, medicine entries, or entire family profiles at any time from within the app.
- Uninstalling HealthKosh removes all app data from your device.
- We do not retain any copy of your data because we never receive it.

## 9. Security

- Database encryption: AES-256-GCM via SQLCipher
- File encryption: AES-256-GCM with per-file keys
- Key storage: Device-level secure storage (Android Keystore / iOS Keychain)
- Screen protection: Sensitive screens are hidden from the app switcher and screenshots
- App lock: Optional biometric or device-credential authentication

## 10. Changes to This Policy

We may update this Privacy Policy from time to time. Any changes will be reflected by updating the "Last updated" date at the top of this page. Since HealthKosh does not collect email addresses or contact information, we encourage you to review this policy periodically.

## 11. Your Rights

Since HealthKosh does not collect or process any personal data on external servers, traditional data rights (access, correction, portability, erasure) are exercised directly on your device through the app's built-in features. You are the sole controller of your data.

## 12. Contact Us

If you have questions or concerns about this Privacy Policy, please contact us at:

**Email:** healthkosh@appszee.com
**Developer:** Seleccion Consulting

---

*HealthKosh is designed, built, and operated with the belief that health data is among the most sensitive information a person has, and that no one — not even the app developer — should have access to it without your explicit consent.*
