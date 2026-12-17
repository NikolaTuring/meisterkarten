# Meisterkarten BQ

Lernkarten und Prüfungsaufgaben für die Basisqualifikationen der Industriemeister (RBH, BWH, MIKP, ZIB, NTG). Läuft im Browser (auch offline als Web-App / Home-Bildschirm-App) und speichert den Lernfortschritt je Nutzername.

- **Website:** https://nikolaturing.github.io/meisterkarten/

## Online-Speicher (Firebase Firestore) einrichten

Ohne `projectId` speichert die App den Fortschritt je Nutzername lokal im Browser. Für den geräteübergreifenden Abgleich (Handy & PC mit demselben Namen):

1. Auf [console.firebase.google.com](https://console.firebase.google.com) **„Projekt hinzufügen“** wählen (z. B. `meisterkarten`, Google Analytics aus).
2. Links **„Erstellen → Firestore Database“ → „Datenbank erstellen“** → Standort **`europe-west3` (Frankfurt)** → **„Im Produktionsmodus starten“**.
3. Im Tab **„Regeln“** den Inhalt aus [`firestore.rules`](firestore.rules) einfügen und auf **„Veröffentlichen“** klicken.
4. Über das **Zahnrad → Projekteinstellungen** die **Projekt-ID** (optional auch den Web-API-Schlüssel) kopieren und in `index.html` bei `window.MK_CLOUD` eintragen:
   ```js
   window.MK_CLOUD = { projectId: "deine-projekt-id", apiKey: "" };
   ```
5. Änderung committen und nach GitHub pushen.
