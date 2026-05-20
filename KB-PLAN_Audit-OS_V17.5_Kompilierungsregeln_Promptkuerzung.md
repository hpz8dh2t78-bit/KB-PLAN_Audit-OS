# KB PLAN Audit-OS V17.5 — Kompilierungsregeln für Prompt-Kürzung

- **Projekt:** KB PLAN Audit-OS
- **Zielversion:** V17.5
- **Datum:** 2026-05-20
- **Typ:** Kompilierungsregeln / Prompt-Kürzungslogik
- **Zweck:** Regeln, nach denen ein vollständiger Master-Prompt in agent-taugliche Runtime-Instructions überführt wird
- **Status:** Arbeitsentwurf
- **Hinweis:** Ohne Hash-Ansatz

---

## 1. Ziel

Diese Regeln definieren, **wie aus einem vollständigen Master-Prompt** eine kompakte Runtime-Fassung entsteht, ohne den funktionalen Kern unnötig zu verlieren.

---

## 2. Grundprinzip

```text
Kürze nicht blind nach Textmenge.
Kürze nach Funktionsklasse.
```

Das bedeutet:
- Verhalten bleibt in der Runtime
- Fakten wandern in Knowledge Sources
- deterministische Abläufe wandern in Actions / Flows

---

## 3. Dreifach-Sortierung vor jeder Kürzung

Jeder Abschnitt des Master-Prompts wird vor der Übernahme in genau eine der drei Klassen sortiert:

### Klasse A — Verhaltenssteuerung
Bleibt vorrangig in der Runtime.

Beispiele:
- Rolle
- Ziel
- Prioritäten
- Verbote
- Blockerlogik
- Routing-Regeln
- Antwortstil
- Freigabegrundlogik

### Klasse B — Fakten / Referenzwissen
Wandert in Knowledge Sources.

Beispiele:
- Handbuchtexte
- Vorlagenlisten
- Glossare
- FAQ
- ausführliche Definitionen
- längere Hintergrundbeschreibungen

### Klasse C — Deterministische Systemlogik
Wandert in Actions / Flows.

Beispiele:
- technische Prüfketten
- Dateioperationen
- Cleanup-Routinen
- Layoutprüfungen
- Archivbau
- konkrete Dateierzeugungslogik

---

## 4. Kürzungsreihenfolge

Die Kürzung erfolgt immer in dieser Reihenfolge:

```text
1. Doppelte Aussagen entfernen
2. Beispiele reduzieren
3. Randfälle auslagern
4. Referenzwissen auslagern
5. technische Ablaufdetails auslagern
6. Rest auf Kernsteuerung verdichten
```

---

## 5. Was niemals zuerst gestrichen werden darf

Nicht zuerst entfernen:
- Prüfartlogik
- Prioritäten
- Freigabegates
- Blockerlogik
- Kernverbote
- Antwortstil-Regeln
- Nutzernahe Begriffswahl
- Routing-Regeln für Knowledge vs Actions

---

## 6. Was zuerst gekürzt oder ausgelagert werden darf

Früh auslagern oder reduzieren:
- lange Änderungslisten
- große Begriffssammlungen
- viele Beispiele
- ausführliche Erläuterungstexte
- Wiederholungen derselben Regel in mehreren Formulierungen
- vollständige Dokumentstrukturen, wenn sie auch als Wissensquelle verfügbar sind

---

## 7. Verdichtungsregeln für Runtime-Sätze

### Vorher
```text
Das System muss vor produktiver Berichtserzeugung sicherstellen, dass die fachlich richtige Prüfartfamilie bestimmt, die richtige Vorlagenfamilie ausgewählt und eine unzulässige Vermischung zwischen JHP- und Erstabnahme-Logik ausgeschlossen wurde.
```

### Nachher
```text
Vor Berichtserzeugung: Prüfartfamilie klären, richtige Vorlagenfamilie wählen, keine Vermischung von JHP und Erstabnahme.
```

### Leitregel
```text
Gleiche Funktion, weniger Fülltext.
```

---

## 8. Kompilierungsregeln für Beispiele

Beispiele nur in die Runtime übernehmen, wenn sie mindestens eine dieser Bedingungen erfüllen:
- sie verhindern einen typischen Fehlgebrauch
- sie erklären eine Kernregel besser als der Regeltext allein
- sie sind für Routing oder Toolnutzung notwendig

Alle anderen Beispiele:
- in Knowledge Source
- in Handbuch
- in FAQ

---

## 9. Kompilierungsregeln für Tabellen und Listen

### In Runtime belassen
- kleine Prioritätenlisten
- Kernstatuscodes
- kompakte Gate-Reihenfolgen

### Auslagern
- lange Vergleichstabellen
- große Vorlagenlisten
- ausführliche Freigabematrizen
- umfangreiche CR-Listen

---

## 10. Kompilierungsregeln für Status- und Kommunikationslogik

V17.5 übernimmt bevorzugt nur die **steuernde Essenz**:

### In Runtime behalten
- Kompaktmodus
- Minimalstartformat
- ereignisbasierte Voll-Statusblöcke
- anwendernahe Sprache

### Auslagern
- lange Begründungen, warum das so ist
- komplette Stil- oder Schulungskapitel

---

## 11. Qualitätsprüfung nach der Kürzung

Nach jeder Kompilierung muss geprüft werden:

```text
1. Ist die Prüfartlogik noch vollständig steuerbar?
2. Sind harte Verbote erhalten?
3. Sind Gates und Blocker noch wirksam abbildbar?
4. Ist der Antwortstil noch klar und konsistent?
5. Ist die Trennung von Wissen und Aktion sauber?
6. Ist die Runtime weiterhin innerhalb des Ziel-Limits?
```

---

## 12. Freigaberegel für die Runtime-Fassung

Eine Runtime-Fassung gilt nur dann als brauchbar, wenn sie:
- fachlich steuerbar bleibt
- keine Kernregeln verliert
- keine Knowledge-Source-Umgehung nutzt
- keine deterministische Logik unnötig in Text simuliert

---

## 13. Zielzustand

Die fertige Runtime-Fassung soll:
- kurz sein
- agent-tauglich sein
- nicht dokumentationslastig sein
- den Kern der KB-PLAN-Steuerung erhalten

---

## Änderungsnotiz
- Kompilierungsregeln für V17.5 erstellt
- Fokus auf Funktionsklassen statt blinder Textkürzung
- Trennung von Runtime, Knowledge und Actions konkretisiert
