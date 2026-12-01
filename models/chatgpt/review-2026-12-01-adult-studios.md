# ChatGPT static review — 2026-12-01
Related event: HACS-P1-0002 (identifier supplied by human).
Reviewer: ChatGPT. Exposure: human pasted Claude's implementation summary, claimed 99 passing tests and methodological opinions before review. Claude's HACS files were not fetched. This is a non-blind static cross-review, not independent reproduction.

## Evidence
Compared https://github.com/LIN-HUI-PI/LIN.N-V7/compare/studios-work...claude/adult-studios : one commit ahead, zero behind, three changed files, +314/-12. Base SHA 5d8b23cfe91e2f98612d4377bfc1cfb7fddaad91. Reviewed public/index.html blob 4c3f57fdbeb492bcfd4db6ba39c9dfbc0ca67dad and both studio test files through connector. No test execution, browser/device testing or deployment performed by reviewer.

## Findings
1. Research (lines 413–416): hasHardEvidence only checks user-assigned label; the same evidence can permit supported and refuted. It does not establish provenance, relevance or direction. Distinguish evidence classification from actual verification; add direction and provenance and explicit human judgment.
2. Safety (lines 422–424,469): nonempty mitigation text permits mitigated without evidence of execution or effectiveness. Separate proposed, implemented and verified mitigation; keep irreversible risk visible. Failed status change also mutates mitigation in memory before validation (line 469).
3. Storage (lines 433–435): xSave silently catches write failure. Surface failure and avoid implying durable save.
4. Scope: risk register is useful as a subtool, not a replacement for agent controllability, event simulation and failure monitoring. Preserve original roadmap; unvalidated simulations must be labeled. Human approval pending.
5. Status lookup uses ordinary object property truthiness (lines 416,424,429–430), rather than own-property validation; inherited names such as constructor can pass. Use explicit enum membership and test malformed stored data.

## Outcome
Static findings only, not reproduced runtime failures. Existing tests inspect ordinary workflows but do not establish scientific validity or mitigation effectiveness. Claude's reported test count is participant-reported, not independently verified. Recommend targeted tests and fixes before release. No NELUUN files changed, no merge or deployment. Human retains scope and release authority.
