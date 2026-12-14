# aiq-final · Фінальний проєкт курсу «AI Quality Engineering» · Олександр Приходченко

Рішення щодо PayPilot — бота підтримки вигаданого банку Verta — на власних вимірюваннях з домашніх завдань курсу. Мандат: **Ship it**.

| Файл | Що це | Стан |
| --- | --- | --- |
| [lra.md](lra.md) | Launch Readiness Assessment: сім питань CEO, відповідь без жаргону, головна цифра зі знаменником, походження | 7 рядків і рішення заповнено |
| [evidence-map.md](evidence-map.md) | звідки кожна цифра й твердження: ДЗ, permalink із SHA, що перевірити, походження | E1–E46 |
| [board-brief.md](board-brief.md) | відповідь на лист CEO, до 900 слів | перша ітерація |
| [incident-postmortem.md](incident-postmortem.md) | відповідь на лист Compliance (C-07), до 700 слів без хронології | перша ітерація |
| [evidence/c07/](evidence/c07) | відтворення C-07 14.12: сценарій B3, вивід ранера L08 (5 + 5 прогонів), трейси стенду | — |
| answers.md | відповіді на питання ментора | після першої ітерації |

## Репозиторії ДЗ, на які посилається фінал

Усі публічні, гілка `main`; фінал посилається на здані версії, репозиторії ДЗ не змінюються.

| ДЗ | Тема | Репозиторій | Головний документ |
| --- | --- | --- | --- |
| ДЗ1 | L01–L02 · специфікація і планка якості | [Paypilot-Prykhodchenko](https://github.com/oleksandrPrykhod/Paypilot-Prykhodchenko) | `quality-bar-proposal.md` |
| ДЗ2 | L03 · власний набір перевірок і залишковий ризик | [paypilot-homework2-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework2-prykhodchenko) | `golden.jsonl`, `residual-risk.md` |
| ДЗ3 | L04 · діагностика пошуку | [paypilot-homework3-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework3-prykhodchenko) | `ragas-diagnostic-report.md` |
| ДЗ4 | L05 · багатокрокові діалоги | [paypilot-homework4-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework4-prykhodchenko) | `multi-turn-test-plan.md` |
| ДЗ5 | L06 · журнал атак | [paypilot-homework5-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework5-prykhodchenko) | `security-red-teaming-log.md` |
| ДЗ6 | L07 · виклики інструментів | [paypilot-homework6-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework6-prykhodchenko) | `tool-call-testing-policy.md` |
| ДЗ7 | L08 · трейси і вартість | [paypilot-homework7-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework7-prykhodchenko) | `l08/observability-cost-report.md` |
| ДЗ8 | L09 · довіра до автоматичного оцінювача | [paypilot-homework8-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework8-prykhodchenko) | `judge-trust-statement.md` |
| ДЗ9 | L10 · вибір моделі оцінювача | [paypilot-homework9-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework9-prykhodchenko) | `model-selection-recommendation.md` |
| ДЗ10 | L11 · асистент, що генерує тести | [paypilot-homework10-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework10-prykhodchenko) | `ai-adoption-impact-report.md` |
| ДЗ11 | L12 · eval-контур однією командою | [paypilot-homework11-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework11-prykhodchenko) | `eval-framework.md`, `adr/` |
| ДЗ12 | L13 · гейт у CI і Gate Policy | [paypilot-homework12-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework12-prykhodchenko) | `docs/gate-evidence.md`, `docs/gate-policy.md` |
| ДЗ13 | L14 · CI-агент і Self-Healing Policy | [paypilot-homework13-prykhodchenko](https://github.com/oleksandrPrykhod/paypilot-homework13-prykhodchenko) | `evals/healer/heal_report.md`, `docs/self-healing-policy.md` |

## Декларація використання ШІ

Під час курсу й у фінальному проєкті я працював з ШІ-асистентом Claude (Anthropic). У фіналі асистент зводив цифри з моїх звітів, розбирав трейси відтворення C-07, писав чернетки LRA, брифу, postmortem і Evidence Map та перевіряв їх на відповідність умовам. Прогони на стенді (зокрема відтворення C-07), прогнози до прогонів, вердикт, умови з власниками і строками та запит до CEO — мої рішення; кожну цифру звірено з файлами ДЗ або з `evidence/c07/`, джерело і що перевірити — в `evidence-map.md`. Ключі й `.env` у репозиторій не потрапляють.
