# 💍 Unsere Hochzeit – Anleitung (nur GitHub, komplett kostenlos)

Eine private Hochzeits-Planer-App für euch zwei. Sie läuft im Handy-Browser und lässt sich
wie eine normale App auf den Startbildschirm legen (iPhone **und** Android). Kein App Store, keine Kosten.

**Schon drin:** 42 Aufgaben nach Zeitraum, 12 Budget-Kategorien mit Standard-Verteilung,
Tagesablauf-Entwurf, Gästeliste (nur zur Planung), Dienstleister, Fotos & Dokumente scannen,
PIN-Sperre, Backup. Funktioniert auch offline.

**Ihr braucht nur ein einziges kostenloses GitHub-Konto** (für dich). Deine Partnerin braucht kein Konto.

---

## Wer kann was sehen? 🔒

| Was | Wo | Wer kommt ran |
|---|---|---|
| Die App selbst (leeres Programm, keine Daten) | öffentliches Repository `hochzeit` → GitHub Pages | jede:r, der die Adresse kennt – sieht aber nur eine **leere** App |
| Eure Planung, Budget, Gäste, Fotos | **privates** Repository `hochzeit-daten` | **nur ihr zwei** (über euren geheimen Zugangsschlüssel) |
| Die App auf eurem Handy öffnen | euer Handy | nur mit eurer **PIN** (wenn eingerichtet) |

Fremde können also keine eurer Daten sehen oder ändern. Gebt den Zugangsschlüssel an niemanden außer deiner Partnerin weiter.

---

## 📱 Alles nur mit dem Handy einrichten

Das geht – ein PC ist nicht nötig. Drei Tipps dafür:

1. **ZIP aufs Handy holen und entpacken**
   - Die Datei `hochzeits-app.zip` aufs Handy laden (z. B. aus dem Chat herunterladen oder dir per Mail schicken).
   - **iPhone:** In der App **Dateien** die ZIP antippen → es entsteht ein Ordner mit den 7 Dateien.
   - **Android:** In **Dateien / Eigene Dateien** die ZIP antippen → **Entpacken**.
2. **GitHub im Browser nutzen, nicht in der GitHub-App** (die App kann keine Dateien hochladen und keine Schlüssel erstellen).
   Am besten die **Desktop-Ansicht** einschalten, dann sieht alles aus wie in dieser Anleitung:
   - **iPhone (Safari):** links in der Adressleiste auf **„aA“** bzw. das Symbol tippen → **„Desktop-Website anfordern“**.
   - **Android (Chrome):** Menü **⋮** → Haken bei **„Desktop-Website“**.
3. **Beim Hochladen (Schritt 2)** auf **„choose your files“** tippen und im entpackten Ordner **alle 7 Dateien markieren** (auf dem iPhone „Auswählen“ oben rechts).
   Falls nicht alle auf einmal gehen: einfach mehrmals hochladen – jeweils mit **Commit changes** bestätigen.

Den Zugangsschlüssel (Schritt 4) kannst du direkt kopieren und in der Hochzeits-App einfügen.

## Schritt 1 – GitHub-Konto anlegen
https://github.com/signup → kostenloses Konto („Free“). Keine Kreditkarte nötig.

## Schritt 2 – App veröffentlichen (GitHub Pages)
1. Oben rechts **+ → New repository**. Name: `hochzeit`, **Public** (für die kostenlose Seite nötig – enthält keine Daten), **Create repository**.
2. Auf der neuen Seite: **uploading an existing file** anklicken und **alle Dateien aus dem Ordner `hochzeits-app`** auswählen bzw. hineinziehen (7 Dateien, keine Unterordner) → **Commit changes**.
3. **Settings → Pages** → bei „Branch“ `main` und `/ (root)` wählen → **Save**.
4. Nach 1–2 Minuten steht dort deine Adresse: `https://DEIN-NAME.github.io/hochzeit/`.

## Schritt 3 – Privaten Datenspeicher anlegen
1. **+ → New repository**. Name: `hochzeit-daten`, **Private**, **Create repository**. (Bleibt leer – die App füllt es selbst.)

## Schritt 4 – Geheimen Zugangsschlüssel erstellen
1. Rechts oben aufs Profilbild → **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**.
2. Name: `Hochzeits-App`. Ablauf: so lang wie möglich (z. B. 1 Jahr bzw. bis nach der Hochzeit).
3. **Repository access → Only select repositories → `hochzeit-daten`** (nur dieses eine!).
4. **Permissions → Repository permissions → Contents → Read and write**.
5. **Generate token** → den Schlüssel (`github_pat_…`) kopieren. Er wird nur einmal angezeigt.
   Schick ihn deiner Partnerin auf sicherem Weg (z. B. persönlich oder in einer verschwindenden Nachricht).

## Schritt 5 – Auf beiden Handys installieren & verbinden
1. Adresse aus Schritt 2 im Handy öffnen.
   - **iPhone (Safari):** Teilen-Symbol → **„Zum Home-Bildschirm“**.
   - **Android (Chrome):** Menü ⋮ → **„App installieren“**.
2. App öffnen → **Mehr → Einstellungen & Sync**:
   - GitHub-Benutzername: dein Benutzername
   - Daten-Repository: `hochzeit-daten`
   - Zugangsschlüssel: den `github_pat_…`-Schlüssel
   - **Verbinden & synchronisieren**
3. Gleich darunter eine **PIN** festlegen.
4. Dasselbe auf dem Handy deiner Partnerin (gleiche drei Angaben, eigene PIN).

Ab jetzt gleicht die App automatisch ab: beim Öffnen, kurz nach jeder Änderung und per Tipp auf den Knopf oben rechts.
Ändert ihr gleichzeitig verschiedene Dinge, bleibt beides erhalten. Fotos werden mit übertragen.

---

## Häufige Fragen
- **Kostet das irgendwann etwas?** Nein. GitHub Free bleibt kostenlos; Pages und private Repositories sind enthalten. Fotos werden verkleinert, Platz reicht für viele hundert Bilder.
- **Schlüssel abgelaufen?** In GitHub einen neuen erstellen (Schritt 4) und in beiden Apps neu eintragen. Daten bleiben erhalten.
- **Handy verloren?** In GitHub den Schlüssel löschen (Fine-grained tokens → Delete) und einen neuen erstellen – dann kommt niemand mehr an die Daten.
- **Backup:** Einstellungen → „Backup speichern“ (Planungsdaten ohne Fotos). Zusätzlich liegt alles in `hochzeit-daten` auf GitHub.
- **Neue App-Version:** Dateien im Repository `hochzeit` einfach neu hochladen – eure Daten bleiben erhalten.

## Selbst weiterentwickeln
Alles steckt in `index.html` (reines HTML/CSS/JavaScript, kein Build nötig).
- Vorbefüllte Aufgaben / Budget-Kategorien: Funktion `seed()`
- Formularfelder: Objekt `DEFS` · Ansichten: Objekt `views` · Abgleich: Funktion `syncNow()`
