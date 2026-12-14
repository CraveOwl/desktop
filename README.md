# CraveOwl for Windows, Mac and Android

CraveOwl is restaurant POS and billing software for India. The Windows and Mac app puts CraveOwl on your billing counter with receipt printers, KOT printers and the cash drawer connected automatically. Android POS is the billing counter app for tablets. A separate Android voice kiosk takes customer orders.

## Download

**[craveowl.com/download](https://craveowl.com/download)**

- Windows 10 and 11: [CraveOwl-Setup.exe](https://github.com/CraveOwl/desktop/releases/latest/download/CraveOwl-Setup.exe)
- macOS 11 or newer (Apple chip and Intel): [CraveOwl.dmg](https://github.com/CraveOwl/desktop/releases/latest/download/CraveOwl.dmg)
- Android 12 or newer tablet, voice kiosk: [CraveOwl-Kiosk.apk](https://github.com/CraveOwl/desktop/releases/download/android-kiosk/CraveOwl-Kiosk.apk) · [SHA-256 checksum](https://github.com/CraveOwl/desktop/releases/download/android-kiosk/CraveOwl-Kiosk.apk.sha256)
- Android POS billing counter (Android 8 or newer): [Download and setup](https://craveowl.com/download/#android-pos)

## Install on Windows or Mac

- **Windows:** Download and open `CraveOwl-Setup.exe`. If Windows says “Windows protected your PC,” click **More info**, then **Run anyway**.
- **Mac:** Open `CraveOwl.dmg` and drag CraveOwl into Applications. If macOS cannot check the app, open **System Settings → Privacy & Security** and click **Open Anyway** next to CraveOwl.

Open CraveOwl and sign in with the same account you use on the website. The app updates itself and asks before restarting, so it never interrupts a bill.

## Install Android POS

Download the signed APK from the [Android POS setup page](https://craveowl.com/download/#android-pos). Open CraveOwl POS, then use **Team → Devices → Billing counter** on another device to claim the pairing code. Staff can then sign in with their PIN and use **Printer settings → Find printers** to set up bill and KOT printers.

## Install the Android voice kiosk

This is a pilot build for a dedicated customer-facing tablet. It requires Android 12/API 31 or newer.

1. Download [CraveOwl-Kiosk.apk](https://github.com/CraveOwl/desktop/releases/download/android-kiosk/CraveOwl-Kiosk.apk) on the tablet.
2. Open the downloaded APK. If Android asks, allow your browser or file manager to install unknown apps, then continue the installation.
3. Open CraveOwl Kiosk, allow microphone access, and keep the tablet online during first-time voice setup. Install the English (India) offline speech-recognition pack in Android settings if it is not already installed.
4. The kiosk shows a short-lived pairing code. In CraveOwl, open **Team → Devices → Voice ordering kiosk**, enter the code, and approve the device before it expires.
5. For Hinglish replies, install Android’s offline Hindi voice: **Settings → Text-to-speech output → Google → Install voice data → Hindi**. Without it the kiosk speaks English.
6. Once paired, say **“Hey CraveOwl”** or **“Hello CraveOwl”** to start an order.

To update, download the APK again from the same link and open it; the kiosk stays paired. The link always gives the newest version.

The kiosk uses on-device speech recognition and downloads its English voice model on first launch. Full-screen lock-task behavior requires the tablet to be provisioned as a managed device by your Android administrator.

## Help

Email hello@craveowl.com with your restaurant name, tablet model, and the step where you need help.

This repository hosts the Windows and Mac installers and the Android POS and voice kiosk APKs. © CraveOwl.
