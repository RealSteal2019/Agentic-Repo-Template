# Agentic Repo Template

Dieses Repository ist ein Startpunkt für einen KI‑gestützten Scrum‑Workflow mit **Claude Code** und **GitHub SpecKit**. Es bringt bereits eine minimale *Constitution*, einen *Discovery‑Agenten* und dazugehörige *Slash‑Commands* mit und lässt sich für jede Art von Projekt anpassen.

## Zweck

Viele Teams kämpfen damit, aus vagen Ideen saubere User‑Stories zu formen und den gesamten Entwicklungszyklus zu orchestrieren. Dieses Template soll das vereinfachen. Es kombiniert:

- **Projektprinzipien in `CLAUDE.md`** (Definition of Ready und Done, Coding‑Standards und ein klarer Entwicklungsprozess)
- **Sub‑Agents**, die bestimmte Rollen übernehmen (z. B. Product Owner / Discovery Agent zum Sammeln von Anforderungen)
- **Slash‑Commands** für wiederkehrende Projektmanagement‑Workflows wie Discovery‑Intake und Ready‑Checks
- **Integration mit SpecKit**, um aus Anforderungen automatisch Spezifikationen, Pläne und Aufgabenlisten zu generieren

Damit erhältst du ein Repository, in dem der AI‑Agent die Menschen ausfragt, bis eine Story die **Definition of Ready** erfüllt, und anschließend beim Erstellen von **Spezifikation**, **Plan** und **Tasks** hilft.

## Struktur des Repositories

```text
.
├─ CLAUDE.md                 # Projektkonstitution (DoR/DoD, Prozess, Coding‑Standards)
└─ .claude/
   ├─ agents/
   │  └─ po-discovery.md     # Product Owner / Discovery‑Agent
   └─ commands/
      ├─ pm-intake.md        # Slash‑Command zum Starten des Discovery‑Prozesses
      └─ pm-ready-check.md   # Slash‑Command zum Prüfen der Definition of Ready
```

## Komponenten

### `CLAUDE.md`
Definiert deine Projektprinzipien. Enthält einen minimalistischen Leitfaden für *Spec‑Driven Development*:

**Intake → Spec → Plan → Tasks → Umsetzung**

Zusätzlich: **Definition of Ready**, **Definition of Done** und **Code‑Qualitätsregeln**. Diese Leitplanken gelten bei jedem Chat mit Claude Code.

### `.claude/agents/po-discovery.md`
Ein Sub‑Agent, der als Product Owner agiert. Er stellt iterativ Fragen, aktualisiert:

- `docs/discovery/intake.md`
- `docs/discovery/open-questions.md`

…und stoppt erst, wenn die **DoR** erfüllt ist. Danach liefert er ein finales User‑Story‑Artefakt im gewünschten Format.

### `.claude/commands/pm-intake.md`
Ein Slash‑Command, der den Discovery‑Prozess startet. Er lädt den Kontext (u. a. `CLAUDE.md` und vorhandene Discovery‑Dateien), ruft den `po-discovery`‑Agenten auf und steuert den Fragerhythmus.

### `.claude/commands/pm-ready-check.md`
Ein Slash‑Command, der den aktuellen Stand der Story mit der **Definition of Ready** abgleicht. Er liest die Intake‑Datei und listet fehlende Informationen sowie nächste Fragen auf.

> Hinweis: Dieses Repository enthält nur die Basiskomponenten. Für eine komplette Lösung kannst du weitere Agents, Commands, Skills (z. B. ein `scrum-os`‑Skill mit Templates) und ein `settings.json` hinzufügen. Die Struktur ist so gewählt, dass sie leicht erweiterbar ist.

## Erste Schritte

### 1) Claude Code installieren
Installiere den CLI‑Client und prüfe die Installation (z. B. mit `claude doctor`). Anschließend startet `claude` eine interaktive Sitzung.

> Hinweis: Die Installationsmethode hängt vom Betriebssystem ab. Folge der offiziellen Installationsanleitung für Windows.

### 2) SpecKit initialisieren (optional)
Falls du GitHub SpecKit nutzen willst, installiere `specify-cli` und führe im Repository aus:

```bash
specify init --here --ai claude
```

Dadurch stehen dir die Slash‑Commands zur Verfügung:

- `/speckit.constitution`
- `/speckit.specify`
- `/speckit.plan`
- `/speckit.tasks`
- `/speckit.implement`

### 3) Interaktive Sitzung starten
Wechsle in dein Projektverzeichnis und starte:

```bash
claude
```

Claude Code lädt automatisch Dateien aus `.claude/` sowie das `CLAUDE.md`. In der REPL kannst du:

- Slash‑Commands mit `/` auslösen
- Shell‑Befehle mit `!` ausführen
- Verfügbare Commands mit `/help` anzeigen

### 4) Anforderungen erfassen (Discovery)
Nutze `/pm-intake`, um den Discovery‑Agenten zu starten. Beantworte seine Fragen:

- Antworten landen in `docs/discovery/intake.md`
- offene Punkte landen in `docs/discovery/open-questions.md`

Wiederhole, bis die **Definition of Ready** erfüllt ist. Danach liefert der Agent ein fertiges Story‑Artefakt.

### 5) Spec → Plan → Tasks
Mit (bei aktivierter SpecKit‑Integration bereitzustellenden) Befehlen:

- `/pm-speckit-specify`
- `/pm-speckit-plan`
- `/pm-speckit-tasks`

…wandelst du deine Story in eine Spezifikation, einen technischen Plan und umsetzbare Tasks um. Diese Tasks kannst du in parallelen Branches bearbeiten.

### 6) Umsetzen und reviewen
Verteile die Tasks an Entwicklungssub‑Agents (Frontend, Backend, Datenbank, QA, Release). Nutze die **Definition of Done** aus `CLAUDE.md`, um sicherzustellen, dass:

- alle Akzeptanzkriterien erfüllt sind
- Tests grün sind
- Dokumentation aktualisiert ist

## Anpassungen

Dieses Template ist modular aufgebaut und lässt sich leicht erweitern:

- **`CLAUDE.md` anpassen:** DoR/DoD und Coding‑Konventionen auf dein Team zuschneiden.
- **Neue Agents hinzufügen:** Dateien unter `.claude/agents/` anlegen (z. B. `dev-frontend.md`, `scrum-master.md`) mit YAML‑Frontmatter (Name, Beschreibung, erlaubte Tools) und klarer Aufgabenbeschreibung.
- **Eigene Slash‑Commands erstellen:** Markdown‑Dateien in `.claude/commands/` (YAML‑Frontmatter mit `description`, darunter die Workflow‑Anweisungen). Commands können Parameter entgegennehmen.
- **Skills verwenden:** Skill unter `.claude/skills/<skillname>/SKILL.md` (YAML‑Metadaten: `name`, `description`, optional `allowed-tools`, plus Markdown‑Body).
- **Settings konfigurieren:** `.claude/settings.json` für erlaubte Tools, gesperrte Pfade und Hooks (Pre-/Post‑Aktionen).

## Hinweise zur Benutzung

- Lege die Ordner `docs/discovery/` und `docs/sprints/` an, damit Agents ihre Ergebnisse speichern können.
- Für größere Projekte empfiehlt sich die Nutzung von MCP‑Servern (z. B. Jira, Datenbanken, Cloud‑Dienste), um externe Datenquellen anzubinden.

---

Mit dieser Vorlage kannst du in wenigen Minuten einen AI‑gestützten Scrum‑Prozess einrichten, der dich von der ersten Idee bis zum Review begleitet. Die klare Definition of Ready und Done, die Discovery‑Automation und die SpecKit‑Integration sorgen dafür, dass Projekte strukturiert und effizient ablaufen.