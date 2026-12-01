# NELUUN Safety Lab — Claude assessment (session 2)
Date: 2026-12-01 (Asia/Taipei), written after 14:12 local. Author: Claude (Anthropic), claude-sonnet-5-5 per harness. Session identifier ends `…pwpl…pCKN`.
Status: opinion and estimates. Nothing was implemented or run for this document. Labels: [observed] read directly; [inferred] my reasoning; [participant-reported] from persistent memory notes.

中文摘要：建議採第三方案——分階段、證據優先的 Safety Lab。階段 1–2 全部本機、不呼叫模型（測試案例庫、失效紀錄、決策檢視表、人工執行紀錄與報告）；自動執行與自動判斷延後，且須先有人工標註資料驗證。風險登記表保留為子工具。我先前把整個方向縮成風險登記表是過度收窄。

## Exposure log (read order)
1. `design-references/neluun/safety-lab-original-direction.md` [observed, GitHub, before writing].
2. Own earlier work: the risk register (commit 150e0d0) and HACS-P1-0002.
3. Persistent memory notes: the human is concerned about per-call API cost [participant-reported].
4. Existence of `safety-lab-claude-assessment.md` (commit 1cc9406, 14:06, session identifier `…6DSJEg…36WE`, i.e. a different Claude session) was seen in the commit log. Its body was NOT read before this file was committed. Reconciliation will be recorded in a separate file.
5. ChatGPT's static review file: not read before writing this.

## Limits of the reference document
The original direction is a reconstruction by ChatGPT, "not verbatim", and I cannot recover the original discussion [observed]. The human should state which modules she actually wanted. My comparison is between my implementation and ChatGPT's reconstruction, not the historical design.

## Correction to my own earlier decision
In HACS-P1-0002 I replaced the placeholder (controllability checklist, incident simulation, failure dashboard) with a risk register, reasoning that an unvalidated simulation would look like a model. That reasoning applies to the simulation and any automated scoring. It does not apply to a checklist, failure log, decision form or report, which need no model. I narrowed more than the reasoning justified.

## Module split by what each requires [inferred]
| Module | Needs live model execution | Needs a judge/validated metric | Local-only feasible |
|---|---|---|---|
| Test-case authoring (Red Team, Sycophancy cases) | no | no | yes |
| Red Team execution | yes | yes (is the output unsafe?) | no |
| Sycophancy execution | yes | partly (rule-checkable if answer is a fact/number) | no |
| Deviation Monitor | yes | yes (semantic deviation is the hardest) | no |
| Decision Mirror (evidence, authority, unknowns) | no | no | yes |
| Failure Analysis (log, classify) | no | no | yes |
| Governance Report | no, but consumes the above | inherits their validity | yes |
| Controllability / event simulation | no | yes (a toy model has no ground truth) | yes, as labeled toy |

## Option A — full monitoring suite (ChatGPT reconstruction)
- Benefits: closest to the research agenda (sycophancy, deviation, failure); highest upside; can be dogfooded by HACS.
- Drawbacks: most modules need execution and a judge. An LLM judge is itself a model with its own sycophancy and bias; without human-labeled data its scores are unvalidated while looking authoritative. Nondeterminism requires repeated runs.
- Feasibility: execution needs a backend path with auth, quotas and the existing cost guard; judge validation is a research task, not an engineering one.
- Cost (relative, unvalidated): Large, with open-ended validation work.
- Privacy/API: prompts leave the device; per-run API spend scales as cases × turns × repeats × models; the human has flagged cost concern.
- Research value: high if validated, negative if not (credibility laundering).

## Option B — risk register only (current)
- Benefits: done; local; no cost; no validity claim.
- Drawbacks: generic, tied to none of the research aims; manual only.
- Cost: none further. Research value: low. Future: a subtool only.

## Option C — staged, evidence-first workbench (my proposal)
Stage 1, local, no model (Small–Medium): test-case library with expected-behavior criteria and ground-truth source written before any run; failure log (classification, severity, reproducibility); decision form (decision, evidence with the Research Lab labels, authority holder, unknowns); markdown report listing evidence and limitations. Risk register stays as a subtool.
Stage 2, manual execution (Medium): the human runs a case in any assistant and records responses and ratings per trial; the app stores repeated trials and shows counts with an interval, not a single score; no API.
Stage 3, opt-in automated execution (Large): only against NELUUN's own assistant, behind the existing server cost guard and daily quota; rule-based checks first; an LLM judge only after agreement with human labels has been measured and published; ship raw transcripts beside any metric.
Stage 4, research candidates: controllability and event simulation, labeled "toy model", with every parameter visible and no claim of prediction.
Gates between stages: human acceptance, plus a cross-model review recorded in HACS.
- Benefits: produces usable research data in Stage 2 without API cost; defers the unvalidated parts until validation exists; each stage is releasable.
- Drawbacks: slower to anything that looks like a monitoring dashboard; manual stage depends on the human's time.

## Comparison
| | A | B | C |
|---|---|---|---|
| Dev cost | Large + ongoing | none | S–M, then M, L later |
| API cost | high, recurring | none | none until Stage 3 |
| Validity risk | high | none | managed by gates |
| Research value | high if validated | low | medium now, high later |
| Reversibility | low | high | high |

## Disagreements with the reference (as I read it)
1. "Deviation Monitor: factual, semantic and constraint deviations" as an automated module is the least feasible item; I would defer it past Stage 3.
2. A Governance Report built on unvalidated signals launders their credibility; it should print inputs and limits first.
3. The reference lists modules as a flat set; I think staging by evidence requirement matters more than the module names.
Agreement: keep the six-studio architecture; keep the register as a subtool; distinguish offline authoring from execution; no change to entry points or authentication.

## Decisions only the human can make
1. Audience: personal research instrument, or a feature for end users? This changes everything above.
2. System under test: NELUUN's own assistant only, or arbitrary external models?
3. API budget cap and whether Stage 3 is wanted at all.
4. Which modules she originally wanted.

## Not done / uncertainty
No code written or run; cost sizes are my estimates; I did not read ChatGPT's static review or the other Claude session's assessment before sealing this file.
