<p align="center">
  <img src="assets/sphera-logo.png" alt="SPHERA" width="140">
</p>

<h1 align="center">SPHERA</h1>

<p align="center">
  <b>Official Android releases</b><br>
  Google Play accounts, gaming accounts, prices and statistics in one place.
</p>

<p align="center">
  <a href="https://github.com/mesbahisalmaneai-pixel/sphera-releases/releases">Download</a> ·
  <a href="PRIVACY.md">Privacy policy</a> ·
  <a href="mailto:sphera.support.official@gmail.com">Support</a>
</p>

---

> **Status:** no public release yet. The first official version will appear on the
> [Releases](https://github.com/mesbahisalmaneai-pixel/sphera-releases/releases) page.

This repository is the **only official source** of the SPHERA app (APK files). It contains the
release files and this documentation only; the application's source code is not published here.
Do not install SPHERA from any other site, store or message.

## About the app

| | |
|---|---|
| Application | SPHERA |
| Package name | `com.salmane.sphera` |
| Android | 7.0 or newer |
| Languages | English, Français, العربية (right-to-left) |
| Works offline | Yes. Cloud sync between your phones is optional. |
| Price | Free, no ads, no tracking |
| Distribution | Signed APK, outside Google Play |

Features: Google Play and gaming account inventory, prices and profit statistics, sales tracking,
tournaments, insights and reminders, App Lock (PIN and fingerprint), backup files, optional SPHERA
cloud account with sync, and built-in secure updates.

## Install

1. On your Android phone, open the latest release on the
   [Releases](https://github.com/mesbahisalmaneai-pixel/sphera-releases/releases) page and download
   `sphera-x.y.z.apk`.
2. Optional but recommended: check the file's **SHA-256** against the one printed in the release
   notes (see [Check that a file is authentic](#check-that-a-file-is-authentic)).
3. Open the downloaded file. Android asks you to allow your browser (or file manager) to
   **Install unknown apps**. Allow it for that app only.
4. Tap **Install**. Google Play Protect may warn that the app comes from an unknown developer: this
   is normal for apps installed outside Google Play.
5. Open SPHERA and create your account.

## Updates

- SPHERA checks for updates by itself: **Settings > About > Check for updates**.
- It downloads updates **only from this repository**. Before installing, it checks the file's
  size, SHA-256, package name and signing certificate. Android then asks you to confirm.
- You can also download a newer APK here and install it over the app.
- Your data, settings and accounts are kept.
- **Do not uninstall SPHERA to update.** Uninstalling deletes the data stored on the phone. Make a
  backup first (Settings > Backup) if you ever need to uninstall.

## Check that a file is authentic

Every official SPHERA APK is signed with the same certificate:

```
SHA-256: 85:06:54:25:E7:6F:27:65:18:66:4C:5F:D6:8B:A4:C9:CC:80:AF:B3:82:AF:D4:03:3C:EA:08:2C:00:CA:9F:BE
```

- **File checksum** (compare with the release notes):
  - Windows (PowerShell): `Get-FileHash -Algorithm SHA256 sphera-x.y.z.apk`
  - macOS / Linux: `shasum -a 256 sphera-x.y.z.apk`
- **Signing certificate** (Android SDK build-tools):
  `apksigner verify --print-certs sphera-x.y.z.apk`. The `certificate SHA-256 digest` must match
  the value above.

If anything does not match, do not install the file, and tell us.

## Privacy

SPHERA works offline. Your data stays on your phone unless you choose the optional cloud account.
The assistant (Intelligence) runs entirely on your phone and uses no external AI service. No ads, no analytics, no tracking, and your data is never sold. The
full policy, in English, French and Arabic: **[PRIVACY.md](PRIVACY.md)**. It is also in the app:
Settings > About > Privacy policy.

## Support

**sphera.support.official@gmail.com**

Please include the version shown in Settings > About and your phone model. **Never send your
passwords, PIN or backup files.**

---

## Français

**SPHERA** : comptes Google Play, comptes de jeu, prix et statistiques au même endroit. Ce dépôt
est la **seule source officielle** de l'application.

- **Installer :** téléchargez `sphera-x.y.z.apk` depuis la page
  [Releases](https://github.com/mesbahisalmaneai-pixel/sphera-releases/releases), ouvrez-le, autorisez
  « Installer des applis inconnues » pour votre navigateur, puis touchez **Installer**.
- **Mises à jour :** Réglages > À propos > Rechercher des mises à jour. Vos données sont conservées.
  Ne désinstallez pas l'application pour la mettre à jour.
- **Confidentialité :** [PRIVACY.md](PRIVACY.md#politique-de-confidentialité-de-sphera)
- **Assistance :** sphera.support.official@gmail.com

<div dir="rtl">

## العربية

**SPHERA**: حسابات Google Play وحسابات الألعاب والأسعار والإحصائيات في مكان واحد. هذا المستودع هو
**المصدر الرسمي الوحيد** للتطبيق.

- **التثبيت:** نزّل الملف `sphera-x.y.z.apk` من صفحة
  [Releases](https://github.com/mesbahisalmaneai-pixel/sphera-releases/releases)، ثم افتحه، واسمح
  لمتصفحك بـ«تثبيت التطبيقات غير المعروفة»، ثم اضغط **تثبيت**.
- **التحديثات:** الإعدادات > حول > البحث عن تحديثات. تبقى بياناتك محفوظة. لا تُلغِ تثبيت التطبيق
  لتحديثه.
- **الخصوصية:** [PRIVACY.md](PRIVACY.md#arabic)
- **الدعم:** sphera.support.official@gmail.com

</div>

---

<p align="center"><sub>© 2026 SPHERA. All rights reserved.</sub></p>
