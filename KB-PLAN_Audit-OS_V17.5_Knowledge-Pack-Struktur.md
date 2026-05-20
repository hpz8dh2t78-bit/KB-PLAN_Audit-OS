# KB PLAN Audit-OS V17.5 — Knowledge-Pack-Struktur

- **Projekt:** KB PLAN Audit-OS
- **Zielversion:** V17.5
- **Datum:** 2026-05-20
- **Typ:** Knowledge-Pack-Struktur / Wissensarchitektur
- **Zweck:** Strukturierung der Wissensquellen für V17.5, damit Runtime-Instructions kompakt bleiben und Fakten sauber referenziert werden können
- **Status:** v0.1 / Entwurf

---

## Leitregel
```text
Knowledge erklärt.
Runtime steuert.
Actions setzen um.
```

## Grundstruktur
```text
01_Handbuch
02_Schnellreferenz
03_Glossar
04_Vorlagenwissen
05_Dateiklassen
06_Freigabehandbuch
07_FAQ
08_Projekt- und Fachreferenz
09_Regressionstest-Wissen
```

## Was bewusst nicht hinein gehört
- versteckte Agent-Befehle
- Prioritätslogik, die nur über Wissensquellen gelten soll
- Sicherheits- und Stop-Regeln, die eigentlich Runtime-Instructions sein müssen
- technische Schrittketten, die deterministisch als Actions modelliert werden sollten
