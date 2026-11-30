# Golf 5 Dashboard — proiect APK

Acest proiect împachetează interfața HTML existentă într-o aplicație Android cu Capacitor.
Nu este necesar Android Studio instalat pe calculator pentru fluxul de compilare din GitHub Actions.

## Ce conține
- `www/index.html` — dashboard-ul HTML original, adaptat pentru detectarea pluginului Bluetooth Serial.
- `package.json` — Capacitor și pluginul Cordova Bluetooth Serial.
- `capacitor.config.json` — numele și identificatorul aplicației.
- `.github/workflows/build-apk.yml` — compilare APK în GitHub Actions.

## Cum obții APK-ul fără Android Studio
1. Creează un repository nou pe GitHub.
2. Încarcă în repository toate fișierele și directoarele din acest proiect.
3. Deschide tabul **Actions**.
4. Alege workflow-ul **Build Golf 5 Dashboard APK** și apasă **Run workflow** (sau fă push pe branch-ul `main`).
5. La final, descarcă artifact-ul `Golf5Dashboard-debug-apk`.
6. În interior găsești `app-debug.apk`, pe care îl poți transfera și instala pe navigație.

## Important despre ELM327
Proiectul include pluginul `cordova-plugin-bluetooth-serial`, potrivit pentru adaptoare Bluetooth Classic SPP în multe configurații Android. Compatibilitatea exactă trebuie testată pe navigația ta și cu adaptorul ELM327. Unele versiuni Android cer permisiuni Bluetooth suplimentare, iar pluginul vechi poate necesita actualizare pentru Android 12+.

Până validăm conectarea fizică, dashboard-ul poate afișa modul demo. Nu considera valorile demo drept date reale ale mașinii.

## Cerințe pentru navigație
- Android cu posibilitatea de a instala APK-uri.
- Arhitectură Android compatibilă cu APK-ul generat.
- Bluetooth funcțional și permisiuni acordate.
