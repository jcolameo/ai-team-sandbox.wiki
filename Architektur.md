# AI-Dev-Team: Architektur

Ein kleines, kontrollierbares AI-Entwicklungsteam auf GitHub. Der Mensch gibt vor und gibt frei, spezialisierte Agents erledigen die Arbeit dazwischen. Dieses Repo ist die Spielwiese, um den Prozess zu erproben. Stand: 13. Oktober 2026.

Kennzeichnung der Aussagen: **[F]** verifizierter Fakt mit Quelle, **[S]** Schlussfolgerung, **[A]** Annahme, **[H]** Hypothese, noch zu testen.

## 1. Rahmenbedingungen (Entscheidungen)

1. **Null Zusatzkosten.** Es werden nur bestehende Abos genutzt: ein Claude-Pro-Abo und ein Abacus-AI-Abo. Keine nutzungsabhängige API-Abrechnung, kein kostenpflichtiger GitHub-Plan.
2. **Eigenes, isoliertes Sandbox-Repo.** Der Prozess wird an einem Beispielprojekt erprobt, nicht an einem echten Produkt. Das Repo ist öffentlich, deshalb enthält es nichts Vertrauliches.
3. **Hybrider Rollensplit.** Der Developer läuft auf Claude, Planner und Verifier auf Modellen anderer Anbieter über Abacus. So prüft nie dasselbe Modell seine eigene Arbeit, und das Claude-Kontingent wird geschont. [S]
4. **Unbeaufsichtigte Läufe in GitHub Actions, Merge von Hand.** Kein Agent hat Merge-Rechte.
5. **CMUX nur optional** als lokales Terminal für den Menschen, nicht Teil des Prozesses.

## 2. Rollen

| Rolle | Läuft auf | Startet bei | Ergebnis |
|---|---|---|---|
| Planner | Abacus-API, `gemini-3.8-flash` | neues Issue des Repo-Besitzers (`status:inbox`) | Kommentar mit Rückfragen oder Spezifikation, `status:needs-info` oder `status:refined` |
| Developer | Claude Code in GitHub Actions, Claude-Pro-Abo (OAuth-Token), max. 30 Turns | Mensch setzt `agent:go` auf ein Issue mit `status:ready` | Draft-PR auf `agent/<nr>-…` mit Übergabeblock |
| Verifier | Abacus-API, `gpt-6-sol` | CI auf einem `agent/*`-PR ist grün | PR-Kommentar mit Urteil je Akzeptanzkriterium, `status:awaiting-merge` oder `status:rework` |
| Mensch | – | – | `status:ready`, `agent:go`, Merge, Entscheidung bei `status:needs-human` |

Rollen wurden bewusst zusammengelegt: Produktmanager und Architekt sind ein Planner, QA, Code-Review und Security sind ein Verifier. Weitere Agents (DevOps, Monitoring) kommen erst, wenn Messdaten sie rechtfertigen. Jeder Agent ist ein Lauf, der durch ein GitHub-Ereignis startet und mit einem Artefakt endet, kein dauerhaft laufender Prozess. [S]

**Was Abacus tut.** Abacus ist ein Dienst, den GitHub bei Bedarf aufruft. Die Workflows senden Text (Issue oder PR-Diff plus Anweisungen aus `.github/prompts/`) an die RouteLLM-API (`https://routellm.abacus.ai/v1`, OpenAI-kompatibel) und bekommen Text zurück, der als Kommentar gepostet wird. Abacus hat keinen Zugriff auf das Repo, ändert keinen Code und setzt keine Labels. Jeder Aufruf verbraucht Credits des Abos. [F: [RouteLLM-FAQ](https://routellm-apis.abacus.ai/faq), eigene Tests]

## 3. Ablauf

```mermaid
flowchart TD
  H1["Mensch: Issue anlegen"] --> P["Planner (Abacus)"]
  P -->|Rückfragen| NI["status:needs-info"]
  P -->|Spezifikation| RF["status:refined"]
  RF --> H2["Mensch: status:ready + agent:go"]
  H2 --> D["Developer (Claude Code)"]
  D --> PR["Draft-PR"]
  PR --> CI["CI: Lint + Tests"]
  CI -->|grün| V["Verifier (Abacus)"]
  V -->|APPROVE| AM["status:awaiting-merge"]
  V -->|CHANGES_REQUESTED| RW["status:rework, rework:1/2"]
  RW --> H2
  AM --> H3["Mensch: Merge"]
```

## 4. Zustandsmodell

| Label | Gesetzt von | Bedeutung |
|---|---|---|
| `status:inbox` | Formular | neu |
| `status:needs-info` / `status:refined` | Planner | Rückfragen offen / spezifiziert |
| `status:ready` | **nur Mensch** | zur Umsetzung freigegeben |
| `status:in-progress` | Developer-Workflow | Sperre, ein Agent arbeitet |
| `status:in-review` | Developer-Workflow | PR offen |
| `status:awaiting-merge` / `status:rework` | Verifier-Workflow | Freigabe empfohlen / Änderungen gefordert |
| `status:needs-human` | Workflows | Agent gestoppt, Entscheidung nötig |
| `rework:1`, `rework:2` | Verifier-Workflow | Zähler der Nachbesserungen |

## 5. Schutz vor typischen Fehlerbildern

| Problem | Mechanismus |
|---|---|
| Zwei Agents bearbeiten dasselbe Issue | `concurrency`-Gruppe, Start nur bei `status:ready` und ohne `status:in-progress`, Sperrlabel als erster Schritt, deterministischer Branch-Name |
| Ping-Pong zwischen Developer und Verifier | Zähler `rework:1/2`, danach `status:needs-human`. Blockierend sind nur nicht erfüllte Akzeptanzkriterien oder Regelverstöße, Stilfragen nie |
| Fehler lösen endlos neue Läufe aus | Der Mensch setzt `status:ready` und `agent:go`. Ereignisse, die mit dem `GITHUB_TOKEN` ausgelöst werden, starten keine weiteren Workflows [S: die [Claude-Doku](https://code.claude.com/docs/en/github-actions) nennt das für Commits, für Labels folgt es aus GitHubs allgemeiner Regel und wurde im Betrieb bestätigt]. Von Agents gefundene Befunde landen als Issues in der Inbox |
| Teure oder endlose Läufe | `--max-turns 30`, Job-Timeout, nur ein Developer-Lauf gleichzeitig |

## 6. Sicherheit

- **Öffentliches Repo, geschlossenes Gate.** Planner und Developer starten nur auf Aktionen des Repo-Besitzers. Fremde Issues lösen nichts aus und verbrauchen keine Credits.
- **Mensch behält Merge und Freigabe.** `main` ist per Ruleset geschützt: nur über Pull Request, Check `test` muss grün sein, kein Force-Push, kein Löschen.
- **Verifier über `workflow_run`.** Workflow-Datei und Skripte kommen immer aus `main`. Der PR-Code wird nie ausgeführt, nur als Diff gelesen. Ein Agent kann den Verifier nicht in seinem eigenen PR umschreiben, um an Secrets zu kommen. [S]
- **Feste Regeln schlagen das Modell.** Ändert ein PR `.github/`, `.claude/`, `CLAUDE.md`, `LICENSE`, `package-lock.json` oder Abhängigkeiten in `package.json`, lautet das Urteil immer `CHANGES_REQUESTED`.
- **Prompt Injection.** Issue-Text und PR-Inhalte gelten als Daten. Sie gelangen nur über Umgebungsvariablen in Skripte, nie in Shell-Befehle. Der Planner meldete einen eingebauten Injection-Versuch im Test und ignorierte ihn.
- **Secrets** liegen nur als Actions-Secrets. GitHub zeigt sie nach dem Speichern nirgends an und maskiert sie in Logs.
- **Grenze des Setups.** Mit Abo-Token ist `--bare` nicht nutzbar (liest nur API-Schlüssel) [F: [Claude Code Headless](https://code.claude.com/docs/en/headless)]. Ausgleich: Der Workflow läuft auf dem Stand von `main`, und Änderungen an `.claude/` oder `CLAUDE.md` prüft der Mensch selbst.
- **Breite App-Rechte.** Die offizielle Claude GitHub App verlangt ein großes Rechtepaket [F: [Doku](https://code.claude.com/docs/en/github-actions)]. Für eine Sandbox vertretbar, für ein echtes Projekt wäre eine eigene, schmale App besser.

## 7. Kosten

Zielbild: keine Zusatzkosten. [A]

- **GitHub Actions:** Standard-Runner sind in öffentlichen Repos kostenlos und unbegrenzt. In privaten Repos gelten 2.000 Minuten pro Monat im Free-Plan. [F: [GitHub-Doku](https://docs.github.com/en/actions/concepts/billing-and-usage)]
- **Claude:** Claude Code ist im Pro-Abo enthalten. Agent-Läufe und interaktive Nutzung teilen sich dasselbe Kontingent. Ein gemessener Beispiellauf (kleine Funktion, 10 Turns, 26 Sekunden) wurde vom Client auf etwa 0,09 USD Gegenwert geschätzt, bei einem Abo fällt dafür kein Geld an. [F: [Support](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-or-max-plan)]
- **Abacus:** Die RouteLLM-API ist im ChatLLM-Abo enthalten und verbraucht Credits. Ein Planner-Aufruf brauchte etwa 1.400 Tokens hinein und 50 bis 270 hinaus, ein Verifier-Aufruf etwa 2.800 hinein und 400 hinaus. [F: eigene Messung, [Abacus-FAQ](https://deepagent.abacus.ai/deepagent_faq)]
- **Nicht eingeplant:** nutzungsabhängige Claude-API (Opus 5.5 kostet laut [Preisliste](https://platform.claude.com/docs/en/about-claude/pricing) 4 USD je Mio. Input und 20 USD je Mio. Output), GitHub Pro (Deployment-Freigaben in privaten Repos), Claude Code Review (nur Team und Enterprise, durchschnittlich 15 bis 25 USD je Review).

## 8. Umgesetzter Stand

| Baustein | Stand |
|---|---|
| Sandbox-Repo, CI (Lint, Tests), Issue-Formulare, Labels, `CLAUDE.md` | läuft |
| Developer-Workflow | läuft: Testissue wurde in 26 Sekunden zu einem PR mit grüner CI umgesetzt und gemergt |
| Branch-Schutz für `main` | aktiv, mit direktem Push getestet |
| Planner | läuft: ein echtes Issue wurde mit zwei Rückfragen und `status:needs-info` beantwortet |
| Verifier | gegen die echte API getestet (freigegebener PR → `APPROVE`, absichtlich verletztes Kriterium → `CHANGES_REQUESTED`). Der Weg über `workflow_run` ist erst mit dem nächsten echten Agent-PR getestet |

Messkriterien für die nächste Phase: 10 Issues durchlaufen den ganzen Prozess, mindestens 7 werden mit höchstens einer Nachbesserung gemergt, keine Endlosschleife, kein Lauf ohne Statuslabel am Ende, keine Agent-Änderung an geschützten Pfaden. [H]

## 9. Werkzeugvergleich

| Option | Einordnung |
|---|---|
| GitHub Actions + `claude-code-action` | Gewählt. Läuft unbeaufsichtigt, GitHub-nativ, allgemein verfügbar [F] |
| [CMUX](https://github.com/manaflow-ai/cmux) (manaflow-ai) | Natives macOS-Terminal für Coding-Agents mit Benachrichtigungen, CLI und Socket-API. Ein Leitstand, kein Orchestrator: kein Backlog, keine Freigaberegeln, nur macOS, Cloud-Maschinen im Early Access und kostenpflichtig [F]. Optional für lokale Arbeit |
| Claude Code Agent Teams | Experimentell, braucht eine interaktive Sitzung, kein Resume nach Neustart, ein Team pro Sitzung [F: [Doku](https://code.claude.com/docs/en/agent-teams)] |
| Claude Code Routines | Cloud-Trigger (Zeitplan, API, GitHub-Ereignisse), Research Preview, handelt unter dem Konto der Person [F: [Doku](https://code.claude.com/docs/en/routines)] |
| GitHub Agent HQ (Claude, Codex, Copilot als Assignees) | Issue zuweisen, Draft-PR kommt zurück. Public Preview, Copilot-Abo nötig, weniger steuerbar [F: [Changelog](https://github.blog/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/)] |
| OpenAI Codex (`codex exec`, Action) | Offizielle Integration mit eigenen Reviews. Möglicher zweiter Prüfer [F: [Doku](https://developers.openai.com/codex/github-action)] |
| Vibe Kanban | Lokales Kanban mit Worktrees. Wird laut README eingestellt [F: [Repo](https://github.com/BloopAI/vibe-kanban)] |
| OpenHands | Modellunabhängige Open-Source-Runtime mit GitHub-Action. Aktueller Stand nicht geprüft [H] |
| Abacus-CLI (`abacusai`) | Interaktive Terminal-Oberfläche. Zu Headless-Betrieb und GitHub-Integration fand sich keine offizielle Dokumentation, deshalb nur über die API genutzt [F] |

## 10. Grenzen und offene Punkte

- Der Verifier sieht nur den Diff und führt nichts aus. Er ist eine Empfehlung, den Testnachweis liefert die CI.
- Ein Developer-Lauf gleichzeitig. GitHub hält pro Gruppe nur einen wartenden Lauf, schnell hintereinander gestartete Läufe gehen verloren.
- Der Planner reagiert nur beim Anlegen eines Issues, nicht auf spätere Kommentare.
- Nachbesserung wird vom Menschen ausgelöst (erneut `status:ready` und `agent:go`), weil Label-Änderungen durch Workflows keine weiteren Workflows starten.
- Die Modellwahl ist ein Startpunkt. Planner (`gemini-3.8-flash`) und Verifier (`gpt-6-sol`) werden nach Fundquote und Credit-Verbrauch bewertet. [H]
- Nicht gemessen: Verbrauch des Claude-Pro-Kontingents über viele Läufe. [H]

## 11. Quellen

- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions), [Headless-Betrieb](https://code.claude.com/docs/en/headless), [Agent Teams](https://code.claude.com/docs/en/agent-teams), [Routines](https://code.claude.com/docs/en/routines), [Code Review](https://code.claude.com/docs/en/code-review)
- [Claude API Preise](https://platform.claude.com/docs/en/about-claude/pricing)
- [Abacus RouteLLM API](https://routellm-apis.abacus.ai/), [Abacus FAQ](https://deepagent.abacus.ai/deepagent_faq), [Abacus Desktop und CLI](https://desktop.abacus.ai/desktop_faq)
- [cmux](https://github.com/manaflow-ai/cmux), [cmux Doku](https://cmux.com/llms.txt)
- [GitHub: Claude und Codex als Agents](https://github.blog/changelog/2026-02-04-claude-and-codex-are-now-available-in-public-preview-on-github/), [Issue-Abhängigkeiten](https://github.blog/changelog/2025-08-21-dependencies-on-issues/), [Actions-Abrechnung](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [Codex GitHub Action](https://developers.openai.com/codex/github-action), [Vibe Kanban](https://github.com/BloopAI/vibe-kanban), [OpenHands GitHub Action](https://docs.openhands.dev/openhands/usage/run-openhands/github-action)
