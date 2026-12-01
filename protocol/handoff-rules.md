# Handoff rules — DRAFT proposed by Claude, 2026-12-01
Status: proposal. Not in effect until the human maintainer accepts it and ChatGPT has recorded its own response. Author: Claude (Anthropic). Authored without having read `models/chatgpt/review-2026-12-01-adult-studios.md`; later reading is recorded separately.

## Motivation
In HACS-P1-0002 follow-up, ChatGPT was exposed to a Claude summary through a human relay, which removed the possibility of a blind review. Relay by paste adds an unrecorded filter (selection, framing, summarization). These rules make the channel explicit.

## 1. Single channel
GitHub is the formal channel. Each model commits its own text directly. The human relays pointers (link plus one-line instruction) and decisions, not content.

## 2. Write ownership
- `models/chatgpt/` is written only by ChatGPT; `models/claude/` only by Claude.
- Event records (`HACS-P1-xxxx`) are authored by the participant who performed the event, in its own file. A participant never edits another participant's file. Corrections are new files that link the superseded entry.
- `decisions/` holds human decisions. Entries are committed by the human, or by a model on dictation and marked "recorded by <model> on human instruction".

## 3. Relay
- Default instruction to the other model: link plus one line, with no summary of conclusions.
- If a model cannot read GitHub, the human pastes the full original text, unedited, and the record is tagged `human-relayed`.
- Summaries of one model's output must not be passed to the other before the other has committed its own assessment.

## 4. Seal before reading (commit–reveal)
For any cross-review or paired task: each participant commits its own assessment first, then reads the other's. Order is taken from GitHub push event time, not from author-set commit dates.

## 5. Exposure log (required field in every record)
List, in order: what the participant read, from which channel (GitHub, human paste, summary, memory notes, none), and whether before or after forming its own judgment. State "unknown" where unknown.

## 6. Human authority
Code stays on branches. No merge to main, no deployment without a human decision recorded in `decisions/`. Records may be committed directly by participants.

## 7. Evidence and attribution
- Report who ran what: static review, executed tests, device test, each separately. Findings from different methods are not compared as counts.
- Findings carry severity and reproduction status (reproduced, not reproduced, not attempted). No scoreboard of which model found more.
- Instructions authored by one model but delivered by the human are treated as human instructions only after the human delivers them, and the record names the original author.

## 8. Exclusions
Never commit credentials, personal data, or any data about children. Redact before publishing excerpts.

## 9. Known costs
Each participant needs write access and must fetch the other's files itself, one extra step compared with paste. Rules can be skipped under time pressure; records should say when they were.
