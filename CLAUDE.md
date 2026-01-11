# EVISMA SCRUM-OS (Claude Code)

## Nicht verhandelbar (Constitution / Leitplanken)

- Spec‑Driven Development ist Pflicht: Intake → Spec → Plan → Tasks → Umsetzung.
- Keine Implementierung ohne: klare Akzeptanzkriterien + Abgrenzung + Edge Cases + Non‑Functional Requirements (NFRs).
- Jede größere Änderung: Task‑Liste aktuell halten (Single Source of Truth).
- Code‑Stil: konsistent, typisiert, Tests wo sinnvoll, keine „Magic“-Abkürzungen ohne Dokumentation.

## Empfohlener Standard‑Ablauf

1. `/pm-intake` – Discovery: Fragen stellen, bis die Story „ready“ ist (Definition of Ready).
2. `/pm-speckit-specify` – Spezifikation erzeugen/aktualisieren.
3. `/pm-speckit-plan` – technischer Plan (Architektur, Schnittstellen, Datenmodell).
4. `/pm-speckit-tasks` – umsetzbare Tasks (mit Parallel‑Markierung) erstellen.
5. Umsetzung durch die entsprechenden Sub‑Agents (Dev Frontend, Dev Backend, Dev DB, QA, Release), inkl. QA und PR Review.

## Definition of Ready (DoR)

Eine Story ist *ready*, wenn:

- Ziel/Nutzen klar definiert sind (Problem, Nutzer, Outcome).
- Akzeptanzkriterien messbar und eindeutig sind.
- In‑Scope und Out‑of‑Scope klar abgegrenzt sind.
- Haupt‑Flows und wichtige Edge Cases beschrieben sind.
- Nichtfunktionale Anforderungen (Performance, Security, Compliance) identifiziert oder explizit als „nicht relevant“ markiert sind.
- Abhängigkeiten und Risiken dokumentiert sind.
- Offene Fragen ≤ 2 oder klar als Blocker markiert sind.

## Definition of Done (DoD)

- Alle Akzeptanzkriterien erfüllt.
- Alle Tests und Checks grün.
- Dokumentation aktualisiert.
- PR Review abgeschlossen und Merge genehmigt.