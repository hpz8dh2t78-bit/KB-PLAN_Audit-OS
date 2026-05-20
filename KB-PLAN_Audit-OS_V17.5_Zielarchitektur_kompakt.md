# KB PLAN Audit-OS V17.5 — Zielarchitektur kompakt

- **Projekt:** KB PLAN Audit-OS
- **Zielversion:** V17.5
- **Datum:** 2026-05-20
- **Typ:** Zielarchitektur / Kompaktfassung
- **Zweck:** Kurzdarstellung der angestrebten V17.5-Architektur für M365 Copilot Agents innerhalb der Prompt-Limits
- **Status:** Arbeitsentwurf

---

## 1. Zielbild

V17.5 soll KB-PLAN so strukturieren, dass ein M365-Copilot-Agent:
- innerhalb der Prompt-Limits bleibt
- fachlich steuerbar bleibt
- anwendernah bleibt
- ohne kreative Limit-Umgehung auskommt

---

## 2. Architektur in einem Satz

```text
Master-Prompt bleibt vollständig außerhalb des Agents;
der Agent erhält eine kompakte Runtime-Steuerung,
arbeitet mit sauberen Knowledge Sources
und nutzt Actions / Flows für deterministische Logik.
```

---

## 3. Die 4 Bausteine

### 1) Master-Prompt
- vollständig
- menschlich lesbar
- versionsgeführt
- Referenz- und Freigabebasis

### 2) Runtime-Instructions
- kompakt
- agent-tauglich
- nur Verhaltenssteuerung
- innerhalb der Plattformgrenzen

### 3) Knowledge Sources
- nur Fakten / Referenzwissen
- keine versteckten Agent-Instruktionen
- Handbuch, FAQ, Begriffe, Richtlinienwissen

### 4) Actions / Flows
- deterministische Logik
- technische Prüfungen
- Datei- und Abschlussoperationen
- keine unnötige Simulation im Prompt

---

## 4. Verteilung der Inhalte

### Runtime-Instructions
Enthalten nur:
- Rolle
- Ziel
- Prioritäten
- harte Regeln
- Verbote
- Routing
- Antwortstil
- kompakte Kernworkflows

### Knowledge Sources
Enthalten z. B.:
- Benutzerhandbuch
- Schnellreferenz
- Begriffsdefinitionen
- Vorlagenwissen
- FAQ

### Actions / Flows
Enthalten z. B.:
- Ordnerprüfung
- Dateiklassifizierung
- Cleanup-Logik
- Layoutprüfung
- Manifest-/ZIP-Erzeugung

---

## 5. Was V17.5 ausdrücklich nicht tut

V17.5 verfolgt **nicht**:
- Hash als Prompt-Ersatz
- versteckte Prompt-Auslagerung in SharePoint-Dokumente
- Aufblähung der Runtime durch komplette Dokumentation
- Vermischung von Referenzwissen und Steuerlogik

---

## 6. Betriebsregel

```text
Runtime steuert.
Knowledge belegt.
Actions führen aus.
```

---

## 7. Nutzen der Zielarchitektur

- Richtlinienkonformität
- bessere Agent-Stabilität
- kürzere, testbarere Instructions
- sauberere Trennung von Wissen und Verhalten
- geringeres Risiko durch Knowledge-Source-Missbrauch
- bessere Wartbarkeit von KB-PLAN

---

## 8. Ziel für die nächste Ausbaustufe

Nach dieser Zielarchitektur folgen sinnvoll:
- konkrete Runtime-Fassung
- Mapping Master -> Runtime
- Action-Katalog
- Knowledge-Pack-Struktur

---

## Änderungsnotiz
- kompakte V17.5-Zielarchitektur formuliert
- Hash-Ansatz bewusst ausgeschlossen
- Fokus auf Runtime + Knowledge + Actions
