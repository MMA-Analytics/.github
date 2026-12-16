# AGENTS.md — <repo>

Platí **MMA Operating Model**: https://github.com/MMA-Analytics/.github/blob/main/OPERATING-MODEL.md
Tento súbor ho iba dopĺňa (sprísniť smie, uvoľniť nie).

## Obsadenie rolí
| Rola | Kto |
|---|---|
| DECIDER | pka |
| BIZNIS PARTNER (biznis a produktový partner) | <Codex / …> |
| TECH LEAD (technický vedúci) | <Claude (chat) / …> |
| EXECUTOR | <Claude Code / Codex> |
| REVIEWER (nezávislý, pomenovaný) | <GPT / Claude chat / @tester; nie ten, kto realizáciu viedol> |
| Odborný oponent (nepovinný) | <— / pomenovaný pri konkrétnom riziku alebo spore> |
| Schvaľovateľ (nepovinný druhý človek) | <— / ak ho projekt určil> |

Obsadenie zapíš podľa prijatého ADR projektu a over ho; neoverené historické obsadenie neuvádzaj ako platné (rola ≠ model).

## Čítaj pred implementáciou
1. docs/06_status/handoff.md (§NEXT FOCUS)
2. relevantné ADR v docs/07_decisions
3. aktuálny brief (issue #…)
4. aktuálne poverenie, ak existuje: výsledok · repo a artefakty · povolené akcie · prostredie · hranica cyklu · STOP (OM §3.2); poverenie na prenos 1:1 a čítanie CI má pomenované sedenia, trvanie a ukončenie

## Projektové pravidlá
- <napr. PostgreSQL/PostGIS je System of Record>
- <napr. zmrazené kontrakty: …>
- <napr. triedy zmien a minimum review podľa rizika: iba ak ich projekt prijal ADR; z iného projektu sa neprenášajú>

## Príkazy
- test: `<…>` · lint: `<…>` · run: `<…>`
