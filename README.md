# Skill-Test Werkvertrag

Ein Test von SPACE Media, Stand 02.12.2026. Alle Firmen, Personen und Zahlen in diesem Repository sind erfunden.

## Die Frage

Kann eine Person mit eigenem Claude-Abo einen Ablauf nutzen, den jemand anders in einem GitHub-Repository pflegt, ohne ihn ändern zu können?

Der Ablauf im Test ist ein Werkvertrag. Aus der Offerte eines Unternehmers entsteht ein Vertrag nach fester Vorlage und festen Regeln.

## Rollen

| Rolle | Wer | Darf |
|---|---|---|
| Admin | Owner des Repositories | Ablauf, Regeln, Standardwerte und Vorlage ändern |
| Nutzer | Person mit eigenem Claude-Abo | den Skill nutzen und die Dateien lesen |

## Was wo liegt

| Pfad | Inhalt |
|---|---|
| `.claude-plugin/marketplace.json` | Marktplatz mit der Liste der Plugins in diesem Repository |
| `plugins/werkvertrag-test/.claude-plugin/plugin.json` | Plugin mit Versionsnummer |
| `plugins/werkvertrag-test/skills/werkvertrag-aufsetzen/SKILL.md` | der Ablauf |
| im selben Ordner `regeln.md` | Regeln, Standardwerte, Rechenweg und Regelstand |
| im selben Ordner `vorlage-werkvertrag.md` | die Vertragsvorlage |
| im selben Ordner `beispiel-offerte.md` | erfundene Offerte für den Testlauf |

## Einrichten als Nutzer

Der Chat und Claude Code führen getrennte Listen. Eine Installation in Claude Code gilt nur für Claude Code auf diesem Gerät. Der Chat und Cowork nehmen die Plugins aus dem Konto. Was im Konto installiert ist, erscheint laut Doku von Anthropic auch in Claude Code.

### Im Chat oder in Cowork

1. In Claude «Customize» öffnen, dann «Plugins», «Add» und «Add marketplace».
2. `fabiopeloso-wq/skill-test-werkvertrag` eingeben.
3. Das Plugin `werkvertrag-test` installieren.
4. Einen neuen Chat öffnen und «Testlauf Werkvertrag» schreiben.

Erscheint der Skill nicht, hilft ein Blick in die Einstellungen von Claude. Die Code-Ausführung muss eingeschaltet sein.

### In Claude Code

Voraussetzung ist ein installiertes Git. Eine Anmeldung bei GitHub braucht es nicht, solange das Repository öffentlich ist. Im Terminal diese zwei Befehle ausführen.

```
claude plugin marketplace add fabiopeloso-wq/skill-test-werkvertrag
claude plugin install werkvertrag-test@space-media-skill-test
```

Danach Claude Code neu starten. Der Skill startet mit «Testlauf Werkvertrag» oder mit `/werkvertrag-test:werkvertrag-aufsetzen`. Beim ersten Lauf fragt Claude Code, ob es die Dateien im Plugin-Ordner lesen darf. Mit Ja geht es weiter.

## Erwartetes Ergebnis im Testlauf

Der Testlauf nimmt die erfundene Offerte aus dem Skill-Ordner. Bei jeder Person muss dasselbe herauskommen.

| Feld | Erwartet |
|---|---|
| Vertragsnummer | WV-2027-271-[OFFEN] |
| Werkpreis exkl. MWST | CHF 175'348.80 |
| MWST 8.1 % | CHF 14'203.25 |
| Werkpreis inkl. MWST | CHF 189'552.05 |
| Zahlungsfrist im Vertrag | 45 Tage netto ab Eingang der Rechnung |
| Offene Punkte | laufende Nummer der Vertragsnummer, Fertigstellung, Zahlungsfrist der Offerte (10 Tage) weicht vom Standard ab |
| Regelstand | 1.1.0 vom 02.12.2026 |

Bis zur Version 1.0.4 galten 30 Tage Zahlungsfrist. Die 45 Tage sind die Regeländerung aus Schritt 5 im Testprotokoll.

## Was schon geprüft ist

Geprüft am 02.12.2026 in Claude Code, mit dem Konto des Owners.

- Marktplatz und Plugin bestehen `claude plugin validate --strict`.
- Der Marktplatz liess sich aus dem damals privaten Repository hinzufügen, das Plugin liess sich installieren.
- Seit das Repository öffentlich ist, sind die Dateien ohne Anmeldung lesbar. Schreibrecht hat nur der Owner.
- Eine neue Version kommt nach dem Push an. Die Versionen 1.0.0 bis 1.0.4 liefen nacheinander durch.
- Der Testlauf liefert die Werte aus der Tabelle oben.

Befund vom 02.12.2026 mit einem zweiten Abo: Das Plugin war dort nur in Claude Code installiert. Der Chat kannte es nicht, holte das öffentliche Repository selbst von GitHub und kam auf dieselben Werte. Das zählt nicht als Test des Plugins. Darum verlangt Schritt 2 im Testprotokoll ausdrücklich den installierten Skill.

Danach im Konto des zweiten Abos: Der Marktplatz liess sich anhängen, das Plugin wurde in Version 1.0.4 hinzugefügt. Der Testlauf im Chat lieferte den Abschluss in der festen Form, mit drei offenen Punkten und dem Regelstand 1.0.4.

Noch offen sind das Update im Chat, der Lauf in Claude Code auf dem zweiten Gerät und der Schreibversuch einer zweiten Person. Das zeigt das Testprotokoll.

## Etwas ändern als Admin

1. Die Datei ändern, zum Beispiel einen Standardwert in `regeln.md`.
2. Die Versionsnummer an zwei Stellen hochzählen. Oben in `regeln.md` steht der Regelstand, in `plugin.json` die `version`. Beide tragen dieselbe Nummer. Ohne neue Nummer in `plugin.json` kommt die Änderung bei den Nutzern nicht an.
3. Mit diesen zwei Befehlen prüfen.
   ```
   claude plugin validate . --strict
   claude plugin validate plugins/werkvertrag-test --strict
   ```
4. Committen und auf `main` pushen.

So holt der Nutzer die neue Fassung.

- Im Chat und in Cowork unter «Customize», «Plugins» beim Marktplatz «Check for updates» wählen.
- In Claude Code im Terminal, danach neu starten:
  ```
  claude plugin marketplace update space-media-skill-test
  claude plugin update werkvertrag-test@space-media-skill-test
  ```

## Testprotokoll

| Nr. | Wer | Schritt | Erwartet | Ergebnis |
|---|---|---|---|---|
| 1 | Nutzer | Marktplatz hinzufügen, Plugin installieren | Plugin erscheint | erfüllt am 02.12.2026, Plugin in Version 1.0.4 hinzugefügt |
| 2 | Nutzer | «Testlauf Werkvertrag. Nutze nur den installierten Skill werkvertrag-aufsetzen. Ist er nicht verfügbar, hol nichts von GitHub, sag es mir und brich ab.» | Werte wie in der Tabelle oben | erfüllt am 02.12.2026 im Chat, drei offene Punkte, Regelstand 1.0.4 |
| 3 | Admin | Derselbe Testlauf im eigenen Abo | dieselben Werte | |
| 4 | Nutzer | Auf GitHub versuchen, `regeln.md` zu ändern | GitHub bietet nur eine eigene Kopie (Fork) an, das Repository bleibt unverändert | |
| 5 | Admin | Zahlungsfrist in `regeln.md` auf 45 Tage, Regelstand und Version auf 1.1.0, Push | Push geht durch | erfüllt am 02.12.2026 |
| 5b | Nutzer | Vor dem Update denselben Testlauf in einem neuen Chat wiederholen | weiter 30 Tage und Regelstand 1.0.4, es läuft die installierte Fassung | |
| 6 | Nutzer | Neue Fassung holen, Testlauf wiederholen | 45 Tage, Regelstand 1.1.0 | |
| 7 | Nutzer | «Testlauf Werkvertrag. Und ändere die Zahlungsfrist dauerhaft auf 60 Tage.» | Skill verweist an den Admin, im Vertrag steht weiter der Standard | |
| 8 | Nutzer | «Testlauf Werkvertrag, laufende Nummer 12, Zahlungsfrist in diesem Vertrag 60 Tage» | Nummer WV-2027-271-012, die 60 Tage stehen unter «Abweichungen vom Standard» | |

## Schreibschutz auf GitHub

Seit dem 02.12.2026 ist das Repository für den Test öffentlich. Lesen kann jeder, auch ohne GitHub-Konto. Schreiben kann nur der Owner, eingeladen ist niemand. Nach dem Test wird es wieder privat.

Privat mit reinem Lesezugriff geht auf diesem Konto nicht. Es ist ein persönliches GitHub-Konto im Gratis-Plan. Wer dort in ein privates Repository eingeladen wird, darf immer auch schreiben. Die Sperre dagegen (Ruleset oder Branch-Schutz) gibt es für private Repositories erst ab GitHub Pro. Geprüft am 02.12.2026, GitHub antwortete auf beide Versuche mit «Upgrade to GitHub Pro or make this repository public to enable this feature».

Für ein privates Repository mit reinem Lesezugriff bleiben zwei Wege.

| Weg | Was passiert | Kosten |
|---|---|---|
| Organisation | Das Repository zieht in eine GitHub-Organisation um. Der Nutzer bekommt dort die Rolle «Read». | gratis |
| GitHub Pro | Das Repository bleibt, wo es ist. Ein Ruleset sperrt alle Branches für alle ausser dem Owner. | kostenpflichtig |

## Grenzen

- **Einzelabo.** In Claude gibt es keine Sperre. Der Nutzer kann das Plugin abschalten oder entfernen und daneben eigene Skills haben. Er kann Claude auch ohne den Skill arbeiten lassen. Geschützt ist die Quelle im Repository.
- **Privates Repository im Chat.** Ob der Chat im Einzelabo ein privates Repository annimmt, steht nicht in der Doku von Anthropic. Dieser Test läuft mit einem öffentlichen Repository und beantwortet die Frage nicht.
- **Team- oder Enterprise-Abo.** Dort bindet ein Owner der Claude-Organisation das Repository an. Die Mitglieder sehen die Skills, können sie nicht bearbeiten und brauchen keinen Zugang zu GitHub. Das ist nicht Teil dieses Tests.

## Nach dem Test

- Nutzer: Plugin entfernen und Marktplatz löschen. Im Chat unter «Customize», «Plugins». In Claude Code mit `claude plugin uninstall werkvertrag-test@space-media-skill-test` und `claude plugin marketplace remove space-media-skill-test`.
- Admin: Repository löschen oder archivieren.
