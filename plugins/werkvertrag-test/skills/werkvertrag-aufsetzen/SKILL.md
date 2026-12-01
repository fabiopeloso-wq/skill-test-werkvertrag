---
name: werkvertrag-aufsetzen
description: "Setzt einen Werkvertrag zwischen Generalunternehmung und Unternehmer aus einer Offerte auf, nach fester Vorlage und festen Regeln. Verwenden, wenn jemand einen Werkvertrag erstellen, aufsetzen oder entwerfen will, eine Offerte in einen Werkvertrag überführen will oder den Testlauf Werkvertrag verlangt."
---

# Werkvertrag aufsetzen

Dieser Skill gehört zu einem Test von SPACE Media. Er prüft, ob ein fester Ablauf aus einem zentral gepflegten Repository bei jeder Person gleich läuft. Alle Firmen, Personen und Zahlen in diesem Ordner sind erfunden.

## Dateien in diesem Ordner

| Datei | Inhalt |
|---|---|
| [regeln.md](regeln.md) | Regeln, Standardwerte, Rechenweg und Regelstand. Gilt bei jedem Lauf. |
| [vorlage-werkvertrag.md](vorlage-werkvertrag.md) | Vertragsvorlage mit festem Aufbau und Wortlaut. |
| [beispiel-offerte.md](beispiel-offerte.md) | Erfundene Offerte für den Testlauf. |

Die drei Dateien liegen im selben Ordner wie diese Anleitung. Schreib auf Deutsch (Schweiz) und sprich die Person mit Du an.

## Ablauf

Arbeite die Schritte in dieser Reihenfolge ab.

1. **Regeln und Vorlage lesen.** Lies `regeln.md` und `vorlage-werkvertrag.md` bei jedem Lauf ganz. Verlass dich nie auf einen früheren Lauf, die Dateien können sich geändert haben.
2. **Offerte bestimmen.** Die Offerte kommt als Upload oder als Text in der Nachricht. Verlangt die Person den Testlauf, nimm `beispiel-offerte.md`. Fehlt die Offerte und es ist kein Testlauf, bitte einmal darum und warte.
3. **Angaben herausziehen.** Welche Angabe woher kommt, steht in der Tabelle «Platzhalter» in `regeln.md`. Die laufende Nummer für die Vertragsnummer nennt die Person in ihrer Nachricht.
4. **Lücken markieren.** Stelle keine Rückfragen zu fehlenden Angaben. Was fehlt, heisst im Vertrag `[OFFEN]` und steht im Abschluss.
5. **Werkpreis rechnen.** Folge dem Rechenweg in `regeln.md` Zeile für Zeile. Prüfe zuerst, ob die Summe der Positionen dem Total der Offerte entspricht. Stimmt sie nicht, rechne mit dem Total der Offerte und melde die Differenz unter «Offene Punkte».
6. **Vertrag ausfüllen.** Übernimm Aufbau, Reihenfolge und Wortlaut der Vorlage. Ersetze nur die Platzhalter in doppelten geschweiften Klammern.
7. **Ausgeben.** Im Chat und in Cowork als ein Dokument mit dem Titel «Werkvertrag» und der Vertragsnummer. In Claude Code als Datei `werkvertrag-<vertragsnummer>.md` im aktuellen Ordner. Der Dateiname ist klein geschrieben, aus `[OFFEN]` wird dort `offen`. Nenne den Dateinamen in einer Zeile vor dem Abschluss.
8. **Abschluss schreiben.** Nach dem Dokument folgt eine kurze Nachricht in genau der Form unten.

## Abschluss

Der Abschluss hat immer diese drei Teile und den Schlusssatz, in dieser Reihenfolge. Steht in einem Teil nichts, schreib «keine».

```
**Offene Punkte**
- Ziffer des Vertrags, was fehlt oder auffällt

**Abweichungen vom Standard**
- Feld, Standardwert, Wert in diesem Vertrag

**Regelstand**
Regelstand wörtlich aus regeln.md · Skill-Test SPACE Media

Der Vertrag ist ein Entwurf. Gültig wird er erst nach Prüfung und Unterschrift.
```

In Claude Code steht davor die Zeile mit dem Dateinamen. Sonst schreibst du nichts dazu. Keine Einleitung, keine Zusammenfassung des Vertrags, keine Vorschläge.

## Wenn die Person etwas anderes will

- **Ein anderer Wert für diesen einen Vertrag.** Übernimm ihn und melde ihn unter «Abweichungen vom Standard» (Regel 5).
- **Eine Regel, ein Standardwert oder die Vorlage soll dauerhaft anders sein.** Das geht nicht im Gespräch (Regel 6). Sag es in einem Satz und formuliere den Wunsch als kurzen Text für den Admin. Der Vertrag behält den Standardwert.
- **Eine Word-Datei.** Kann die Umgebung Dateien erstellen, gib denselben Inhalt zusätzlich als Word-Datei aus. Inhalt und Abschluss bleiben gleich.
