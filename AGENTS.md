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
`Wiki/ADR-Verzeichnis.md`. Geschrieben wird im Klon, und am selben Tag gepusht, sonst meldet es der
Repo-Abgleich.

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

Committet wird über den Skill `commit-workflow`. Er gilt ab der ersten Änderung, nicht erst beim
Commit: Steht in `.claude/commit.json` unter `branching` `"work": "feature"`, legt die Session
ihren Branch an, bevor sie die erste Datei ändert. Wie ein Branch heißt, wie er zurückkommt und wie
ein Issue endet, steht dort unter `branching` und im Skill `commit-workflow`.

**Zum Merge gehört das Versions-Tag.** Nach dem Merge wird auf `main` das Versions-Tag gesetzt.
Erst danach ist ein Issue erledigt.

**Prototyp-Branches werden nach dem Merge gelöscht.** Ist der Pull Request einer Bereichs-Map
gemergt, werden die `prototype/…`-Branches dieser Map auf dem Remote gelöscht.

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
