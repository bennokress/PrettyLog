# Wo Entschiedenes hingehört

Die Trennlinie verläuft zwischen **Vorgang** und **Zustand**, nicht zwischen dauerhaft und flüchtig.
Was einen Abschluss hat, bleibt ein Issue. Was keinen hat, steht im Wiki.

| | Ort |
| --- | --- |
| Architekturentscheidungen (ADRs) und ihr Verzeichnis | Wiki, Klon unter `Wiki/` |
| Tasks, Recherche-Aufträge, Entscheidungs-Tickets, Specs, Wayfinder-Maps | GitHub-Issue |
| Begriffsglossar | `GLOSSARY.md` im Wurzelverzeichnis, versioniert |
| Recherche-Befunde | Auflösungs-Kommentar am jeweiligen Recherche-Ticket |

**Das Wiki beschreibt ausschließlich den heute gültigen Zustand.** Ein Recherche-Befund ist dagegen
eine Momentaufnahme mit Datum: Er sagt, wie die Welt zum Zeitpunkt der Erhebung aussah, und gehört
deshalb an sein Ticket und nicht ins Wiki. Wird ein Befund für eine Entscheidung maßgeblich, zitiert
ihn die ADR über ihr Feld `Herkunft`.

Der Klon liegt unter `Wiki/` im Wurzelverzeichnis, ist über `.gitignore` ausgeschlossen und ist ein
eigenes Repository mit eigenem Remote. Eine ADR liest man dort als `Wiki/ADR-NNNN.md`; die Regeln
für Aufbau, Benennung und Verweise stehen in `Wiki/Home.md`, das Verzeichnis in
`Wiki/ADR-Verzeichnis.md`. Geschrieben wird im Klon, und am selben Tag gepusht, sonst meckert der
morgendliche repo-sync-Lauf.

**Im Code wird eine ADR nur bei ihrer Kennung genannt, nie verlinkt.** Also „ADR 0014" im Klartext,
ohne Issue-Nummer und ohne URL. Die Nummer ist die dauerhafte Kennung; eine URL auf ein privates
Wiki wäre für jeden ohne Zugang eine Sackgasse.

**Das Glossar ist versioniert.** `GLOSSARY.md` liegt im Repo wie jede andere Datei. Die vereinbarten
Begriffe werden überall benutzt, in Issues, ADRs und Code-Kommentaren.

# Öffentliches Repository

Dieses Repository und seine Issues, Kommentare, Pull Requests und das Wiki sind öffentlich. Namen
anderer Projekte des Betreuers erscheinen dort nie: nicht in Tickets, Kommentaren,
Commit-Nachrichten, Code, Kommentaren im Code, Dateien oder Branch-Namen. Wird ein anderes Projekt
als Quelle gebraucht, wird es allgemein beschrieben, und aus seinem Code werden nur Muster und Zahlen
genannt, nie Auszüge, Typ-, Datei- oder Modulnamen, Pfade oder Fachbegriffe. Vor jedem
Veröffentlichen wird der Text darauf geprüft.

# Committen und pushen

Code-Änderungen werden über den Skill `commit-workflow` committet. Nicht von Hand, damit Bauen, Testen,
Linten und die Form des Titels bei jedem Commit gleich ablaufen. Die Regel für Branches steht
maschinenlesbar in `.claude/commit.json` unter `branching`. `commit.sh` und `finish.py` aus
`commit-workflow` setzen sie durch.

**Gearbeitet wird auf Feature-Branches, nie direkt auf `main`.** Ein Branch heißt
`feature/<kurzer-name>` und zweigt vom letzten Merge-Commit seiner Basis ab, solange es
keinen gibt vom Initial Commit. Vor dem Merge wird er auf den aktuellen Stand seiner Basis
rebased und danach noch einmal gebaut und getestet. Er kommt mit Merge-Commit zurück, ohne Squash
und ohne Rebase-Merge. So bleibt die Historie eine Fischgräte.

**Ein Issue endet mit einem offenen Pull Request.** Die Session pusht ihren Branch und öffnet den
Pull Request. Gemergt wird von Hand, und dabei wird auch das Versions-Tag gesetzt; das Issue bleibt bis dahin
offen.
Ein Pull Request entsteht nur für ein Issue im Tracker, das diese Arbeit löst, oder auf
ausdrückliche Anweisung. Ohne beides endet die Arbeit mit dem Commit auf dem Feature-Branch.

**Prototyp-Branches werden nach dem Merge gelöscht.** Ist der Pull Request einer Bereichs-Map
gemergt, werden die `prototype/…`-Branches dieser Map auf dem Remote gelöscht.

**Nie ohne ausdrückliche Genehmigung auf einen geschützten Branch.** Geschützt sind `main`,
`master`, `develop` und `release/*`. Weder ein Push noch ein `--force-with-lease` geht dorthin ohne
Genehmigung, und die gilt nur für diesen einen Fall. Eine Basis wechselt ein Branch nur mit Ja
des Betreuers, auch wenn die Erkennung sicher wirkt. Ausgenommen ist sein Ziel, wohin der Pull
Request am Ende geht: Ist die Basis dort gemergt, zieht `finish.py follow` ihn ohne Rückfrage
dorthin nach. Für das Wiki gilt das nicht, dort wird am
selben Tag direkt gepusht.

## Agent skills

- Bevor du ein Issue oder einen Pull Request anlegst, liest oder änderst, lies
  `docs/agents/issue-tracker.md`. Issues, Specs und Wayfinder-Maps liegen als GitHub-Issues in
  `bennokress/PrettyLog`.
- Bevor `/to-spec` oder `/to-tickets` etwas veröffentlicht, prüft ein `Requirements Reviewer` den
  Entwurf, wie in `docs/agents/issue-tracker.md` unter „Review before publishing“ beschrieben.
- Bevor du ein Triage-Label vergibst, lies `docs/agents/triage-labels.md`.
- Bevor du einen Fachbegriff benennst oder eine ADR liest oder schreibst, lies
  `docs/agents/domain.md`. Das Glossar ist `GLOSSARY.md` im Wurzelverzeichnis, die ADRs liegen im
  Wiki-Klon unter `Wiki/`.
