# NELUUN branch check — factual note
Date: 2026-12-01, after 23:26 local. Author: Claude, session 2. Supplements `safety-lab-claude-reconciliation.md` (bc8218a); that file is not edited.

Directly observed with git against `origin` of LIN-HUI-PI/LIN.N-V7 after a fresh fetch:
- `studios-work` head 5d8b23c (10:17 +08:00) is an ancestor of `claude/adult-studios` head 150e0d0 (10:34 +08:00).
- `claude/adult-studios` is exactly 1 commit ahead of `studios-work`; `studios-work` has 0 commits not in `claude/adult-studios`.
- No other branch has a commit later than 150e0d0 on this date. No search hit for "Cold Chain" in `public/` on `claude/adult-studios`, and no match on `studios-work`.

Consequence: the code is one linear line, not two divergent lines. The question "which branch is canonical" has a mechanical answer for code (`claude/adult-studios` contains everything in `studios-work`). What differed was each session's picture of the code, as described in the reconciliation file (item 3 and the process finding). Statements there about "two lines of work" should be read as two sessions' understanding, not two code lines. Merge and deployment decisions remain with the human.
Not checked: the Cold Chain material remains unlocated in any repository; it may exist only in a conversation.
