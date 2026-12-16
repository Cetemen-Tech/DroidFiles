<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="DroidFiles app icon">
</p>

<h1 align="center">DroidFiles</h1>

<p align="center">
  <b>Android file transfer for the Mac.</b><br>
  Your Android phone in the Finder sidebar, over USB or Wi-Fi.
</p>

<p align="center">
  <a href="https://droidfiles.app">Website</a> ·
  <a href="https://droidfiles.app/download/">Download</a> ·
  <a href="https://droidfiles.app/pricing/">Pricing</a> ·
  <a href="https://droidfiles.app/faq/">FAQ</a> ·
  <a href="https://droidfiles.app/troubleshooting/">Troubleshooting</a>
</p>

> [!NOTE]
> **There is no source code here.** DroidFiles is a closed-source, paid macOS app made by
> [Cetemen Tech](https://github.com/Cetemen-Tech). This repository is the public place for bug reports, feature
> requests and release notes. To get the app, use the [download page](https://droidfiles.app/download/).

https://github.com/user-attachments/assets/2b11ac4f-24d6-4776-90ab-687a243bcd32

▶ Watch the short demo on YouTube: https://youtu.be/MQURbZQMTI0

![An Android phone open in the Finder sidebar, with the DroidFiles window showing the USB connection](assets/finder.jpg)

## What it does

- **The phone appears in Finder.** DroidFiles uses Apple's File Provider system, the same one iCloud Drive and
  Dropbox use. Work with the phone's files like any other folder.
- **Drag and drop in both directions.** Create folders, rename, move and delete with the Finder actions you already
  know.
- **Files are fetched only when you open them.** Nothing is copied to your Mac until you need it. Press Space to
  preview photos, videos and documents with Quick Look.
- **Edit in place.** Open a file from the phone in any Mac app, edit it and save it back to the phone.
- **USB or Wi-Fi.** USB works in Android's File transfer (MTP) mode; USB debugging (ADB) is an optional alternative.
  On Android 11 or later, pair once with a QR code using Android's Wireless debugging, then connect without a cable.
  The Wi-Fi connection is encrypted.
- **Nothing to install on the phone.** No companion app, no Homebrew, no kernel extension, no Terminal.
- **Private.** No account, no analytics. Your files stay between your Mac and your phone.
- **Native.** Notarized by Apple, runs natively on Apple silicon and Intel Macs. The interface is available in 34
  languages.

| Wi-Fi | Copy to your Mac | Open in a Mac app |
|---|---|---|
| ![Connecting the phone over Wi-Fi](assets/wifi.jpg) | ![Copying files from the phone to the Mac in Finder](assets/copy-to-mac.jpg) | ![A file from the phone opened in a Mac app](assets/open-in-app.jpg) |

## Pricing

- **Browse Mode** is free with no time limit: browse your phone's folders and see file names, details and thumbnails.
  Use it to check that your phone connects before you buy.
- **Full Access** is a one-time purchase of **$17.99** that unlocks opening, previewing, copying and changing files.
  One license works on up to 3 Macs, with a 14-day refund. No subscription.

Details on the [pricing page](https://droidfiles.app/pricing/).

## Requirements

- **Mac:** macOS 12 or later, Apple silicon or Intel.
- **Phone:** an Android phone or tablet that offers the standard File transfer (MTP) mode. Wi-Fi needs Android 11 or
  later.

## Questions

**Is DroidFiles open source?**<br>
No. It is a closed-source, paid app. This repository holds no code; it is here for support and release notes.

**Do I need an app on my phone?**<br>
No. Over USB, DroidFiles uses Android's File transfer (MTP) mode. Over Wi-Fi, it uses Android's own Wireless
debugging.

**Do I need USB debugging?**<br>
Not for USB. Optional ADB over USB and Wi-Fi need a debugging setting turned on.

**My phone is connected, but it does not appear in Finder.**<br>
Check the USB mode on the phone: pull down the notification shade, tap the USB notification and choose
"File transfer". The [troubleshooting page](https://droidfiles.app/troubleshooting/) covers the other causes.

**What happens to files when I unplug?**<br>
The phone leaves Finder and the temporary copies are removed from your Mac. The originals stay on your phone.

More in the [FAQ](https://droidfiles.app/faq/).

## Guides

- [Android file transfer on a Mac: the options in 2026](https://droidfiles.app/android-file-transfer-mac/)
- [Android File Transfer not working on your Mac: a checklist](https://droidfiles.app/android-file-transfer-not-working/)
- [How to connect an Android phone to a Mac without a cable](https://droidfiles.app/connect-android-to-mac-wireless/)
- [How to transfer photos from an Android phone to a Mac](https://droidfiles.app/transfer-photos-android-to-mac/)

## Support

- **Found a bug or want a feature?** [Open an issue](../../issues/new/choose). Please include your DroidFiles
  version (shown in About DroidFiles), macOS version, phone model, Android version and whether you use USB or Wi-Fi.
- **Licenses, purchases and refunds:** email [support@droidfiles.app](mailto:support@droidfiles.app).
  Never post license keys, order numbers or personal files in a public issue.

---

© 2026 Cetemen Tech. All rights reserved.
Android is a trademark of Google LLC. Mac, macOS and Finder are trademarks of Apple Inc.
