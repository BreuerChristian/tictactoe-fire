# Drei Gewinnt (Fire-Tablet-App)

Einfaches Tic-Tac-Toe für zwei Spieler. Technik: Capacitor 8 (Web-Spiel in `www/index.html` in einer Android-Hülle). Der APK wird komplett in GitHub Actions gebaut, lokal ist kein Android SDK nötig.

## Ablauf (Vorlage für weitere Apps)

1. **Bauen:** Push auf `main` startet `.github/workflows/build-apk.yml`. Der Workflow erzeugt den Android-Teil (`cap add android`), setzt `versionCode` auf die Build-Nummer, baut `assembleRelease`, signiert mit `apksigner` und veröffentlicht `drei-gewinnt.apk` im GitHub-Release `latest`.
2. **Signieren:** Pro App ein eigener Schlüssel (PKCS12, Alias `dreigewinnt`). In GitHub als Secrets `KEYSTORE_B64` (base64) und `KEYSTORE_PASSWORD`. Die Schlüsseldatei gehört nie ins Repo und braucht ein Backup, sonst sind keine Updates möglich.
3. **Direkt installieren (Tablet):** Einstellungen → Sicherheit → "Apps unbekannter Herkunft" erlauben, dann im Silk-Browser `https://github.com/BreuerChristian/tictactoe-fire/releases/download/latest/drei-gewinnt.apk` öffnen.
4. **Amazon Appstore:** Entwicklerkonto bei developer.amazon.com (kostenlos, Ausweisprüfung). In der Console App anlegen, signierten APK hochladen, Store-Texte, Icons (512 und 114 px) und mindestens 3 Screenshots (z. B. 1280x800) für jede gewählte Sprache eintragen, Preis und Länder wählen, Altersfragebogen und Datenschutz beantworten, Export-Compliance bestätigen, einreichen. Prüfung dauert meist einige Tage.

## Geräte

- Läuft ab Android 7 (minSdk 24 durch Capacitor 8). Fire-Tablets von 2017 und älter (Fire OS 5) sind damit ausgeschlossen.
- Alexa-Tablet und Amazon Kids Tablet 8/11/12 Pro erlauben nur Apps aus dem Kids+-Programm.
- Fire TV: nicht freigegeben, das Spiel ist nur für Touch gebaut.

## Für Fire TV in Zukunft

Fernbedienung (D-Pad) mit sichtbarem Fokus bedienbar machen, TV-Assets (Banner, Screenshots 1920x1080) erstellen, in der Console Fire TV als Gerätegruppe auswählen und im Manifest Leanback-Unterstützung deklarieren.
