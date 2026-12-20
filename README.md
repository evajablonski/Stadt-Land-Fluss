# Stadt · Land · Fluss — Live für die Schulklasse

Eine vollständige, im **echten Spielblock-Design** gestaltete Webanwendung (`index.html` + `assets/banner.jpg`), die ohne eigenen Server direkt als Website veröffentlicht werden kann.

## Funktionen

- **Echtzeit-Multiplayer per Raum-Code & QR-Code**: Schüler treten über Handy, Tablet oder Laptop einem 4-stelligen Raum bei (über PeerJS/WebRTC — kein Backend nötig).
- **Kuratierte Editionen für Deutsch, Englisch & Krimi**: *Klassisch*, *Krimi & Mystery*, *Deutsch & Sprache*, *Literatur & Theater*, *English Edition*, *English Everyday*, *Schulalltag*, *Kreativ & Humor*, *Popkultur* sowie eigene, im Browser speicherbare Vorlagen (jeweils mit passenden Fineliner-SVG-Icons).
- **Spielmodi**: *Klassisch (feste Kategorien)*, *Wechsel-Block (alle 2 Runden neues Themen-Blatt)* und *Kategorie-Roulette (jede Runde neue Mischung — auf Deutsch oder Englisch)*.
- **STOPP-Button & Bonus**: Der Schnellste beendet die Runde für alle — wahlweise *sofort* oder mit *5 / 10 Sekunden Nachspielzeit*. Optional mit **+5 STOPP-Bonus** (immer oder nur bei fehlerfreiem Blatt).
- **Punkte-Varianten**: *Klassisch (`20 / 10 / 5 / 0`)*, *Kompakt (`10 / 5 / 0`)* oder *Streng (`1 / 0`, nur einzigartige Antworten)*.
- **Lehrkraft-Check (optional)**: Nach jeder Runde können zweifelhafte Antworten mit einem Klick gestrichen/bestätigt und ähnliche Begriffe (z. B. Tippfehler) als doppelt zusammengelegt werden — alle Punkte aktualisieren sich live.
- **Leaderboard & Auswertung**: Podium für die Top 3, Gesamtwertung, Rundenwertung, Runden-Matrix, Konfetti bei Spielende und **CSV-Export**.
- **Beamer-/Moderations-Modus**: Lehrkraft kann auf Wunsch nur moderieren, ohne selbst mitzuspielen.
- **Demo-Modus mit Bots**: Sofort allein im Browser ausprobierbar, ohne zweites Gerät.

## Kostenlos als Website veröffentlichen

Da die App komplett statisch ist (nur `index.html` + `assets/banner.jpg`), kannst du sie in wenigen Minuten veröffentlichen:

1. **Netlify Drop (am einfachsten)**:
   - Gehe auf [app.netlify.com/drop](https://app.netlify.com/drop).
   - Ziehe den gesamten Ordner `stadt-land-fluss` (inkl. `assets/banner.jpg`) in das Fenster.
   - Du erhältst sofort eine öffentliche `https://…netlify.app`-Adresse.
2. **GitHub Pages**:
   - Lade `index.html` und den Ordner `assets/` in ein neues GitHub-Repository hoch.
   - Aktiviere unter *Settings → Pages* die Branch `main` (Ordner `/root`).
3. **Schulserver / Webspace**:
   - Lege `index.html` und den Ordner `assets/` zusammen in ein Webverzeichnis ab.

## Datenschutz & lokale Einbindung

- **Keine externen Font- oder Script-CDNs**: Die Schriften (*Cabin Sketch*, *Caveat*, *DM Sans*, *Patrick Hand*), **PeerJS** und **QRCode** liegen vollständig lokal in `assets/fonts/` und `assets/vendor/`. Beim bloßen Öffnen der Website (und im Demo-Block) gehen **keine** Anfragen an Google Fonts, `unpkg` oder `cdnjs`.
- **Während einer Live-Runde**: Spielinhalte (Namen, Antworten, Punkte) werden nicht in einer Datenbank gespeichert, sondern direkt verschlüsselt Peer-to-Peer (WebRTC) zwischen den Geräten übertragen. Nur für den Verbindungsaufbau werden kurzzeitig IP-Adressen über den öffentlichen PeerJS-Signaling-Server und die STUN-Server (`stun.l.google.com`) ausgetauscht.
- **Praxis-Tipp**: Im Unterricht einfach Vornamen, Kürzel oder Fantasienamen verwenden.

## Hinweis für Schul-WLANs

Die Live-Verbindung nutzt WebRTC über den öffentlichen PeerJS-Signaling-Server und Google STUN-Server. In den meisten WLANs und über mobile Daten funktioniert das sofort. Sollte ein sehr strenges Schul-Netzwerk direkte Peer-to-Peer-Verbindungen (UDP) blockieren, können die Schüler über ihr mobiles Netz spielen — oder du wendest dich an die IT wegen WebRTC-Freigabe.
