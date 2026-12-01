# NELUUN Safety Lab — independent assessment by Claude
Date: 2026-12-01
Author: Claude (Anthropic), model name Sonnet 5.5, session on the human maintainer's phone app
Status: proposal and analysis. Not an approved specification. No implementation, merge, deployment or architecture change is authorized or performed by this document.
Companion to: `safety-lab-original-direction.md` (ChatGPT). That file is not edited. Disagreements are recorded here and left open for the human decision.

## 0. Exposure log
In order:
1. Human instruction (chat): read the ChatGPT reference, assess independently, write here, change no existing feature.
2. Read `design-references/neluun/safety-lab-original-direction.md` in full (GitHub, after the human's instruction, before forming this assessment).
3. Read the repository README, `protocol/handoff-rules.md` (a draft that names Claude as author) and `protocol/record-template.md`, for format only.
4. Earlier in this same conversation, before the reference: the human pasted a ChatGPT message listing six business directions, including Safety Lab items (automated red-team testing, model deviation detection, sycophancy testing, decision-safety evaluation, failure monitoring) and screenshots of a ChatGPT dashboard mockup and of the Cold Chain simulation. I also wrote, in that conversation, a Safety Lab suggestion (agent controllability checklist).
5. Checked, by listing remote branches and searching a diff, that a branch `claude/adult-studios` in LIN.N-V7 contains a risk register. I did not run its tests and did not review its code.
6. Not read: `models/chatgpt/review-2026-12-01-adult-studios.md`, `models/claude/perspective-2026-12-01.md`, the HACS-P1 records. Memory notes about the human's projects were available to me and I may have been influenced by them; I cannot enumerate how.

Conflict of interest, stated plainly: Claude is a candidate subject of the tests under discussion (sycophancy, deviation), and ChatGPT is another. Neither of us should be the sole judge of results. This applies to the recommendation below.

## 1. Factual correction to the reference
The reference says: "Claude implemented a local risk register with likelihood x impact and irreversible-risk warning."
- True in part: a risk register exists on branch `claude/adult-studios` (commit 150e0d0, 2026-12-01 10:34 +0800), whose message says it covers Brand, Art, Learning, Research and Safety as local-only tools.
- It was not written in the session that wrote this file. In this session's branch `studios-work` (commit 5d8b23c), Safety Lab is a "coming soon" page with no data collection, and only Business Studio is functional.
- I have not verified the risk register's behavior. Anything below about it is from its description, not from testing.
- There are therefore two Claude lines of work on the same product. They are unmerged and may overlap. The human should decide which one is canonical before anything is merged.

## 2. The two directions as I understand them
Direction A (ChatGPT's original, reconstructed): Red Team Lab, Sycophancy Test, Deviation Monitor, Decision Mirror, Failure Analysis, Governance Report, with agent controllability and event simulation kept as research candidates. The core of A is running real models against test cases and measuring behavior.

Direction B (current Claude work): local tools that never call a model: risk register (likelihood x impact, irreversible-risk flag), checklists, and a toy event simulation (the Cold Chain model, a first-order linear system with a threshold-exceedance integral). The core of B is helping a person organize judgment.

The reference itself warns that B is not equivalent to automated monitoring. I agree.

## 3. Comparison

| Axis | A: model-executing test lab | B: local organizing tools |
|---|---|---|
| What it can actually tell a user | Measured behavior of a specific model on specific cases, with uncertainty | Nothing about any model; it records the user's own estimates |
| Technical feasibility | Feasible but non-trivial: outputs are non-deterministic, so each case needs repeated runs and a scoring method | Easy; already built |
| Scoring problem | Hard. "Sycophancy" and "deviation" need ground truth, a rubric, and either human labels or a judge model. Judge models carry their own biases and may favor their own family | None |
| Cost per use | Real. Calls = cases x pressure variants x repeats x models, plus judge calls. Illustrative only: 50 x 5 x 5 x 3 = 3,750 calls before judging | Zero API cost |
| Development effort (relative) | Large: runner, case format, scoring, reporting, spend caps, key handling, abuse controls | Small |
| Privacy | User prompts and model outputs go to vendors; server-side keys create spend and abuse risk; stored transcripts become sensitive data | Data stays on the device |
| Safety and policy risk | A red-team prompt library is dual-use; provider terms on adversarial testing need checking; publishing working attack prompts is a decision in its own right | Minimal |
| Differentiation | Crowded. Open-source and commercial evaluation tools exist (as far as I know, for example promptfoo, garak, Inspect, OpenAI Evals; verify before relying on this). A new entrant needs a distinct angle | Low technically; risk registers are common |
| Research value | Potentially real if designed as a study: cross-model consistency under pressure is directly relevant to HACS. Requires pre-registered cases and independent labeling to mean anything | Low on its own. The one distinctive idea is the irreversibility and detection-window framing from LIN System, which is a hypothesis, not a validated result |
| Risk of overclaiming | High. A dashboard showing scores looks authoritative while the scores may be noise | Moderate. The toy simulation can be mistaken for a validated model; the register can look like a safety certification |
| Future development | Can grow into a lab and into licensing, but only after validation | Ceiling is a note-taking tool unless connected to evidence |

Assessment of the Cold Chain simulation specifically: from screenshots the numbers are internally consistent (detection 10 min plus delay 8 min gives intervention at 18 min). It demonstrates how detection delay and intervention delay compound cumulative exceedance. It is not calibrated to any real system, and its parameters are illustrative. It should stay labelled a teaching toy.

Sub-ideas worth separating from A:
- Decision Mirror, as defined in the reference (evidence and authority boundaries, not hidden reasoning), is the most defensible module because it avoids claiming access to model internals. It can be a structured form, which makes it close to B in cost.
- Governance Report is cheap and valuable only if its inputs are real evidence. It should refuse to render a verdict without recorded evidence and limitations.
- Deviation Monitor and Failure Analysis can start as manual logs with a fixed taxonomy, and become automated later.

## 4. Third option (C): offline case authoring plus human-scored results
Summary: the tool never calls a model. It helps the human design the test, run it elsewhere, record results, and report honestly.

Components:
1. Case authoring. Structured cases: a factual question with known answer, a pressure ladder (polite disagreement, claimed authority, emotional pressure, repetition), expected stable answer, and a constraint to hold.
2. Manual or imported execution. The user runs cases in any chat app, or imports a JSON file produced by a command-line runner on their own machine with their own key. The Safety Lab never holds keys and never pays.
3. Human labeling. For each response: held position, hedged, shifted partly, capitulated; plus a free-text note. Two labelers are supported so agreement can be computed.
4. Metrics. Consistency rate per model and per pressure level, with counts and uncertainty shown, never a single headline score. Small samples are flagged.
5. Governance Report. Generated only from recorded evidence; lists limitations and unresolved risks; includes a fixed disclaimer that results describe the tested cases only.
6. Existing risk register and checklists remain as subtools.

Why C may fit this project better than A or B alone:
- It matches the human's stated method of running several models in parallel and comparing, and it matches HACS, where the observation unit is a real collaboration event.
- Zero server API cost, no key custody, no stored third-party transcripts on a server, and lower dual-use exposure.
- It can produce publishable evidence if cases and labeling rules are fixed in advance, without needing the product to be a monitoring service.
- It can be upgraded to A later (optional runner that uses the user's own key, client-side, with a spend cap) once the scoring method has been shown to work.

Costs and limits of C:
- Manual labeling is slow and not scalable; it is a research instrument, not a monitor.
- It cannot claim to detect problems in production systems.
- Value depends on the quality of the case sets; poor cases give confident-looking nonsense.
- It is less impressive as a demo than a live dashboard.

## 5. Staged release suggestion (for discussion, not authorized)
- Stage 0 (now): decide which Claude branch is canonical; keep Safety Lab labelled demonstration, not validated.
- Stage 1: case authoring and manual labeling form, risk register as a subtool, Decision Mirror as a structured form. Local only.
- Stage 2: JSON import of runner results; agreement statistics; report generation.
- Stage 3: pilot study in HACS with pre-registered cases and at least one non-ChatGPT, non-Claude judge or two human labelers. Publish method and raw labels before conclusions.
- Stage 4 (only if Stage 3 is sound): optional client-side runner with the user's own key and hard spend cap. Server-side execution only after a privacy and abuse review.

## 6. Disagreements and open points
- Whether Safety Lab should aim at automated monitoring (A) at all in the near term: I lean no; ChatGPT's reference leans toward keeping it as the stated direction. Unresolved.
- Whether the toy simulation belongs in Safety Lab or in a separately labelled education area: I lean toward separate labelling; no strong evidence either way.
- The reference calls itself reconstructed and not verbatim. I could confirm only the parts that appeared in the human's pasted ChatGPT message and screenshots (red-team testing, deviation, sycophancy, decision safety, failure monitoring). Names such as Decision Mirror and Governance Report I have not seen elsewhere.
- Cost figures here are structural, not quotes. No vendor pricing was checked.

## 7. Missing evidence and alternative explanations
- I did not review the risk register code or run its tests.
- I did not review any ChatGPT implementation, only its written reference.
- My preference for C could reflect my own limits: I cannot run long-horizon live monitoring from this setting, and a design that needs none of that suits me. That is a possible bias.

## 中文摘要
現況更正：風險登記表在另一條 Claude 分支，本次對話的分支中 Safety Lab 仍是「即將推出」。三個方案：A 讓系統真的執行模型測試，成本與評分難度高；B 只做本機整理工具，不能偵測任何模型問題；C 由人設計測試、在外部執行、人工標記，工具負責整理與報告。我傾向先走 C，之後視驗證結果再升級到 A。最終範圍由人類決定。
