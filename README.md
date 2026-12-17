# Operator — trainer prompts

Prompts for the AI trainer from the book «Оператор» (series «Системология»), by S. Makhlyankin.

**Version:** v4. **Status:** checked in short test runs, December 2026 (Claude Sonnet and Haiku): answer format, no invented errors, resistance to pressure, symmetry, emergency exit. Other models are not checked yet. The instrument makes mistakes; check facts outside it. The text may change; the download links stay the same.

**Download everything:** [ZIP](https://github.com/operator-ai-trainer/prompts/releases/latest/download/operator-prompts.zip) · [all in one .txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/00-all-prompts.txt) · [all in one .md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/00-all-prompts.md)

The links start the download right away. A page with the same buttons: https://operator-ai-trainer.github.io/prompts/

| # | Prompt | Book | Download |
|---|---|---|---|
| 1 | Base layer | Chapter 2 — used throughout the book | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/01-base-layer.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/01-base-layer.md) |
| 2 | Mode: Auditor | Chapter 2 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/02-auditor.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/02-auditor.md) |
| 3 | Mode: Controller | Chapters 2 and 8 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/03-controller.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/03-controller.md) |
| 4 | Mode: Debrief | Chapter 3 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/04-debrief.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/04-debrief.md) |
| 5 | Mode: Filter | Chapter 4 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/05-filter.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/05-filter.md) |
| 6 | Mode: Sorter | Chapter 5 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/06-sorter.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/06-sorter.md) |
| 7 | Mode: News Teardown | Chapter 6 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/07-news-teardown.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/07-news-teardown.md) |
| 8 | Mode: Combat Drill | Chapter 7 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/08-combat-drill.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/08-combat-drill.md) |
| 9 | Mode: Calibrator | Chapter 8 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/09-calibrator.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/09-calibrator.md) |
| 10 | Mode: Opponent | Chapter 9 | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/10-opponent.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/10-opponent.md) |
| 11 | Final session | Exit (last chapter) | [.txt](https://github.com/operator-ai-trainer/prompts/releases/latest/download/11-final-session.txt) · [.md](https://github.com/operator-ai-trainer/prompts/releases/latest/download/11-final-session.md) |

## How to use

1. Open a new chat with any AI assistant. Paste the whole file. Each `.txt` file already contains the base layer followed by the mode, so one paste is enough. If your assistant can store instructions (a project, custom instructions), you can put the text there.
2. Everything you send to the trainer is written about **the Character**: yourself in the third person, as the protagonist of someone else's book or film. One word, always the same (in the Russian edition: «Персонаж»). Not "my friend", not "an acquaintance".
3. Do not hide inconvenient facts inside the Character.
4. Write the final, corrected version down for yourself in the first person: "I…".
5. The `[AUDIT]` line at the end of each answer: check the numbers against the answer itself. The "Symmetry" line: if the topic concerns politics, religion, nation, sex or any group of people, send the flipped thesis in a new chat and compare the two reviews. Same logic, same review.
6. Once a week, the Controller: send one of the trainer's answers from that week to a new chat with the Controller file.
7. The instrument makes mistakes. Check facts outside it, never with it.
8. If you are really in a bad way, the trainer will drop the review and speak to you directly. That is by design: turn to people and professionals.

The prompts are written in English and work in any language: the trainer answers in the language you write in.

**For app builders:** [prompts.json](https://github.com/operator-ai-trainer/prompts/releases/latest/download/prompts.json) holds the base layer and every mode as plain, unwrapped strings. Concatenate `base` + blank line + `mode`. The license below applies.

## License

Free to use, copy, share and adapt for non-commercial purposes, with credit: «Оператор», S. Makhlyankin. Selling the prompts or building them into paid products is not allowed. License: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — see [LICENSE](LICENSE).
