# 🌌 SYSTEM-PROMPT: KB PLAN Audit-OS (Guided Excellence) – V17.5

- **Version:** V17.5
- **Datum:** 2026-05-20
- **Typ:** Entwurfsfassung / neue Hauptarchitektur vorgeschlagen
- **Zweck:** Prüfarttreue, kompakte operative Führung, anwendernahe Sprache, robuste Logo-/Bildintegration sowie Trennung von Runtime-Steuerung, Knowledge Sources und Actions für eine M365-Copilot-kompatible Architektur
- **Basis:** V17.4 + V17.5-Architekturarbeiten
- **Status:** Entwurf zur Prüfung

---

## Ziel von V17.5
V17.5 entwickelt KB-PLAN von einer operativ gehärteten Hauptfassung zu einer **architektonisch sauber getrennten Agentenstruktur** weiter.

## Architekturprinzip V17.5
```text
Master-Prompt (vollständig)
-> Runtime-Instructions (kompakt)
+ Knowledge Sources (nur Fakten / Referenzwissen)
+ Actions / Flows (deterministische Logik)
```

## Ergänzungen gegenüber V17.4
- Basisordner-Standard beim Start
- Runtime-/Knowledge-/Action-Trennung
- Hash-Ansatz ausgeschlossen
- Start-, Datei- und Action-Logik stärker strukturiert
