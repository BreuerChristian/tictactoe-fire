# Drei Gewinnt (Fire-Tablet-Grundgerüst)

Capacitor-App (Web-Spiel in Android-Hülle). Der APK wird komplett in GitHub Actions gebaut – lokal ist kein Android SDK nötig.

- Spiel: `www/index.html`
- Build: `.github/workflows/build-apk.yml` → Release "latest" mit `drei-gewinnt.apk`
- Installation auf Fire-Tablet: Einstellungen → Sicherheit → "Apps unbekannter Herkunft" erlauben, dann im Silk-Browser den Release-Link öffnen und APK installieren.
