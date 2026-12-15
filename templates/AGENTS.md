# AGENTS.md — <repo>

Platí **MMA Operating Model**: https://github.com/MMA-Analytics/.github/blob/main/OPERATING-MODEL.md
Tento súbor ho iba dopĺňa (sprísniť smie, uvoľniť nie).

## Obsadenie rolí
| Rola | Kto |
|---|---|
| DECIDER | pka |
| ARCHITECT (koordinátor a architekt) | <Codex / GPT / Claude (chat) / …> |
| Oponent (nepovinný) | <Claude (chat) / —> |
| EXECUTOR | <Claude Code / Codex> |
| REVIEWER | <GPT / Claude chat / @tester> |
| Schvaľovateľ | <Mirko> |

Obsadenie zapíš podľa prijatého ADR projektu a over ho; neoverené historické obsadenie neuvádzaj ako platné (rola ≠ model).

## Čítaj pred implementáciou
1. docs/06_status/handoff.md (§NEXT FOCUS)
2. relevantné ADR v docs/07_decisions
3. aktuálny brief (issue #…)
4. aktuálne poverenie, ak existuje: výsledok · repo a artefakty · povolené akcie · prostredie · hranica cyklu · STOP (OM §3.2)

## Projektové pravidlá
- <napr. PostgreSQL/PostGIS je System of Record>
- <napr. zmrazené kontrakty: …>
- <napr. triedy zmien a brány podľa rizika: iba ak ich projekt prijal ADR; z iného projektu sa neprenášajú>

## Príkazy
- test: `<…>` · lint: `<…>` · run: `<…>`
