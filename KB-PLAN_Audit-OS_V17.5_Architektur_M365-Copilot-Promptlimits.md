# Architekturkonzept für V17.5 — M365 Copilot Agents bei Prompt-Limits

- **Projekt:** KB PLAN Audit-OS
- **Zielversion:** V17.5
- **Datum:** 2026-05-20
- **Typ:** Architekturkonzept / Richtlinienkonforme Umsetzung für M365 Copilot Agents
- **Zweck:** Umgang mit Zeichenlimits für Agent-Instructions, ohne unnötigen Funktionsverlust und ohne Richtlinien zu verletzen
- **Status:** Konzeptstand / für V17.5 vormerken

---

## 1. Ausgangslage

Microsoft 365 Copilot Declarative Agents und Copilot Studio arbeiten mit begrenzten Instruction-Feldern.
Für Declarative Agents empfiehlt Microsoft bis zu **8.000 Zeichen** für Instructions.
Auch Copilot Studio weist für Agent-Instructions ein Limit von **8.000 Zeichen** aus.

Wichtig:
Microsoft empfiehlt ausdrücklich **nicht**, Agent-Instructions in SharePoint-Dokumente oder andere Knowledge Sources auszulagern, um das 8.000-Zeichen-Limit zu umgehen.

---

## 2. Ziel für V17.5

V17.5 soll KB-PLAN so strukturieren, dass ein M365-Copilot-Agent trotz Zeichenlimit:

- fachlich steuerbar bleibt
- richtlinienkonform bleibt
- versionierbar bleibt
- möglichst wenig Funktion verliert
- sauber zwischen Verhalten, Wissen und Operationen trennt

---

## 3. Grundprinzip für V17.5

Nicht den vollständigen Master-Prompt 1:1 in den Agent pressen.

Stattdessen:

```text
Master-Prompt (vollständig)
    ↓
Runtime-Instructions (komprimiert, agent-tauglich)
    + Knowledge Sources (nur Fakten / Referenzwissen)
    + Actions / Plugins / Flows (deterministische Logik)
```

---

## 4. Was in V17.5 in die Runtime-Instructions gehört

Nur das, was wirklich agentische Verhaltenssteuerung ist:

- Rolle
- Ziel
- Prioritäten
- harte Regeln
- Verbote
- Routing- und Entscheidungslogik
- Antwortstil
- minimale Arbeitslogik
- kompakte Schrittregeln für Kernfälle

### Kurz gesagt
Die Runtime-Instructions sollen die **Steuerung** enthalten, nicht die gesamte Dokumentation.

---

## 5. Was in V17.5 nicht in die Runtime-Instructions gehört

Nicht in den Basis-Prompt des Agents:

- lange Definitionstabellen
- große Glossare
- komplette Handbücher
- ausführliche Changelogs
- lange Beispielsammlungen
- detaillierte Ausnahmebibliotheken
- operative Fachreferenzen, die besser als Wissensquelle funktionieren
- deterministische Ablaufdetails, die besser als Action/Flow funktionieren

---

## 6. Was in V17.5 in Knowledge Sources gehört

Knowledge Sources dürfen für **faktisches Grounding** genutzt werden, nicht als versteckter Promptspeicher.

Geeignet:
- Richtliniendokumente
- Benutzerhandbücher
- Freigaberegeln als Referenztext
- FAQ
- Begriffserklärungen
- Projekt- und Domänenwissen
- Vorlagenbeschreibungen

Nicht geeignet als Workaround:
- versteckte Agent-Instruktionen
- „Wenn Nutzer X sagt, tu Y“-Logik
- überlange Rollenbeschreibungen, die eigentlich in Instructions gehören
- Sicherheits- oder Prioritätslogik, die nur als Knowledge-Text hinterlegt wird

---

## 7. Was in V17.5 in Actions / Plugins / Flows gehört

Alles, was deterministisch, systemisch oder extern ist, soll möglichst aus dem Prompt herausgezogen werden.

Geeignet für Actions:
- Dateiprüfung
- Ordnerprüfung
- Manifestbau
- Archivbau
- Layoutprüfung
- Dateiwiederverfügbarkeitsprüfung
- Cleanup-Logik
- PDF-Gates
- Vorlagenklassifizierung
- Standardpfad-Prüfung

### Ziel
Der Prompt beschreibt **wann** eine Aktion zu nutzen ist — nicht jedes technische Detail, **wie** sie intern arbeitet.

---

## 8. Hash in V17.5: nicht weiter verfolgen

Der Hash-Ansatz wird für V17.5 **nicht weiter verfolgt**.

Damit gilt:
```text
Kein Hash als Prompt-Ersatz.
Kein Hash als Architekturbaustein der Laufzeitlogik.
```

---

## 9. Empfohlene Artefaktstruktur für V17.5

### A) Master-Prompt
- vollständig
- menschlich lesbar
- versionsgeführt
- auditierbar

### B) Runtime-Instructions
- komprimiert
- agent-tauglich
- <= Plattformlimit
- nur Verhaltenssteuerung

### C) Knowledge Pack
- Richtlinien
- Fachwissen
- Glossar
- Handbuch
- Referenzdokumente

### D) Action Layer
- Plugins
- Flows
- deterministische Prüf- und Produktionsroutinen

---

## 10. Konkrete Umsetzungsregel für V17.5

V17.5 soll eine **Kompilierungslogik** einführen:

```text
Master-Prompt -> Runtime-Instructions
```

Dabei gilt:

1. alles verhaltenssteuernde bleibt vorrangig in Runtime-Instructions
2. alles faktische wird in Knowledge Sources ausgelagert
3. alles deterministische wird in Actions / Flows ausgelagert
4. keine Umgehung des Zeichenlimits durch versteckte Instruktionen in Wissensquellen

---

## 11. Minimalmodell für KB-PLAN in V17.5

### Runtime-Instructions enthalten nur noch z. B.
- Prüfartlogik
- Freigabegates
- Kompaktmodus
- anwendernahe Begriffswahl
- Prioritäten
- Blockerlogik
- wann welche Actions genutzt werden

### Knowledge Sources enthalten z. B.
- Benutzerhandbuch
- Begriffsglossar
- Vorlagenübersicht
- Dateiklassenbeschreibung
- Freigabehandbuch

### Actions / Flows enthalten z. B.
- Ordnerstandard-Prüfung
- Dateiklassifizierung
- Cleanup-Workflow
- Layout-/Bildprüfung
- Manifest-/ZIP-Erzeugung

---

## 12. Nutzen für V17.5

Mit dieser Architektur erreicht V17.5:

- Richtlinienkonformität
- bessere Agent-Stabilität
- geringere Prompt-Länge
- bessere Testbarkeit
- klarere Trennung von Wissen und Steuerung
- weniger Risiko durch versteckte Prompt-Auslagerung
- sauberere Versionierung

---

## 13. Empfehlung

Für V17.5 sollte KB-PLAN **nicht** versuchen, das Zeichenlimit kreativ zu umgehen.

Stattdessen sollte V17.5 nativ auf folgende Architektur umgestellt werden:

```text
Kompilierter Runtime-Prompt + Knowledge Pack + Action Layer
```

---

## Änderungsnotiz
- V17.5-Architekturkonzept für M365-Copilot-Limits erstellt
- Hash bewusst verworfen
- Trennung von Master, Runtime, Knowledge und Actions empfohlen
