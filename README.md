# Arena Duell

MTG-Lebenspunkte-Zaehler fuer 2 bis 4 Spieler. Die App liegt als eigenstaendige `index.html` im Root (fuer GitHub Pages) und zusaetzlich unter `www/` fuer den Capacitor-Android-Build.

## APK bauen (GitHub Actions)

Jeder Push auf `main` startet den Workflow **Build Android APK** (oder manuell ueber den Tab **Actions** -> **Build Android APK** -> **Run workflow**).

Nach dem Build:
1. Tab **Actions** oeffnen, den laufenden/letzten Workflow anklicken
2. Unter **Artifacts** `arena-duell-debug-apk` herunterladen
3. ZIP entpacken und `app-debug.apk` auf dem Android-Geraet installieren (Installation aus unbekannten Quellen erlauben)

Das ist eine Debug-APK (unsigniert fuer den Play Store). Fuer eine Release-APK wird ein Keystore noetig.

## Lokal entwickeln

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```
