# Wichteln-Tool – Setup

Dieses Tool braucht eine Datenbank, weil GitHub Pages selbst nur statische Dateien ausliefert und sich nichts "merken" kann. Wir nutzen dafür **Firebase Firestore** – kostenlos für diese Größenordnung.

## 1. Firebase-Projekt anlegen

1. Gehe zu https://console.firebase.google.com und erstelle ein neues Projekt (Name egal, z. B. "wichteln").
2. Im Projekt links auf **Build → Firestore Database → Datenbank erstellen**.
   - Standort egal (z. B. `eur3 (europe-west)`).
   - Im Testmodus starten (wir setzen die Regeln gleich manuell, siehe Schritt 3).
3. Links auf das Zahnrad → **Projekteinstellungen** → ganz unten bei "Meine Apps" auf das `</>`-Symbol ("Web-App hinzufügen"). Einen beliebigen Namen vergeben, **kein** Firebase Hosting aktivieren.
4. Du bekommst einen Code-Block mit `firebaseConfig = { apiKey: "...", ... }`. Diese Werte kopierst du in `index.html` (ganz oben im `<script type="module">`-Block, Abschnitt "HIER DEINE FIREBASE-KONFIGURATION EINTRAGEN").

## 2. Firestore-Regeln setzen

In der Firebase-Konsole: **Firestore Database → Regeln**, dort den bestehenden Inhalt ersetzen durch:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /rounds/{roundId} {
      allow read, write: if true;
    }
    match /admin/{docId} {
      allow read, write: if true;
    }
  }
}
```

**Wichtig:** Das macht die Datenbank für jeden offen, der die Projekt-Konfiguration kennt (die sowieso im öffentlichen HTML-Code steht – das ist bei client-seitigen Firebase-Apps normal). Für ein privates Wichtel-Tool unter Freunden/Familie ist das ein akzeptabler Kompromiss. Nutze dieses Firebase-Projekt **nicht** für andere, sensiblere Daten.

Auf **Veröffentlichen** klicken.

## 3. Auf GitHub hochladen

1. Neues Repository auf GitHub erstellen (z. B. `wichteln`).
2. `index.html` (mit deiner eingetragenen Firebase-Config) in das Repo hochladen.
3. Unter **Settings → Pages**:
   - Source: "Deploy from a branch"
   - Branch: `main`, Ordner `/ (root)`
   - Speichern.
4. Nach ein bis zwei Minuten ist die Seite unter `https://DEIN-GITHUB-NAME.github.io/wichteln/` erreichbar.

## 4. Benutzung

- **Admin:** Beim ersten Öffnen ein beliebiges Passwort vergeben (wird gehasht in der Datenbank gespeichert) → damit Runden mit Namenslisten anlegen. Das Tool ist dauerhaft wiederverwendbar, beliebig viele Runden.
- **Teilnehmer:** Link teilen, Runde wählen, eigenen Namen wählen, angeben ob schon ein Geschenk vorhanden ist (und für wen). Sobald alle geantwortet haben, wird automatisch neu verlost (nur unter denen ohne Geschenk, nur mit noch "freien" Namen), und jeder sieht danach nur sein eigenes Ergebnis.

## Hinweis zur Anonymität

Wie beim ursprünglichen Zettel-Verfahren beruht die Geheimhaltung auf gegenseitigem Vertrauen: Die Zuordnung wird nirgendwo als fertige Liste gespeichert oder angezeigt – jeder Browser berechnet beim Abrufen nur das eigene Ergebnis. Wer aber technisch versiert genug ist, die Datenbank direkt über die Firebase-Konsole oder Entwicklertools auszulesen, könnte sich theoretisch alle Zuordnungen selbst ausrechnen. Für den normalen Gebrauch sieht aber niemand die Zuordnung von anderen.
