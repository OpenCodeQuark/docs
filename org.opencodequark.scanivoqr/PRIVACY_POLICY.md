# Privacy Policy for ScanivoQR

**Effective Date:** December 9, 2026  
**Last Updated:** December 9, 2026  
**App Name:** ScanivoQR  
**Package Name:** `com.scanivoqr`  
**Developer:** [Your Name or Company Name]  

---

## 1. Introduction

Thank you for using **ScanivoQR** ("the App", "we", "our", or "us"). We respect your privacy and are committed to protecting it. This Privacy Policy explains how ScanivoQR handles information and device permissions when you use our mobile application, in accordance with Google Play Developer Program Policies.

ScanivoQR is designed as a privacy-first, offline-capable QR code and barcode scanner. **We do not require user accounts, and we do not collect, store, or transmit your personal data or scanned content to our servers.**

---

## 2. Information We Collect and How It Is Processed

### A. Data Processed On-Device Only
ScanivoQR processes data strictly on your device to provide core functionality:

- **Camera Feed:** The camera is used in real time solely to detect and decode QR codes and barcodes (such as QR, EAN-13, EAN-8, Code 128, and Code 39). Camera frames are processed in memory on your device. **No photos, videos, or camera frames are saved, recorded, or uploaded.**
- **Scan History:** Scanned code contents, detected code types (e.g., URL, email, phone number, SMS, Wi-Fi, location, plain text), and scan timestamps are stored locally on your device (up to the 500 most recent items) so you can review past scans.
- **App Preferences:** Your settings (such as theme selection, sound feedback, vibration feedback, and auto-open links preference) are stored locally on your device.
- **App Version Information:** The App reads its own local version and build number on your device to display in the Settings and About screens.

### B. Data We Do Not Collect
ScanivoQR does **not** collect, store on external servers, or sell:
- Personal identifiers (name, email address, phone number, physical address)
- Precise or approximate location data from your device GPS
- Contacts, call logs, SMS messages, or photos/media files
- Financial or payment information
- Advertising IDs, behavioral tracking data, or cross-app analytics

---

## 3. Device Permissions

ScanivoQR requests only the permissions necessary for the App to function:

| Permission | Purpose |
| :--- | :--- |
| **Camera (`android.permission.CAMERA`)** | Required to scan QR codes and barcodes and to control the device flashlight/torch in low-light environments. The camera is only active while you are actively on the scanner screen. |
| **Vibration (`android.permission.VIBRATE`)** | Used to provide optional haptic feedback when a code is successfully scanned. You can disable this at any time in **Settings**. |
| **Internet (`android.permission.INTERNET`)** | Used only when you choose to open scanned web links or map coordinates in external apps or browsers, and as required by standard Android/React Native platform components. ScanivoQR does not transmit your scan history or personal data over the internet. |

You can revoke permissions at any time through your Android device's **Settings > Apps > ScanivoQR > Permissions**.

---

## 4. Clipboard, Sharing, and External Links

- **Clipboard:** ScanivoQR writes scanned content to your device's clipboard **only** when you explicitly tap **Copy** or **Copy to Clipboard**. The App does not read your clipboard in the background.
- **Sharing:** When you tap **Share**, ScanivoQR invokes your device's native sharing menu so you can share the scanned content with apps of your choice.
- **External Actions & Links:** If you scan a QR code containing a website URL, email address, phone number, SMS link, or map coordinates and choose to open it, ScanivoQR hands off that action to your device's default browser, email client, dialer, messaging app, or Google Maps. Once you leave ScanivoQR, your interaction is governed by the privacy policy of that external website or application.

---

## 5. Third-Party Services and SDKs

ScanivoQR does **not** include third-party advertising networks, user tracking SDKs, or behavioral analytics services.

However, the App is distributed via Google Play and uses **Google ML Kit** (on-device barcode scanning) to recognize QR codes and barcodes locally on your device. While barcode image data is processed on-device, Google Play Services and Google ML Kit may collect limited, non-personal diagnostic or usage metrics as part of standard Android platform services. For more information, please review the [Google Privacy Policy](https://policies.google.com/privacy) and [Google ML Kit Terms & Privacy](https://developers.google.com/ml-kit/terms).

---

## 6. Data Storage, Security, and Retention

- **Local Storage Only:** All scan history and preferences are stored exclusively in your device's private app storage (`AsyncStorage`). Cloud backup is disabled (`allowBackup="false"`), and no data is synced to external servers.
- **Retention:** Local scan history remains on your device until you delete it or uninstall the App.
- **Security:** Because your data never leaves your device, its security relies on your device's built-in Android operating system sandboxing and screen-lock protections.

---

## 7. Your Choices and Data Deletion

You have full control over your local data at all times:

- **Delete Individual Scans:** Remove individual items from the **History** tab inside the App.
- **Clear All History:** Delete all stored scan history at once from the **History** tab.
- **Clear App Data or Uninstall:** Clearing app storage in Android settings or uninstalling **ScanivoQR** permanently removes all locally stored scan history and settings from your device.

Because we do not collect or store any user data on external servers, there is no remote account or server-side data to request deletion of. If you have questions regarding data deletion, you may still contact us using the details below.

---

## 8. Children's Privacy

ScanivoQR does not knowingly collect any personal information from children under the age of 13 (or the equivalent minimum age in your jurisdiction). Because the App operates locally on the device and collects no personal data, no personal information from children is collected, stored, or shared by us.

---

## 9. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in app functionality, legal requirements, or Google Play policies. Any updates will be posted on this page with an updated **"Last Updated"** date. Continued use of the App after changes are posted constitutes acceptance of the revised Privacy Policy.

---

## 10. Contact Us

If you have any questions, concerns, or requests regarding this Privacy Policy or ScanivoQR, please contact us at:

- **Developer:** [Your Name or Company Name]
- **Email:** [your-email@example.com]
- **Website (optional):** [https://your-website.com]
