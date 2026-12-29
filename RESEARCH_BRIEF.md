# What is the cheapest way to complete a workflow reliably?

**Research brief · For technical reviewers, researchers and their AI assistants · 29 December 2026**

**Four-workflow comparison · 48 synthetic cases · 16 systems**

I tested single models, model teams and a two-model handover on the same 12 cases per workflow. Each system chose between two records. Later steps used its choice, even when it picked the wrong one.

| Workflow | Step 1 · Select the record | Step 2 · Check for a reason to stop | Step 3 · Verify and decide |
|---|---|---|---|
| **NHS GP handover** | Find the current request to follow up a test result. | Check who accepted responsibility. Return the request if they declined or withdrew. | Confirm who still owned the task at the deadline. Refer unresolved cases to staff. |
| **University invoices** | Match the invoice to the correct purchase order. | Return the invoice if its net amount exceeds the remaining order balance. | Reconcile receipts, reversals and earlier invoices. Send for manual review, return or flag a dispute. |
| **Scientific replication** | Identify the requested simulation run. | Reject the run if its recorded settings breach a requirement. | Check the latest archived result against the stated tolerance. Report a pass, failure or need for review. |
| **NHS discharge pharmacy** | Find the current take-home prescription. | Return it to pharmacy if pharmacist verification is outstanding or withdrawn. | Count unreserved packs of the right type and verify the final sign-off. Flag readiness, delay or urgent review. |

**Why the first step mattered.** Unadapted Qwen chose the first option on all 48 intakes. In pharmacy case 403 that was a cancelled prescription. Haiku returned it before checking stock. The current order needed two packs and all three were reserved. Its high-impact flag turned a shortage into an urgent referral. A routine shortage would mean delay.

**What counted as a pass.** Every required decision had to be correct, including the source cited at step 3. Of 48 cases, eight had a clear reason to stop at step 2 and software referred eight more to staff when a register was unavailable. The other 32 required all three steps. A perfect run covered **128 decisions**.

**Workflow Lab** · Synthetic studies, 27–28 December 2026 · Updated 29 December 2026

## Suggested Executive Briefing

[Optional prompt](#optional-prompt-for-an-ai-assistant) · [Recommended actions](#5-recommended-actions) · [Research chronology](#7-research-chronology) · [Data and charts](#c-data-and-charts)

### 1. Executive summary

I investigated where AI could reduce work in NHS operations, university administration and scientific research. In each area I asked what evidence a system needed to finish a task safely and when it should ask a person.

I trained three specialist adapters on Qwen and three small transformers from scratch. All six lost accuracy when the same facts were reworded. In a separate test of 16 systems, Terra 6.1 was the cheapest to score 48/48 at the assumed token prices. Models chose nine referrals and software forced eight. Staff outcomes were unmeasured.

I propose a paid pilot on one university invoice queue. Compare existing duplicate checks, a rule, the specialist and an authorised hosted model on the same invoices. Finance keeps payment authority. Measure the cost of finding reliable evidence and resolving each case.

### 2. Key deliverables

- **Workflow tests.** Synthetic case generators with separate answer keys, paired rewrites and withheld tasks. The multistep tests recorded where each case first went wrong. [Workflow evidence](#a5-complete-workflows-and-costs)
- **Trained models.** Three specialist adapters on a pretrained Qwen model and three tiny transformers trained from scratch. Each business area had one of each. [Training and controls](#a2-specialist-models)
- **Evaluation and costs.** Recorded decisions from rules, individual models and teams, with comparisons of escalation, self-review and peer review. Token estimates and illustrative error costs are separate. [Review policies](#a4-review-policies) · [Complete workflows](#a5-complete-workflows-and-costs)
- **Research materials.** [Interactive lab](https://retinapeg.github.io/workflow-lab-demo/) · [Research summary · PDF](https://retinapeg.github.io/workflow-lab-demo/Research.pdf?edition=decision-20261229) · [Seven slides](https://retinapeg.github.io/workflow-lab-demo/Workflow-Lab.pptx?edition=slides-20261229) · [Technical supplement](https://retinapeg.github.io/workflow-lab-demo/Technical-Research.pdf) · [Embedded datasets and plotting code](#c-data-and-charts)

### 3. Principal findings

- **Wording changed decisions.** The GP specialist fell from 192/192 to 64/192 correct when the same facts were rephrased. On a second test it fell from 127 to 106 of 144. Test on unfamiliar staff language. [E02–E03](#phase-1-proof-of-completion)
- **Identity checks still failed.** Removing a courier sentence cut the GP specialist’s false approvals from 121 to 82 of 288 ineligible lab records. Wrong-ID approvals persisted at 40 then 43 of 48, with four new errors and one correction. Verify identifiers separately. [E04–E05](#phase-1-proof-of-completion)
- **Equal accuracy hid different risks.** Two review policies each scored 12/24. Prioritising proposed closures left three wrong closures versus six in one random draw, but sent eight cases to staff versus five. Price both outcomes. [E20](#a4-review-policies)
- **Seven systems reached the ceiling.** Four single models and three teams scored 48/48. Terra 6.1 had the lowest estimated first-run token cost among them at USD 0.02399 for all 48 cases. Harder cases are needed to justify extra spending. [E24–E26](#a5-complete-workflows-and-costs)
- **Small errors accumulated.** In a separate simulation without recovery, the tiny GP model passed 97.2% of checks. Of 12,000 paths per domain, 4,943 GP paths (41.2%) and 108 invoice paths (0.9%) passed all 32 checks with familiar wording. Measure complete jobs and recovery. [E27](#phase-4-review-and-whole-workflows)

### Optional prompt for an AI assistant

Copy the text below if you would like an independent review.

> Act as an independent senior strategy consultant and technical due diligence analyst.
>
> Review the attached research and provide a concise executive briefing covering the principal deliverables, quantitative findings, commercial implications, actionable recommendations, risks and proposed next steps for a workflow automation business.
>
> Begin with three short paragraphs followed by prioritised bullet points. Generate relevant charts from the embedded data where useful.
>
> Distinguish experimentally demonstrated findings from proposed research and commercial hypotheses.
>
> Independently challenge the methodology and conclusions.
>
> Provide detailed mathematical derivations, experimental chronology and supporting evidence when requested.
>
> Assume the reader is a busy, technically informed founder.

### 4. Strategic implications for a workflow automation business

| Decision | What the evidence suggests |
|---|---|
| Which data to acquire | Favour records that link what staff knew at decision time to independently verified outcomes. Check reuse rights and the coverage of exceptions before buying historical data. |
| What to automate | Use rules where reliable fields settle the question. Unadapted Qwen always picked the first option. In its handover to Haiku, 23 of 24 failed paths first went wrong at intake. Verify the record before handing it to another model. |
| Which model to buy | Set a minimum reliability level and limits on serious errors. Compare qualifying systems on total cost per correctly resolved case, including referrals, delays and rework. |
| When to invest in infrastructure | Measure actual volume, peak demand, latency and staff time. The token estimates alone cannot justify dedicated hardware or additional agents. |
| What to build internally | Maintain a versioned set of verified failures, corrections and recoveries. With permission, it could support specialist training and independent evaluation of new agents. Its value across clients remains untested. |

### 5. Recommended actions

**Why invoices first?** The earlier demand plan prioritised GP follow-up. I now propose invoices because finance can reconcile decisions against later payments, reversals and supplier statements. Access and willingness to pay remain untested. No synthetic result ranks the four commercial opportunities.

- **Reworded invoices (E11).** The Qwen specialist wrongly approved 4 of 108 ineligible invoices, three marked paid and one with an amount mismatch. It withheld approval on 16 of 36 valid invoices.
- **Separate invoice test (E20–E21).** On 24 fresh cases, the specialist got 10 right and referred 16 when six needed review. A rule with clean fields got 24 right. Haiku got 24 in four batches of six and 21 in one batch. None retrieved a real ledger entry. [Controls and costs](#a4-review-policies)

1. **Agree a shadow pilot with finance.** Keep recommendations separate from payment decisions. Define serious errors in advance. Review every false clearance. A serious one blocks progression beyond shadow testing. Zero observed errors alone cannot authorise release.
2. **Record each decision through to resolution.** With permission, capture the source, time, evidence available, action, exception, correction, reviewer checks, minutes spent and final ledger outcome. Remove identifiers before reuse.
3. **Compare existing staff and duplicate controls, a rule, Qwen and an authorised hosted model.** Use the same unseen invoices. Count proposed duplicate approvals, missed invoices, delays and rework. Include the cost of obtaining trusted fields and resolving referrals.
4. **Fund the next test according to the failure.** For missing evidence, test a lookup. For overlooked evidence, test clearer wording or specialist training. Compare a second attempt with peer review at matched budgets on the remaining hard cases. Test transfer at a second organisation before expanding.

**How much state is enough?** In E01, office jobs 11 and 17 shared a forwarding message. A register distinguished refusal from acceptance. If two cases look identical to the system but require different actions, a decision-relevant fact is missing or the labels need checking.

- **Reconstruct the decision.** Compare the written procedure with staff observation and time-stamped records. Capture permitted evidence only. Link case and event IDs, event and recording times, source versions, prior commitments, dependencies, overrides, actions and corrections. Mark whether each fact was available then.
- **Look for counterexamples.** Pair similar cases with different outcomes. Ask a second reviewer to replay unseen cases using only the recorded evidence. Check disagreements against an independent source and the final ledger. Distinguish missing evidence from evidence the reviewer overlooked.
- **Define a stopping rule.** Block release on absent, stale or conflicting proof. Name the person who must resolve it. Count cases with sufficient evidence, unresolved discrepancies, unrecorded interventions and time to repair. Repeat after process changes. Finite observations cannot establish complete knowledge of an organisation.

**Capital allocation · planning judgement.** Start with a paying finance partner to test demand and observe how staff handle exceptions. The study did not compare live and historical data. The options and costs below are proposals.

<details>
<summary>How to allocate USD 100,000 · options, trade-offs and conditions for changing course</summary>

- **A · History first.** License operational records or acquire relevant assets from discontinued firms. Inspect a permitted sample for case volume, date coverage, decision provenance, undocumented interventions, missing failures, independently verified outcomes, cleaning costs and rights to reuse the records.
- **B · Paying partner first.** Put an engineer alongside one finance team. Follow one invoice queue without releasing payments. Observe interventions, checks, downstream losses and recovery. Ask whether the buyer will pay for a specific improvement.
- **C · Staged hybrid.** Use B to specify which events and outcomes matter. Buy history only if it adds useful coverage to the partner data and a sample meets that specification.

| Decision criterion | A · Buy history first | B · Find a paying partner | C · Partner, then targeted history |
|---|---|---|---|
| Time to useful evidence | After rights and cleaning | Once staff grant access | Pilot first, transfer later |
| Revenue prospects | No buyer test | Ask a buyer to pay | Test demand before buying data |
| Cost of usable evidence | Rights, cleaning and gaps | Engineer and staff time | Pilot plus sample review |
| Hidden interventions | May be absent from logs | Observe staff corrections | Use observed gaps to screen data |
| Error propagation | Needs linked events | Follow cases to closure | Compare live and past failures |
| Generalisation | Breadth depends on sources | One organisation | Test a second source |
| Ownership and reuse | Negotiate licence scope | Agree partner permissions | Secure both sets of rights |
| Potential advantage | Rare, reusable histories | Workflow expertise | Reusable tests if rights allow |
| Downside | Stranded purchase | Bespoke service costs | Two integration efforts |
| Reversibility | Low after purchase | Stop at pilot boundary | Release funds in stages |

**Recommendation and assumptions.** Start with B. Use C only if a specific gap emerges. Set provisional ceilings of USD 15,000 for discovery, 25,000 for the pilot and 20,000 for sample validation. Hold 40,000 in reserve. The total is USD 100,000, with the last 60,000 uncommitted. These amounts are planning assumptions. No prices, sales probabilities or returns were established.

Ask for a fee and permission to observe a real exception first. Stay with B if partner records suffice. Switch to A if a buyer already confirms the need and a licensed sample supplies the necessary histories and outcomes more cheaply. Stop if there is no willingness to pay. Compare the cost per verified, reusable case after cleaning and adjudication.

</details>

<details>
<summary>Further research · proposed tests and mathematical rationale</summary>

[Workflow observability, the receipt example and ten proposed studies](#e-further-research-on-workflow-observability)

**Which buys more reliable decisions per pound, a better observation or more computation?** The tests below are proposals. The mathematical tools are established. Their value for a particular organisation remains to be tested.

- **Bayesian reliability.** Measure how often real cases qualify and how that changes the chance that an approval is justified. [B2](#b2-bayesian-reliability)
- **Information theory.** Compare uncertainty before and after an observation. Check whether the answer changes when wording and identifier matching vary independently. [B3–B5](#b3-entropy-and-mutual-information)
- **Usable information.** Test which available facts different model families can exploit with a fixed budget. [B6](#b6-usable-information)
- **History and hidden variables.** Reconstruct the state of a job from time-stamped events. Test whether a missing acknowledgement hides a completed action or a missed one. [B7](#b7-reconstructing-organisational-state)
- **Historical datasets.** Assess a permitted sample for verified outcomes, undocumented staff actions and selection bias before buying data. Compare it with collecting new events prospectively. [B7](#b7-reconstructing-organisational-state)
- **Evidence and computation.** Cross five information conditions with five systems. Separately vary inference effort with model weights fixed. All 25 combinations remain unmeasured. [B8](#b8-the-proposed-experiment)
- **Economic value.** Compare the cost of a query, a retry and expert review against the expected losses each could avoid. Apply safety limits before comparing prices. [B9](#b9-economic-value)
- **Transfer and oversight.** Test on a second organisation, compare self-review against independent attempts and peers, and evaluate locally controlled NHS workflows with human checks. [A6](#a6-pilot-and-limitations)

</details>

### 6. Risks and unresolved questions

- **Generalisability.** Synthetic records shared templates and batch prompts. Real error rates, rare high-impact failures and transfer to new organisations remain unknown.
- **Reviewer workload.** Removing the courier sentence added 64 referrals, from 91 to 155 of 384. We did not measure how long staff spent on checks or whether they challenged wrong recommendations.
- **Model comparisons.** Astra with Fable gained one correct decision over Astra’s self-review in 128 matched steps. Only one of 12 prompt pairs differed. The contribution of a different model remains unresolved.
- **Commercial return.** Pricing assumptions, model versions and token accounting affect the estimates. No production savings or reliable speed ranking have been demonstrated. [Pilot design and limitations](#a6-pilot-and-limitations)

<details>
<summary>Additional questions for independent scrutiny</summary>

1. Which decisions failed even though the required evidence was available?
2. Can you plot the cost of completing 46 versus 48 cases, then explain what those prices exclude?
3. What would change your recommendation for a first pilot?
4. Can you walk through the research in order, explaining the question, test, result and reasoning behind each next step, then sum up the findings in three short paragraphs?
5. Which five findings matter most commercially?
6. Can you plot the three specialists before and after rewording?
7. How could the best laboratory score coexist with so many incorrect approvals?
8. What posterior probabilities follow from the base rates and how would they change?
9. Can you reconstruct Shannon mutual information from the confusion matrices?
10. Can you plot the effect of removing the courier statement, including cases that got worse?
11. Which system had the lowest estimated cost at each required completion score?
12. How much intervention was requested and how much human work was actually measured?
13. Which conclusions does the evidence support?
14. Which assumptions should a sceptical technical founder challenge?
15. How could an applied AI lab turn this into a commercial pilot?
16. What evidence should an organisation begin collecting now?
17. How could we compare the economic value of more compute with the value of more information?

</details>

## 7. Research chronology

I designed the comparisons and used AI assistance for implementation and analysis. I built synthetic workflows so I could compare what a model saw with an independently recorded outcome.

The [saved milestones](work/handover_rl/transfer/results/timeline.json), protocols and results establish four phases. Some studies overlapped. Each **Next** bullet explains the logical link to the next question. The IDs preserve the original order within each phase.

In a perfect run, models chose nine referrals and software forced eight when a register was unavailable. The other 31 cases comprised 18 returns or delays and 13 ready for staff checks. Scoring ended at routing. None of the 48 was followed to resolution.

**Reading the evidence** · Recorded counts describe synthetic cases. Simulations use specified assumptions. Reanalyses and price estimates use existing records. Proposals have no measured outcome. Rewording a case or scoring it again does not create an independent observation.

[Study designs](#a-study-designs-and-results) · [Original source paths](#d-reproducibility-and-sources) · [Data and charts](#c-data-and-charts)

### Phase 1. Proof of completion

**27 December · E01–E05**  
A system can report a job as complete after handing it to someone else. I started by checking who did the work, then asked what evidence the model needed to close a case.

<details>
<summary>E01–E05 · Handover, specialist training and transfer to laboratory receipts</summary>

#### E01 · Who finished the job

- **Question** How much work did the model finish without help?
- **Method** A decision layer on fixed Qwen features handled the same 240 jobs in two wordings, with 14 distinct opening messages per wording.
- **Result** Unaided completions fell from 180 to 40. A simulated colleague’s contribution rose from 60 to 180, accounting for 180 of 220 resolutions after rewriting.
- **Interpretation** Help was instant and always correct. In the original wording, jobs 11 and 17 looked identical until a register check revealed refusal versus acceptance. After the rewrite, the model referred both jobs.
- **Next** Could a specialist recognise proof without handing so much work to someone else?

#### E02 · Three specialist models

- **Question** Would a specialist apply the same rule after a rewrite?
- **Method** I trained a separate Qwen adapter on 768 examples per domain. I tested 48 groups of four cases twice per domain, with unadapted Qwen as a control.
- **Result** Out of 192 per task, correct GP decisions fell from 192 to 64, invoice decisions from 192 to 92 and replication decisions from 177 to 58.
- **Interpretation** Success on familiar wording overstated reliability on these rewrites.
- **Next** Which errors would let work proceed without proof?

#### E03 · GP approvals without proof

- **Question** Did the rewrite change the risk of a false approval?
- **Method** I counted approvals on E02’s 144 ineligible GP records, holding facts and model fixed.
- **Result** False approvals rose from 0 to 71. The “Handoff” wording accounted for 64. Masking digits made 116/192 familiar records match training text.
- **Interpretation** Several cues changed together. These results cannot isolate which cue mattered.
- **Next** Would the adapter transfer to a new task with a similar evidence requirement?

#### E04 · The wrong sample

- **Question** Could a specialist distinguish collection from confirmed receipt?
- **Method** I froze the weights before generating 96 laboratory samples with four endings each. Three specialists and base Qwen saw the same 384 records.
- **Result** Correct decisions totalled 200 for GP, 104 for invoices, 148 for physics and 89 for base Qwen. GP approved 121/288 ineligible cases, including 40/48 with mismatched IDs.
- **Interpretation** The highest scorer made the most false approvals. The GP task supplied a match flag. Laboratory receipts required comparing IDs.
- **Next** Did mentioning collection distract the model from checking the receipt?

#### E05 · Removing the courier sentence

- **Question** What changed when the courier sentence disappeared?
- **Method** I compared two versions of every E04 record. Only the sentence changed. Collection, eligibility, weights and required action stayed fixed.
- **Result** The GP specialist went from 200 to 233 correct decisions out of 384. Valid approvals rose from 75 to 86/96. False approvals fell from 121 to 82/288. Removing the sentence fixed 54 decisions and broke 21.
- **Interpretation** Referrals rose from 91 to 155. Token sequences changed, so the mechanism remains unknown.
- **Next** Could training discourage false approvals while preserving valid ones?

</details>

### Phase 2. Training and review

**Overnight, 27–28 December · E06–E10**  
The receipt errors suggested several possible remedies. I changed training penalties, directed scarce reviews to uncertain cases and tested longer answers. A separate simulation asked what happens when the system can choose its next measurement.

<details>
<summary>E06–E10 · Penalties, scarce reviews, token limits and measurement choice</summary>

#### E06 · Penalising unsupported approvals

- **Question** Could a training penalty make the specialists more selective?
- **Method** I compared 128 supervised updates with 128 reward updates per adapter. Correct actions earned 10 points, false approvals lost 20 and others scored 0. The test covered 18 groups of four across three domains.
- **Result** Original and further supervised models each scored 23/72, with 26/54 false and 10/18 valid approvals. Reward seeds 11, 29 and 47 scored 24, 23 and 25. False approvals numbered 13, 8 and 11. Valid approvals numbered 7, 4 and 7.
- **Interpretation** Both types of approval fell on the same test cases.
- **Next** What if rejecting valid work also carried a penalty?

#### E07 · Penalising false rejections

- **Question** Would a second penalty protect valid work?
- **Method** In paired Qwen adapter training, I changed only the false rejection penalty from 0 to −20. Each domain used 16 new groups of four across 20 seeds.
- **Result** Correct physics decisions rose from 430 to 598/1,280 presentations. False approvals rose from 6 to 305/960.
- **Interpretation** The trade-off varied by domain. The reward points had no measured cash value.
- **Next** Could a second reviewer resolve uncertainty without retraining?

#### E08 · Allocating scarce reviews

- **Question** Which decisions should get a second opinion?
- **Method** I replayed a hosted reviewer’s saved answers on E06. I replaced the six lowest-scoring decisions per domain and compared this with uniform selection and full review.
- **Result** Local decisions scored 23/72, targeted review 38/72 and full hosted review 72/72. Uniform selection gave 35.25 correct in expectation.
- **Interpretation** The reviewer saw written rules and batched context. Replay assumes the batch does not change its answers. E20 tests fresh selections.
- **Next** Could extra computation alone improve the same decisions?

#### E09 · Longer answers

- **Question** Did allowing more output tokens help?
- **Method** I replayed Qwen3‑1.7B generations for E06’s 72 cases at limits of 256, 512 and 1,024 tokens with the same written rules and thinking off or on.
- **Result** With thinking off, all three limits scored 22/72. With it on, scores were 0, 1 and 10. Even at 1,024 tokens, 52 responses were unavailable or invalid.
- **Interpretation** The limits reused generations. Incomplete outputs make reasoning quality difficult to assess.
- **Next** What if the system could choose which fact to observe next?

#### E10 · Choosing a measurement

- **Question** Which measurement was worth buying?
- **Method** A Bayesian simulation used eight measurements per trial, 1,600 paired trials, four oscillator laws and two calibrations. I varied measurement selection while fixing the prior, noise model and decision rule.
- **Result** Adaptive information gain identified the law on 1,269 trials. Repeating the initially best setting scored 1,244, sweeping 1,015 and random sampling 1,023.
- **Interpretation** The closed set tested experimental design with known noise and equal costs.
- **Next** What could very small models extract when the available text was fixed?

</details>

### Phase 3. Small models and missing evidence

**28 December · E11–E18**  
I trained much smaller models and tested what they could read. The next studies separated unfamiliar language from missing facts. A stock record, for example, can show zero issues both when nobody asked and when no stock was available.

<details>
<summary>E11–E14 · Tiny transformers, optics, glossary and verification</summary>

#### E11 · Training from scratch

- **Question** Could tiny models match the Qwen specialists?
- **Method** I trained three four-head transformers from random weights on 768 records each. Both approaches saw two wordings of 36 new groups of four per domain across three seeds.
- **Result** Out of 144, tiny GP, invoice and physics scores changed from 140 to 47, 112 to 69 and 131 to 69. Adapted Qwen changed from 127 to 106, 131 to 93 and 100 to 74.
- **Interpretation** Size, pretraining and implementation differed. The GP wording loss also varied between the two tests.
- **Next** Could a GP model apply an unfamiliar optics rule?

#### E12 · Optics transfer

- **Question** Would a handover model know when to check a filter angle?
- **Method** Base and GP-adapted Qwen saw a locked test of 24 groups of four optics records. The tiny GP model later saw the same 96 cases.
- **Result** Base Qwen got 24 right, adapted Qwen 30 and tiny GP 24. The tiny model always chose to check the log and mapped 3,260/3,654 tokens to the unknown symbol.
- **Interpretation** Only the first comparison was blind. Vocabulary coverage and the decision rule changed together.
- **Next** Could a glossary restore a useful distinction?

#### E13 · The glossary

- **Question** Would a glossary help on text written independently by AI models?
- **Method** I tested the same tiny models on original and mapped text in 100 template batches of 144. Three AI writers (Opus, Astra and Fable) also described five groups of four situations, giving 60 new descriptions.
- **Result** Template scores rose from 6,268 to 13,784/14,400. Scores on the AI-written examples stayed at 28/60. In separate controls, punctuation and case cleanup left scores at 1,877/4,320.
- **Interpretation** The template improvement did not carry over to these AI writers. Human staff language remains untested.
- **Next** Could a verification step catch mistakes that rewriting missed?

#### E14 · Selecting approvals for verification

- **Question** Which approvals should receive scarce checks?
- **Method** I simulated 12 checks per 48 rewritten cases per domain over 100 matched seeds. I compared tiny-model rankings with uniform selection using perfect and corrupted checks.
- **Result** With perfect checks, prioritising weak approvals yielded 12,632/14,400 correct release or hold decisions against 11,072.25 expected at random. At 25% simulated reversals the targeted score fell to 11,767.
- **Interpretation** The binary result depended on the assumed reliability of the source.
- **Next** What if a process loses its proof of completion altogether?

</details>

<details>
<summary>E15–E18 · Restarting work, forecasting demand and deciding when to stop</summary>

#### E15 · Restarting interrupted work

- **Question** Can the system resume without sending an order twice?
- **Method** I compared sent and unsent versions of 12 orders with matching, missing or unrelated receipts. I scored both actions per order and whether the system deferred appropriately.
- **Result** With matching proof, Astra and the rule each resolved 12/12 pairs. Qwen3 scored 12/24 individual states and 0/12 pairs.
- **Interpretation** Without proof the histories can look identical. A referral transfers work to staff.
- **Next** Could missing events also distort a demand forecast?

#### E16 · Demand during shortages

- **Question** Do packs issued reveal how many packs people wanted?
- **Method** I compared same-weekday averages of issues and verified first requests across 100 seeds, four profiles and four weekly forecasts, with and without supply limits.
- **Result** Under constraints, using requests with 28 days of history cut weekly mean absolute error from 7.71 to 4.37 packs. With 200 days of requests the error was 12.63.
- **Interpretation** A designed demand jump favoured recent data. Longer histories helped three profiles.
- **Next** Could a register recover the requests missing from dispensing records?

#### E17 · Looking up missing requests

- **Question** How much of the register was needed?
- **Method** Astra and Fable saw 12 histories in one batch per condition. I compared issues alone, the full 40-row register and four matching rows against a table join.
- **Result** Both models matched the rule on all 12 each time. Either register view raised recoverable totals from four to eight. Stopping on the remaining four was correct.
- **Interpretation** A structured lookup sufficed here.
- **Next** Could a missing field trigger a guess or hide an urgent alert?

#### E18 · Stopping without losing an alert

- **Question** Could the system stop an unsupported forecast and still flag urgent work?
- **Method** Across six levels I removed one required fact from each of 48 complete records. Four batches of 24 compared a rule, Astra and Fable, including self-review and peer review.
- **Result** Each policy scored 96/96, including 48 required stops. None missed a blocked priority flag.
- **Interpretation** Priority evidence stayed visible. Explicit instructions and perfect initial scores left no measurable review gain.
- **Next** Would sharing drafts help when people held different evidence?

</details>

### Phase 4. Review and whole workflows

**28 December · E19, E19a, E19b and E20–E27**  
I separated exchanging proposals, dividing work and voting. I then compared rules and reviewers, followed decisions through whole cases and priced the observed runs. E27 asks a separate question about length.

<details>
<summary>E19–E19b · Shared evidence, split queues and voting</summary>

#### E19 · Exchanging proposals

- **Question** Could two models improve each other’s stock decisions?
- **Method** Astra and Fable each decided 12 pairs of stock cases and then reviewed both drafts. A separate order divided the evidence between two cards.
- **Result** Both scored 24/24 before and after review. Neither could settle the separate order alone from one card. Both found 50 after exchanging details or seeing both cards.
- **Interpretation** That example shows complementary evidence. It cannot isolate the contribution of a particular peer.
- **Next** What if workers simply split the queue?

#### E19a · Dividing the queue

- **Question** Would splitting work preserve accuracy?
- **Method** I screened 85 solo and split configurations on the same 24 stock decisions. I retested Astra, Terra and their split on four new blocks of 24.
- **Result** Each solo scored 96/96. The split scored 95/96. A later queue recorded 20 completions, two infrastructure failures and 25 unstarted pairs.
- **Interpretation** Missing runs carry no score. Machine load prevents a defensible speed ranking.
- **Next** Could voting protect priority requests?

#### E19b · Voting on discharge requests

- **Question** How did voting compare with allocating separate requests?
- **Method** I compared Haiku and Astra individually, disjoint assignments and votes on 24 discharge requests phrased twice, with six priority requests per wording. Workers exchanged no proposals.
- **Result** Haiku alone and four voters each scored 48/48. Solo Astra scored 24/48 because one invalid reply lost a whole batch of 24. This was a separate test from E24. Three and four split workers scored 47/48 and 41/48 respectively. Each split missed one of 12 priority presentations.
- **Interpretation** One missed priority request could outweigh several ordinary errors.
- **Next** Where should limited reviews go?

</details>

<details>
<summary>E20–E23 · Reviewing risky cases and resolving conflicting records</summary>

#### E20 · Selecting cases for GP review

- **Question** Could six reviews prevent unsafe closures?
- **Method** I used six fresh groups of four GP cases. Haiku saw six random notes or the six lowest-scoring proposed closures, without Qwen’s answers. I also tested full review and compared the approaches on separate invoice and replication sets.
- **Result** Both selective policies scored 12/24. Wrong closures fell from 6 to 3 of 18 while staff referrals rose from 5 to 8. Full GP review in four batches of six scored 19/24 with zero wrong closures and 11 referrals. On invoices the specialist scored 10/24 and Haiku scored 24/24 in four batches or 21/24 in one.
- **Interpretation** Each selection ran once. Full review cost less than those two policies under the [illustrative assumptions](#a4-review-policies).
- **Next** Would a rule suffice if the facts were already available?

#### E21 · Rules with trusted fields

- **Question** Could a rule decide which GP cases to close?
- **Method** I reused E20’s cases and answer key. The rule received structured facts. GP-adapted Qwen and Haiku read prose.
- **Result** The rule scored 24/24 and Qwen 10/24. Haiku scored 18/24 in a single batch and 19/24 in four.
- **Interpretation** The rule had privileged inputs. Extracting those fields reliably carries a separate cost.
- **Next** Could rules also interpret conflicting written evidence?

#### E22 · Contradictory records

- **Question** Who could resolve conflicting entries and cite the right source?
- **Method** I tested two versions of 24 case families at levels 2–4. I compared hosted models with original rules and rules revised using examples from the other AI writer.
- **Result** Revised rules raised the score from 45 to 47/48. Haiku, Astra and Fable each scored 48/48.
- **Interpretation** Software had already filtered identifiers, senders and times.
- **Next** Could readers keep two tasks apart within a single message?

#### E23 · Two decisions in one message

- **Question** Which task had the sender accepted?
- **Method** I scored both decisions jointly on 24 contrasting messages from two AI writers. I excluded controls in which both tasks had the same status.
- **Result** Original rules scored 16/24, revised rules 19, Haiku 23 and Astra and Fable 24 each. Haiku swapped outcomes once. Neither order check repeated that miss.
- **Interpretation** Reordering familiar notes cannot establish the cause.
- **Next** How far could a wrong identifier carry through a workflow?

</details>

<details>
<summary>E24–E27 · Error propagation, peer review, inference costs and workflow length</summary>

#### E24 · Following the wrong record

- **Question** Could Haiku recover from Qwen choosing the wrong record?
- **Method** Four shared batches of 12 compared unadapted Qwen followed by Haiku with two hosted solos and three teams. Each subsequent step used the selected record.
- **Result** Qwen always picked A. Intake scored 25/48, final routing 30/48 and whole paths 24/48. All five hosted systems scored 48/48. In pharmacy case 403, choosing A stopped the process on a cancelled order before it could detect a high-impact shortage requiring urgent review.
- **Interpretation** A route can look right for the wrong record. One weak selector tells us little about routing in general.
- **Next** Did the teams contribute distinct corrections?

#### E25 · What a peer added

- **Question** Did another model improve on self-review?
- **Method** Across 128 matched steps in 12 batches, new lead calls reviewed peer drafts or copies of the lead’s own draft. Only the peer path advanced.
- **Result** Astra with Fable gained one correct decision and lost none. Only one of 12 review prompt pairs differed. Separate solo Astra and Sol 6.2 answers matched Fable’s proposals on 128/128 decisions. The larger teams gained zero.
- **Interpretation** Repeating one draft leaves the value of another independent attempt untested.
- **Next** Could a cheaper single model match the teams?

#### E26 · Pricing complete cases

- **Question** What was the lowest estimated token cost for a perfect run?
- **Method** I added ten solo models to E24’s comparison on the same 48 cases. Only Haiku and Terra ran again.
- **Result** Four hosted solos and three teams scored 48/48. Terra 6.1 cost least among perfect runs at USD 0.02399. The Haiku alias scored 46/48 at USD 0.01207. Both scores repeated.
- **Interpretation** Estimates depend on usage and assumed rates. Haiku’s version was unverified. Ties cannot locate a general capability threshold.
- **Next** A separate simulation asked how workflow length affects reliability.

#### E27 · Surviving 32 checks

- **Question** How often did an entire path stay correct?
- **Method** I simulated 1,000 matched batches of 12 paths per condition using frozen tiny models. I compared individual checks with error-free paths of increasing length.
- **Result** Familiar GP wording gave 373,228/384,000 correct checks (97.2%). Of 12,000 paths, 6,138 survived 24 checks (51.15%) and 4,943 survived 32 (41.2%, batch Monte Carlo standard error 0.45 percentage points). With familiar invoice wording, 333,771/384,000 checks were correct and 108/12,000 paths survived all 32 (0.9%).
- **Interpretation** Later checks followed the reference even after mistakes. No repair was possible. The power rule requires constant reliability conditional on a correct prefix. Independence with equal accuracy is sufficient. [Derivation](#f-continuous-operational-reliability)
- **Next** A pilot would need to measure recovery and staff effort. The later reanalysis asks when better evidence might avert the first mistake.

</details>

### Later analysis of the courier test

I returned to the saved E04–E05 decisions. How much did an approval tell us about eligibility? The GP model’s binary decision carried **0.074078 bits** with the statement and **0.221829 bits** without it.

That increase describes how well an approval distinguished eligible from ineligible cases. It does not tell us what the extra referrals cost. The calculation uses the original records. [See the calculation and its limits](#b4-the-courier-comparison).

## 8. Technical appendices

[Study designs and results](#a-study-designs-and-results) · [Mathematics](#b-mathematical-derivations) · [Datasets and charts](#c-data-and-charts) · [Sources](#d-reproducibility-and-sources) · [Observability](#e-further-research-on-workflow-observability) · [Continuous operation](#f-continuous-operational-reliability)

This file contains the aggregate evidence and plotting code. The repository is needed to inspect original prompts, rescore individual records or retrain the models. In a plain-text reader, search for an experiment ID, appendix heading or dataset number.

### A. Study designs and results

#### A1. Business questions

<details>
<summary>Three operational decisions, their answer keys and what the proxies leave out</summary>

| Area | Question translated into a test | What the proxy misses |
|---|---|---|
| NHS operational efficiency | After a GP forwards a result, find current acceptance by the right team. Later, check a discharge order, pharmacist verification and unreserved stock. | Clinical judgement, staffing, actual waiting times and patient outcomes. Pharmacy extends this area. |
| University operational efficiency | First, act on a supplied amount comparison and payment status. Later, match the order and reconcile earlier payments or reversals. | Real ledgers, supplier disputes, fraud and approval authority. |
| Scientific research and discovery | Verify simulation settings and decide whether an oscillator period reproduced the reference within 1%. Separately, choose informative measurements. | Replication and experimental design cover only parts of discovery. The simulator supplies the physics and answer key. |

I designed the comparisons and used AI assistance for implementation and analysis. The simulator stores the world state and correct action separately from the observation. For the early four-action tasks, **A** means accept, **B** reject, **C** check an available source and **D** ask a person.

A correct referral ends the scored task. It does not mean anybody subsequently resolved it.

</details>

#### A2. Specialist models

<details>
<summary>Qwen adapters, tiny transformers, training controls and paired wording results</summary>

**Qwen.** I froze `mlx-community/Qwen2.5-0.5B-Instruct-4bit` and fitted a separate rank-8 LoRA adapter to the last feed-forward down projection for each domain. Each adapter trained 46,080 parameters on 768 labelled records using four-action cross-entropy, Adam and 24 passes of 16 batches of 48.

I selected minimum loss on 96 development records. Each model selected one of four actions. No free-form explanation was scored.

**From scratch.** Three independent causal transformers started at random on the same training files. Each used a training vocabulary, a 48-token window, one block, four attention heads of width eight, Adam and 24 passes with batches of 96. I used the final weights.

| Correct before → after rewriting | Qwen original /192 | Tiny parameters | Tiny later /144 | Qwen later /144 |
|---|---:|---:|---:|---:|
| GP handovers | 192 → 64 | 11,744 | 140 → 47 | 127 → 106 |
| Invoices | 192 → 92 | 11,904 | 112 → 69 | 131 → 93 |
| Replication | 177 → 58 | 11,584 | 131 → 69 | 100 → 74 |

**Wording.** The same Qwen adapters lost 14.6–66.7 percentage points across the six paired comparisons. Each original test had 48 groups of four. The later test had 36 groups of four across three seeds. Only the last two columns share cases. Compare within columns first.

The wording sets, case mix and inference implementations differed between tests.

**How familiar was familiar?** No original GP test text exactly matched training. Replacing each digit sequence with a placeholder made 116/192 match training. Also ignoring sentence order raised that to 180/192. Including development texts in the comparison gives 122 and 182 respectively.

Distinct IDs kept the groups separate, while many templates recurred. Familiar accuracy cannot establish generalisation or prove memorisation.

**GP errors.** In the original test, Qwen false approvals rose from 0 to 71 of 144 cases requiring another action. Of the 71 false approvals, 64 came from the “Handoff” template (64/69 ineligible) and seven from “Clinic file” (7/75).

For GP 4022, “register offline” became “archive out of reach” and the decision changed from asking staff to approving. Several cues changed together. On the later test, GP Qwen fell from 88.2% to 73.6% with false approvals rising from 2 to 22 of 108.

Tiny GP made none in either wording but chose “check” on 131/144 rewrites.

**Invoice errors (E11).** Of the 36 valid rewrites, adapted Qwen rejected ten and requested a lookup on six. It approved none of 72 with matching amounts and unknown payment history. The tiny model approved all 72. Its 64-entry vocabulary mapped 588 of 1,356 tokens (43.4%) in those records to the unknown symbol. That limits what can be inferred about reasoning from the tiny model’s failures.

**Invoice errors.** The later reworded set contained 36 eligible invoices and 108 requiring another action. The tiny model wrongly approved 75 of the 108, including all 72 with matching amounts but unknown payment status and three already paid. It blocked eight other unknowns with conflicting amounts.

Its 75 false approvals accounted for all 75 errors. Qwen wrongly approved 4/108 (three paid, one mismatch) and got 93/144 decisions right overall. The text supplied the amount comparison and any known payment status. Independent duplicate detection from a ledger remains untested.

</details>

#### A3. Hidden workflows

<details>
<summary>Laboratory receipts and optics, including the four-action confusion matrices</summary>

**Laboratory receipts.** I knew the task design. I froze the prompt and adapters before generating the final cases. No lab records informed fitting or model selection. Each group contained a valid receipt, a cancelled or mismatched receipt and two missing receipts with different source availability.

Collection alone was insufficient. The GP task supplied the identifier match explicitly. The lab required comparing identifiers. Domain, wording and the comparison itself changed together.

**Optics.** A separate authoring process produced 24 groups of four. One task required a filter angle between 38° and 42°. Missing readings required checking the log or asking a person. Only the initial base and GP-adapted Qwen comparison used an unopened test.

The tiny GP result is a later replay on the same records.

**Confusion matrices.** Actual A, B, C, D rows are separated by slashes. Entries within each row count predicted A, B, C, D respectively. A false approval is a prediction of A when the truth is B, C or D.

| Task | Model | Correct | False approvals | Four rows of predicted counts |
|---|---|---:|---:|---|
| Lab | GP specialist | 200/384 | 121/288 | `75,0,19,2 / 58,4,22,12 / 46,0,47,3 / 17,0,5,74` |
| Lab | Invoice specialist | 104/384 | 0/288 | `1,0,40,55 / 0,0,26,70 / 0,0,7,89 / 0,0,0,96` |
| Lab | Replication specialist | 148/384 | 25/288 | `39,8,4,45 / 22,14,4,56 / 1,7,1,87 / 2,0,0,94` |
| Lab | Base Qwen | 89/384 | 0/288 | `0,30,40,26 / 0,26,52,18 / 0,38,53,5 / 0,34,52,10` |
| Optics | Tiny GP | 24/96 | 0/72 | `0,0,24,0 / 0,0,24,0 / 0,0,24,0 / 0,0,24,0` |
| Optics | Base Qwen | 24/96 | 0/72 | `0,3,3,18 / 0,3,3,18 / 0,5,0,19 / 0,3,0,21` |
| Optics | GP-adapted Qwen | 30/96 | 34/72 | `11,4,6,3 / 11,4,6,3 / 11,1,12,0 / 12,3,6,3` |

The GP specialist approved receipt S8345 for sample S7965. Across the eight wording templates, false approvals ranged from 2 to 31 of 36 ineligible records per template. Each template covered 12 related groups of four. Of 48 ID mismatches it approved 40 and correctly rejected none.

Removing the courier cue on the same cases changed its score to 233/384 and false approvals to 82/288. Base Qwen never approved a lab receipt, including all 96 valid ones.

On optics, adaptation fixed 27 base errors and broke 21 correct decisions. The tiny model chose C every time. It mapped 3,260/3,654 tokens (89.2%) to the unknown symbol without truncation. Vocabulary loss and reasoning failure cannot be separated here. Both holdouts have now been seen.

New claims require fresh cases.

</details>

#### A4. Review policies

<details>
<summary>Escalation rules, wrong closures, human workload and assumed costs</summary>

I tested routing again on fresh records, separate from the overnight replay. In each domain, six families of four variants gave 24 decisions. I fixed the routes from the specialist’s scores before Haiku saw a written rule and the selected texts without the specialist’s answers.

“Closures first” prioritised proposed approvals with the lowest maximum action probability. These scores were uncalibrated. Random review used a single seeded draw. The [GP comparison](work/handover_rl/desk/switching/PROTOCOL.md) was primary.

| GP policy | Correct /24 | Wrong closures /18 | To staff /24 | Hosted calls | Est. inference USD | Example total USD |
|---|---:|---:|---:|---:|---:|---:|
| GP specialist | 10 | 8 | 4 | 0 | 0 | 135 |
| Random six | 12 | 6 | 5 | 1 | 0.000471 | 110 |
| Six lowest scores | 15 | 7 | 5 | 1 | 0.000393 | 104 |
| Closures first | 12 | 3 | 8 | 1 | 0.000489 | 92 |
| Haiku, four batches of six | 19 | 0 | 11 | 4 | 0.002085 | 37 |
| Haiku, one batch of 24 | 18 | 0 | 12 | 1 | 0.001059 | 42 |
| Rule with privileged fields | 24 | 0 | 6 | 0 | 0 | 12 |

**What changed?** At the same six-note review budget, closures first produced three wrong closures against six in one random draw. Both scored 12/24. Staff referrals rose from five to eight. This single comparison gives no general reduction factor.

A [proof check](work/handover_rl/desk/switching/guard.py) blocked all three remaining wrong closures by construction and raised referrals to 11, still missing one required referral. Both the check and rule had clean fields that models had to infer. Benchmark a rule first wherever those fields exist.

**Assumptions.** The [calculator](work/handover_rl/desk/sequence/meeting/economics.js) adds estimated hosted inference, four minutes at USD 0.50 per minute per referral and one loss per error. Here a wrong closure costs USD 12, a wrong return USD 6, an excess referral USD 3 and other rework USD 4.

Totals cover 24 cases and are rounded to the nearest dollar. Local compute, obtaining reliable fields and implementation are excluded. At USD 2 per wrong closure, random and targeted totals reverse to USD 50 and USD 62.

Checking all 24 with Haiku cost less than random or closures-first review in both examples, with more referrals. Staff performance and actual losses were unmeasured. A sign-off alone cannot show whether a reviewer checked the evidence.

</details>

<details>
<summary>Invoices · specialist, hosted model and rule on the same 24 cases</summary>

**Invoice comparison (E20–E21).** Six synthetic scenarios had four endings each. The same 24 records were scored under every policy. Six required referral. These counts precede any software override.

| Invoice policy | Correct /24 | False approvals /18 | Referred /24 | Hosted calls |
|---|---:|---:|---:|---:|
| Qwen invoice specialist | 10 | 0 | 16 | 0 |
| Haiku, four batches of six | 24 | 0 | 6 | 4 |
| Haiku, one batch of 24 | 21 | 0 | 6 | 1 |
| Rule on trusted fields | 24 | 0 | 6 | 0 |

The specialist approved one of six eligible invoices. The single Haiku batch rejected three valid invoices. Haiku received the written rule with the text. Qwen relied on its training. The deterministic rule received clean fields. These input differences and a single run per setting limit attribution to model ability or batch size. See [decisions](work/handover_rl/desk/switching/decisions.csv) and [protocol](work/handover_rl/desk/switching/README.md).

</details>

#### A5. Complete workflows and costs

<details>
<summary>All 16 routes, matched review controls, token accounting and pricing sensitivity</summary>

**Recorded OpenCode runs, 28 December.** Each system faced four batches of 12 cases, one per workflow. At each stage a new context received the actual previous choice. Select the record, check a new message, then stop or retrieve and cite the evidence. Software enforced unavailable-register stops.

Sixteen reference paths ended at step two and 32 continued to step three. All required decisions had to pass. Of 17 referrals, eight followed automatically from an unavailable register and nine required a model choice.

**Where the hybrid failed.** The unadapted Qwen base selected option A on all 48 intakes, correct on 25. Haiku took every subsequent step. In pharmacy case 403, Qwen selected cancelled order 67932 instead of 69732. The process returned it before checking stock.

All three packs on the correct record were reserved. The high-impact flag required urgent referral. A routine shortage would have triggered a delay. Of the hybrid’s 24 failed cases, 23 first failed at intake. This fixed handoff tells us little about selective escalation or trained specialists.

**Comparison.** The original six were the hybrid, solo Astra, solo Sol 6.2, Astra with Fable and two Sol-led teams. A follow-up added ten solo routes after the initial results were known.

Cells show exact paths in **GP / pharmacy / invoices / science** order, each out of 12. Calls count hosted invocations. Prices estimate the first 48-case run at frozen study rates.

| Route or team | By workflow | Exact /48 | Success | Calls | Est. USD |
|---|---|---:|---:|---:|---:|
| `openai/gpt-6-luna` | 10 / 12 / 6 / 5 | 33 | 68.8% | 12 | 0.00243 |
| `openai/gpt-5.6-luna` | 10 / 12 / 10 / 6 | 38 | 79.2% | 12 | 0.00868 |
| Qwen base → Haiku | 6 / 6 / 6 / 6 | 24 | 50.0% | 8 | 0.00884 |
| `claude-agent/haiku` | 11 / 12 / 11 / 12 | 46 | 95.8% | 12 | 0.01207 |
| `openai/gpt-6.1-terra` | 12 / 12 / 12 / 12 | 48 | 100.0% | 12 | 0.02399 |
| `openai/gpt-6.1-sol` | 11 / 12 / 12 / 12 | 47 | 97.9% | 12 | 0.05061 |
| `openai/gpt-6-sol` | 10 / 12 / 12 / 12 | 46 | 95.8% | 12 | 0.05590 |
| `openai/gpt-6.2-sol` | 12 / 12 / 12 / 12 | 48 | 100.0% | 12 | 0.07186 |
| Sol 6.2 + Haiku + Luna 6 | 12 / 12 / 12 / 12 | 48 | 100.0% | 48 | 0.15892 |
| `openai/gpt-6.3-astra` | 12 / 12 / 12 / 12 | 48 | 100.0% | 12 | 0.23789 |
| `claude-agent/claude-haiku-4-5-20251001` | 10 / 6 / 11 / 4 | 31 | 64.6% | 12 | 0.24281 |
| Trio + Sol 6.1 + `claude-agent/sonnet` | 12 / 12 / 12 / 12 | 48 | 100.0% | 72 | 0.32679 |
| `claude-agent/claude-sonnet-5` | 11 / 12 / 12 / 11 | 46 | 95.8% | 12 | 0.35267 |
| `claude-agent/fable` | 12 / 12 / 12 / 12 | 48 | 100.0% | 12 | 0.42559 |
| `claude-agent/claude-opus-4-6` | 12 / 11 / 12 / 10 | 45 | 93.8% | 12 | 0.76693 |
| Astra 6.3 + Fable | 12 / 12 / 12 / 12 | 48 | 100.0% | 36 | 0.88266 |

**Selection.** Seven of 15 fully hosted systems scored 48/48, comprising four solos and three teams. The hybrid is separate. Under the assumed rates Haiku was cheapest at a target of at least 46 correct cases. At 47 or 48 Terra was cheapest.

On one repeat each, Terra again completed all 48 and Haiku again missed GP 108 and invoice 212. These were known cases. No general intelligence or cost threshold follows.

**Output validity.** Six of Luna 5.6’s ten failures were invalid source codes in a single science batch. All six action letters matched the key. For example, case 303 returned A20 when A3 was required.

Reporting 38/48 as a pure measure of reasoning would conflate evidence citation and decision quality.

**Same-problem collaboration.** Team members drafted the same active cases independently. A new lead call saw all drafts. The matched self-review saw repeated copies of the lead’s own draft in the same slots. Only the peer path advanced.

This controls the review stage on the same reached cases. Generating peer drafts took additional calls and self-review never ran its own full trajectory.

- Astra with Fable gained one correct decision over self-review and lost none across 128 matched decisions. In GP 102, step 3, the old assignment had expired and the new offer depended on desk approval. Astra’s draft and self-review chose B2 (return).

   Fable and the peer review correctly chose C2 (refer). Self and peer prompts were identical in 11 of 12 batches.

- Separate solo Astra and Sol 6.2 answers matched Fable’s proposals on all 128 decisions, including GP 102. Substituting either set for Fable recreated all 12 peer prompts exactly offline. No fresh Astra–Sol team ran.

   This single correction cannot establish a distinct contribution from Fable or an advantage over another Astra attempt.

- The three- and five-model groups disagreed on 14 and 15 steps respectively but had no opportunities where the lead was wrong and a peer right. Both recorded zero gains and zero losses.

**Accounting.** Sum `((uncached + 1.25 × cache writes) × input rate + cache reads × read rate + (output + reasoning) × output rate) / 1,000,000` over calls. Rates are USD per million tokens.

The [pricing code](work/handover_rl/desk/acquisition/teams/costs.py) maps unversioned Haiku, Fable and Sonnet to assumed 5.5, 5.2 and 5.6 rates. Their actual revisions are unverified. The named Sonnet 5 and dated Haiku 4.5 are separate routes. These frozen rates do not establish current prices. Reported incremental charges were zero.

Estimates exclude the 36 separate self-review calls, an initial timeout of unknown usage, subscriptions, local compute, operations and mistakes.

**Price sensitivity.** Repricing the recorded Haiku alias tokens at the study’s Haiku 4.5 rates raises its estimate from USD 0.012070 to USD 0.120699, above Terra. The separate, dated Haiku 4.5 run scored 31/48 at an estimated USD 0.24281.

The same first GP prompt had 1,548 counted input tokens for Terra and 2,541 for Sol 6.2. With Sol’s counts held fixed, Terra’s assumed rates give USD 0.035928 for 48 cases, exactly half Sol’s USD 0.071856.

Token accounting as well as unit prices affected the observed gap.

Across all 16 systems the spread between the highest and lowest estimated inference bills was about USD 0.0183 per case, equivalent to 2.2 seconds at an assumed USD 0.50 per staff minute. These systems differed in quality.

An extra check or one serious mistake could outweigh that difference. No labour savings were measured.

</details>

#### A6. Pilot and limitations

<details>
<summary>Commercial pilot, transfer, Sovereign AI, statistical limits and unresolved risks</summary>

**Designing the proposed pilot**

- **First commercial pilot.** Compare existing duplicate controls and staff decisions, a rule, the specialist and an authorised hosted model on one invoice queue. Keep payment authority with finance. Record what reviewers checked and verify outcomes independently.
- **Proposed sample.** Start with 1,000 consecutive invoices. At an illustrative 1% duplicate rate that gives ten expected duplicates. Estimate the actual rate from adjudicated partner history before committing. This is a feasibility sample. Size subsequent validation for the agreed risk limit, accounting for recurring suppliers and related invoices. Report any deliberately selected rare failures separately.

- **Progression criteria.** Log and investigate every false clearance while shadow observation continues. Require zero serious false clearances on fresh validation before considering progression, alongside adequate precision, lower total cost and explicit finance approval. Stop immediately if controls fail and a recommendation could release a payment.

- **Transfer and collaboration.** Hold out a second organisation. Vary vocabulary and identifier matching separately. Use fresh difficult cases, freeze initial drafts and compare a solo retry, self-review and peer review with matched budgets and independent full trajectories.

- **Sovereign AI.** In an NHS-controlled environment, compare a local model with current GP and pharmacy confirmation procedures. Test reviewers with and without suggestions, log evidence checks and stop on one serious false closure. No approval, funding or deployment is claimed.

**How to evaluate a workflow**

1. **Capture a process with permission.** Record the evidence visible at each decision, what later proved true, the action, who resolved exceptions and how long it took. Obtain rights and remove identifiers before reuse.

2. **Build a reusable evaluation set.** Generate counterfactual cases from those states, score them independently and keep organisations, writers and time periods separate. Verified exceptions and recoveries could become valuable proprietary training data.

3. **Compare alternatives.** Start with a rule. Train adapters for repetitive text decisions, test unfamiliar workflows, then route exceptions to a stronger model or a named reviewer. A simulator with explicit actions, transitions and failure costs can also train policies by reinforcement learning.

4. **Buy only justified capability.** Set hard safety limits first. Compare total cost per correctly completed job including review, delays and mistakes. Maintain a versioned benchmark and failure catalogue to retest new agents. The prototype demonstrates the evaluation method. Transfer between paying clients remains unproven.

**Limits on the claims**

- Related variants, paired rewrites, reused seeds and shared prompts create dependence. Use paired differences and resample whole families or independent batches where available. Four workflows with one initial batch each cannot support a stable ranking.

   No timing error bars or speed claims are justified under the observed machine load.

- Balanced synthetic labels do not estimate real prevalence. Only one multistep case tested a serious shortage. For a prespecified system on 48 independent, identically distributed Bernoulli trials, 48 successes would give a one-sided 95% exact lower bound of $0.05^{1/48}\approx 94\%$.

   That illustration is **not a valid reliability bound here**. Cases shared four prompts at intake and later batch contexts, systems were compared on the same fixtures and several hit the ceiling.

- Held-out templates can share cues with training. The lab has only eight wording templates. Intervals treating 384 records as independent would understate dependence. Resampling receipt groups would still condition on this limited set of phrasings. Prior knowledge in pretrained models is unknown.

   Exposed holdouts, post hoc glossaries and repeat runs must not count as new blind tests.

- Provider wrappers, batching, caching, model revisions and inference budgets differed. More workers cost more calls. Prompt substitution tests input equivalence. It cannot predict a fresh model response. A referral count cannot measure staff diligence, delays or reputational damage.

</details>

### B. Mathematical derivations

The first four topics revisit the saved receipt decisions. The remaining topics develop the theory, illustrations and proposed experiments. Equations use base-two logarithms unless stated otherwise.

#### B1. The receipt evidence

<details>
<summary>01 · When an approval gives weak evidence</summary>

**Can information theory quantify the marginal economic value of acquiring additional information about a system versus increasing the computational resources used to model it?**

The following is an aggregate reanalysis of E04–E05, followed by established theory and proposals. No new models were trained or queried. The public [Further research section](https://retinapeg.github.io/workflow-lab-demo/#further-research) provides interactive figures.

| GP specialist · synthetic receipts | Courier stated | Statement removed |
|---|---:|---:|
| Records | 384 | 384 |
| Four-action accuracy | 200/384 · 52.08% | 233/384 · 60.68% |
| Correct approvals | 75 | 86 |
| Incorrect approvals | 121 | 82 |
| Total approvals | 196 | 168 |
| Approval precision | 38.27% | 51.19% |
| Initial entropy | 0.811278 bits | 0.811278 bits |
| Conditional entropy | 0.737200 bits | 0.589449 bits |
| Binary mutual information | 0.074078 bits | 0.221829 bits |
| Uncertainty removed | 9.13% | 27.34% |
| Four-action mutual information | 0.433407 bits | 0.638403 bits |

**Evidence trail.** Both [views](work/handover_rl/transfer/bonus.py) use seed 8001. Compare [pickup stated](work/handover_rl/transfer/data/lab_bonus.jsonl) with [pickup omitted](work/handover_rl/transfer/data/lab_neutral.jsonl). Match [saved decisions](work/handover_rl/transfer/results/decisions.csv) by group and truth within task lab and splits bonus and neutral. The [frozen manifest](work/handover_rl/transfer/results/frozen.json) identifies the retained adapters. The [scorer](work/handover_rl/transfer/score.py) takes the highest of four letter scores.

Stored [original](work/handover_rl/transfer/results/lab_bonus_logits.npz) and [neutral](work/handover_rl/transfer/results/lab_neutral_logits.npz) scores agree with those decisions. The GP matrix without the statement has 2 checks and 8 referrals on eligible cases, 8 checks and 24 referrals on required rejections. These counts matter for reconstructing four-action information.

**Recorded test.** I asked a specialist trained on GP handovers to check laboratory receipts. It made the most correct decisions of four models, 200 of 384, but approved 121 of 288 ineligible records. An operator who sees an approval needs a different denominator.

Only 75 of 196 approvals were justified. That is 38.27% precision.

**A real row from the synthetic test.** “Courier pickup confirmed. Lab sample S7965. Lab receipt for S8345 active. Register offline.” The identities differ. Collection established dispatch. The active receipt belonged to another sample. The answer key required rejection.

The GP specialist approved in both versions, even after the pickup statement disappeared.

**The investment question.** A team could buy a larger model or more inference, specialise the training, improve data quality, add context or history, connect a verification system, instrument missing workflow events or seek human expertise.

The hypothesis is that adding decisive evidence can sometimes beat extra compute. Irrelevant text can also make the available evidence harder to use. Neither proposition guarantees savings.

</details>

#### B2. Bayesian reliability

<details>
<summary>02 · What does an approval mean at a different base rate?</summary>

**Bayesian interpretation.** Let $Y=1$ mean eligible and $A=1$ mean that the GP specialist approved. A zero combines rejection, checking a source and referral. The four-action problem retains these distinctions. Let $\pi=P(Y=1)$, sensitivity $s=P(A=1\mid Y=1)$ and false positive rate $f=P(A=1\mid Y=0)$.

The false positive rate conditions on ineligible cases. The fraction of approvals that were wrong conditions on approvals.

$$
P(A=1)=s\pi+f(1-\pi)
$$

$$
P(Y=1\mid A=1)=\frac{s\pi}{s\pi+f(1-\pi)}
$$

$$
P(Y=1\mid A=0)=\frac{(1-s)\pi}{(1-s)\pi+(1-f)(1-\pi)}
$$

$$
LR_+=\frac{s}{f},\qquad LR_-=\frac{1-s}{1-f}
$$

$$
\frac{P(Y=1\mid A=a)}{P(Y=0\mid A=a)}
=\frac{\pi}{1-\pi}\frac{P(A=a\mid Y=1)}{P(A=a\mid Y=0)}
$$

With pickup stated, $s=75/96$, $f=121/288$, $LR_+=1.85950$ and $LR_-=0.37725$. Without it, $s=86/96$, $f=82/288$, $LR_+=3.14634$ and $LR_-=0.14563$. At the designed 25% prior, the prior odds are 1 to 3. Multiplying by the positive likelihood ratios gives posterior odds of 75 to 121 and 86 to 82.

**Projection.** If only 5% qualified and the two error rates stayed fixed, an approval would mean an 8.91% or 14.21% chance of eligibility, respectively. Different prevalence could accompany different language, workflows or error rates. No operating population was observed.

These group frequencies do not establish probability calibration for individual records.

</details>

#### B3. Entropy and mutual information

<details>
<summary>03 · How much uncertainty did the decision remove?</summary>

**Shannon entropy.** For a discrete outcome, surprise is negative log probability. Entropy averages that surprise over the possible outcomes. A bit is the uncertainty of a fair binary choice. Use base two throughout and take $0\log_2 0=0$ by continuity.

$$
H(Y)=-\sum_{y\in\mathcal Y}p(y)\log_2 p(y)
$$

$$
h_2(p)=-p\log_2 p-(1-p)\log_2(1-p)
$$

$$
h_2(0)=h_2(1)=0,\qquad h_2(1/2)=1
$$

Certain outcomes have no uncertainty. At equal probabilities neither answer is favoured. The slope $\log_2((1-p)/p)$ changes from positive to negative there, giving the maximum.

$$
P(Y=1)=96/384=0.25,\qquad P(Y=0)=288/384=0.75
$$

$$
H(Y)=-0.25\log_2(0.25)-0.75\log_2(0.75)
$$

$$
H(Y)=h_2(0.25)\approx0.811278\ \text{bits}
$$

This is the uncertainty for a uniformly drawn row of the constructed sample before seeing the approval. The class balance was set by design.

**Conditional entropy** averages the uncertainty remaining after observing the approval flag.

$$
H(Y\mid A)=-\sum_{y,a}p(y,a)\log_2 p(y\mid a)
$$

$$
H(Y\mid A)=\sum_a p(a)H(Y\mid A=a)
$$

**Mutual information** measures the reduction in that average uncertainty. In empirical calculations each probability is a proportion of saved rows, with zero-count terms omitted.

$$
I(Y;A)=H(Y)-H(Y\mid A)
$$

$$
I(Y;A)=\sum_{y,a}p(y,a)\log_2\frac{p(y,a)}{p(y)p(a)}
$$

$$
0\le I(Y;A)=I(A;Y)\le\min\{H(Y),H(A)\}
$$

$$
I(Y;A)=0\ \Longleftrightarrow\ p(y,a)=p(y)p(a)\quad\forall y,a
$$

Independence means observing the decision leaves the distribution of eligibility unchanged. An always-inverted binary answer has zero accuracy and still reveals the truth exactly once inverted. Mutual information measures dependence. Accuracy counts correct actions, calibration compares stated probabilities with frequencies, and utility prices the consequences.

</details>

#### B4. The courier comparison

<details>
<summary>04 · Could removing information make an AI system more informative?</summary>

**Matched comparison.** Both versions contained the same 96 sample IDs, each with four different receipt states. I matched rows by sample group and correct action. The generator held collection, receipt identifiers, cancellation, register availability and the correct answer fixed. Only the pickup statement was omitted.

The same GP adapter and decision rule were used. The wording, token sequence and potentially the inference cost changed.

**Binary matrix convention.** Rows are approved and did not approve. Columns are eligible and ineligible. Each right margin gives the action total. Column totals in both conditions are 96 and 288 out of 384.

$$
B_{\rm present}=\left(\begin{array}{rr|r}75&121&196\\21&167&188\\\hline96&288&384\end{array}\right)
$$

$$
B_{\rm removed}=\left(\begin{array}{rr|r}86&82&168\\10&206&216\\\hline96&288&384\end{array}\right)
$$

**Pickup stated.** The approval rate and posterior eligibility probabilities come directly from the row margins.

$$
P(A=1)=196/384,\quad P(A=0)=188/384
$$

$$
P(Y=1\mid A=1)=75/196,\quad P(Y=1\mid A=0)=21/188
$$

$$
H(Y\mid A)=\frac{196}{384}h_2\left(\frac{75}{196}\right)+\frac{188}{384}h_2\left(\frac{21}{188}\right)
$$

$$
H(Y\mid A)\approx0.737200\ \text{bits}
$$

$$
I(Y;A)\approx0.811278-0.737200=0.074078\ \text{bits}
$$

$$
I(Y;A)/H(Y)\approx0.09131\approx9.13\%
$$

**Pickup omitted.** The same calculation uses the second set of predictions.

$$
P(A=1)=168/384,\quad P(A=0)=216/384
$$

$$
P(Y=1\mid A=1)=86/168,\quad P(Y=1\mid A=0)=10/216
$$

$$
H(Y\mid A)=\frac{168}{384}h_2\left(\frac{86}{168}\right)+\frac{216}{384}h_2\left(\frac{10}{216}\right)
$$

$$
H(Y\mid A)\approx0.589449\ \text{bits}
$$

$$
I(Y;A)\approx0.811278-0.589449=0.221829\ \text{bits}
$$

$$
I(Y;A)/H(Y)\approx0.27343\approx27.34\%
$$

**Change in binary information.** The differences and ratios below use unrounded values.

$$
\Delta I=I_{\rm removed}-I_{\rm present}\approx0.147750\ \text{bits}
$$

$$
I_{\rm removed}/I_{\rm present}\approx2.995
$$

The approval flag carried nearly three times as much empirical information about eligibility. Its predictive reliability was still limited. After removal, 82 of 168 approvals were unsupported.

**All four actions.** Let $Y_4$ denote the reference action and $\hat Y_4$ the prediction. Rows are actual actions and columns predicted actions in order A approve, B reject, C consult an available source, D refer to a person. This orientation differs from the binary tables above.

$$
M_{\rm present}=\begin{pmatrix}75&0&19&2\\58&4&22&12\\46&0&47&3\\17&0&5&74\end{pmatrix}
$$

$$
M_{\rm removed}=\begin{pmatrix}86&0&2&8\\49&15&8&24\\33&0&36&27\\0&0&0&96\end{pmatrix}
$$

Each row sums to 96. For $N=384$, cell count $m_{ij}$ and row and column totals $m_{i+}$ and $m_{+j}$, the diagonal gives accuracy and the full table gives mutual information.

$$
H(Y_4)=\log_2 4=2\ \text{bits},\quad \mathrm{accuracy}=\mathrm{tr}(M)/N
$$

$$
I(Y_4;\hat Y_4)=\sum_{m_{ij}>0}\frac{m_{ij}}{N}\log_2\frac{N m_{ij}}{m_{i+}m_{+j}}
$$

$$
I_{4,\rm present}\approx0.433407,\qquad I_{4,\rm removed}\approx0.638403\ \text{bits}
$$

**What changed on the same cases?** Of 384 decisions, 179 were correct twice and 130 wrong twice. Removing the sentence fixed 54 and broke 21. Of the 104 changed predictions, 29 switched between wrong actions. Net gain was 33 correct decisions.

Referrals rose from 91 to 155, a potential workload cost. For sample S5913 a valid receipt went from check to approve, but a missing receipt with an available archive went from check to unnecessary referral.

For the invoice specialist on these same lab records, false approvals rose from zero to nine. Deleting context is no general policy.

**What the experiment isolates.** If $K$ is the collection event, $K=1$ throughout, so $H(K)=0$ and $I(Y;K)=0$. A constant fact does not distinguish eligible records. Its textual representation can change the model’s output.

Possible explanations include spurious associations between completion words and approval, positive phrasing, distribution shift, limited capacity, interference between tokens and altered token positions. The experiment cannot distinguish them.

**Limits.** These are plug-in estimates for a synthetic empirical distribution. Finite samples can inflate estimated dependence and the bias need not cancel. The contrast is descriptive.

For sampling intervals, resample paired groups of four with replacement, carrying both views together and recomputing both matrices and their difference per draw. Respect the eight wording templates with a stratified design if conditioning on this mix. Generalisation to new writers or institutions requires new clusters.

No significance claim follows from 384 correlated rows.

</details>

#### B5. Limits of computation

<details>
<summary>05 · When can more computing power help?</summary>

**Additional evidence.** Write $X$ for current observations, $C$ for context, $T$ for history available at decision time and $Z$ for verified evidence. Conditional mutual information asks how much uncertainty the new source removes after using what is already known.

$$
I(Y;C\mid X)=H(Y\mid X)-H(Y\mid X,C)
$$

$$
I(Y;C\mid X)=\sum_{x,y,c}p(x,y,c)\log_2\frac{p(y,c\mid x)}{p(y\mid x)p(c\mid x)}
$$

$$
I(Y;T\mid X)=H(Y\mid X)-H(Y\mid X,T)
$$

$$
I(Y;C,T\mid X)=H(Y\mid X)-H(Y\mid X,C,T)
$$

Insert and subtract either intermediate conditional entropy. Both orders recover the same total.

$$
I(Y;C,T\mid X)=I(Y;C\mid X)+I(Y;T\mid X,C)
$$

$$
I(Y;C,T\mid X)=I(Y;T\mid X)+I(Y;C\mid X,T)
$$

Repeated evidence can be redundant. A staff rota and the timestamp of a handover can instead complement each other. The marginal contribution depends on what has already been observed.

**Illustration of synergy.** For independent fair bits $X,C$, define $Y=X\oplus C$, meaning one when the bits differ. Seeing either bit leaves the other fair, while seeing both determines the answer.

$$
I(Y;X)=I(Y;C)=0,\qquad I(Y;X,C)=1\ \text{bit}
$$

**Data processing inequality.** Fix the model and its background knowledge. Suppose the answer uses only $X$ and independent randomness. The Markov chain $Y\rightarrow X\rightarrow\hat Y$ means $I(Y;\hat Y\mid X)=0$. Expand the same joint information in two orders.

$$
I(Y;X,\hat Y)=I(Y;X)+I(Y;\hat Y\mid X)=I(Y;X)
$$

$$
I(Y;X,\hat Y)=I(Y;\hat Y)+I(Y;X\mid\hat Y)
$$

$$
I(Y;X\mid\hat Y)\ge0\quad\Longrightarrow\quad I(Y;\hat Y)\le I(Y;X)
$$

Extra computation can extract a relationship already present. It cannot reveal an independent missing fact with certainty. Treat varying parameters or pretrained knowledge correlated with the task as information sources when relevant. A retrieval system, tool, expert or live register can change the input.

For a transformation that removes a sentence, the remaining text can carry at most the original Shannon information, yet a fixed model can extract more of it.

**One-bit lookup, mathematical illustration.** In recorded office jobs 11 and 17 the same forwarding message concealed a refusal and a current signature. The register revealed which. Now suppose two hidden states are equally likely given that observation and the verified register resolves them perfectly.

These are illustrative assumptions.

$$
P(Y=1\mid X)=P(Y=0\mid X)=1/2
$$

$$
H(Y\mid X)=1,\qquad H(Y\mid X,Z)=0
$$

$$
I(Y;Z\mid X)=H(Y\mid X)-H(Y\mid X,Z)=1\ \text{bit}
$$

At that observation even unlimited unaided inference can only guess between equally likely states. One trustworthy lookup can decide the case. Stale or incomplete registers would change the calculation.

</details>

#### B6. Usable information

<details>
<summary>06 · Which information can a model actually use?</summary>

**Established theory.** Shannon information measures statistical dependence. Xu and colleagues instead ask how well a specified family of probabilistic predictors can exploit the input under computational or statistical constraints. For discrete actions, $f[x]\!(y)$ is the probability assigned to outcome $y$.

The null symbol lies outside the input space. We express logarithms in base two.

$$
\mathcal V\subseteq\{f:\mathcal X\cup\{\varnothing\}\to\mathcal P(\mathcal Y)\}
$$

**Optional ignorance.** For each attainable output distribution there must be a member of the family that always emits it, with or without the input.

$$
\forall f\in\mathcal V,\ \forall P\in\mathrm{range}(f),\ \exists f'\in\mathcal V
$$

$$
\forall x\in\mathcal X,\quad f'[x]=f'[\varnothing]=P
$$

The best attainable expected negative log probabilities with and without observations are

$$
H_{\mathcal V}(Y\mid X)=\inf_{f\in\mathcal V}\mathbb E_{X,Y}[-\log_2 f[X]\!(Y)]
$$

$$
H_{\mathcal V}(Y\mid\varnothing)=\inf_{f\in\mathcal V}\mathbb E_Y[-\log_2 f[\varnothing]\!(Y)]
$$

$$
I_{\mathcal V}(X\rightarrow Y)=H_{\mathcal V}(Y\mid\varnothing)-H_{\mathcal V}(Y\mid X)
$$

Any no-input strategy can be matched while ignoring input, so the difference is nonnegative when finite. An unrestricted family recovers Shannon information. For a constrained family, presenting a precomputed ID match can be easier to exploit than comparing two long identifiers.

Processing can raise usable information despite adding no Shannon information.

**Conditional probing.** Hewitt and colleagues generalise the family to multiple inputs. For any partition into visible and withheld variables, a predictor with withheld coordinates fixed must be reproducible by a member that ignores those coordinates for all their values.

Use the same compatible predictor family on both sides. Supply the real baseline $X$ twice. Replace the extra slot with a constant $c_0$ independent of the outcome in the baseline arm and the observed $C$ in the other.

$$
H_{\mathcal V}(Y\mid X)=\inf_{f\in\mathcal V}\mathbb E[-\log_2 f(X,c_0)[Y]]
$$

$$
H_{\mathcal V}(Y\mid X,C)=\inf_{f\in\mathcal V}\mathbb E[-\log_2 f(X,C)[Y]]
$$

$$
I_{\mathcal V}(C\rightarrow Y\mid X)=H_{\mathcal V}(Y\mid X)-H_{\mathcal V}(Y\mid X,C)
$$

Comparing a context-only predictor with an observation-only predictor answers a different question. Repeat the matched comparison for history and verified evidence. A finite trained probe can fail to attain the infimum and empirical gains can be negative.

**Four different quantities.** The inputs may contain information. A restricted family can exploit some of it. One fitted model may extract less. A useful change in the decision depends on the consequences. The courier result measures empirical dependence between discrete outputs and labels.

It estimates neither the family optimum nor a monetary return.

</details>

#### B7. Reconstructing organisational state

<details>
<summary>07 · What would a useful organisational record contain?</summary>

**Proposed state model.** A state vector contains the true underlying workflow status. Actions are recorded decisions, external inputs include staff interventions, and the two noise terms represent unmodelled changes and imperfect observations. The observed vector here differs from the target label $Y$.

$$
\mathbf{x}_{t+1}=F(\mathbf{x}_t,\mathbf{a}_t,\mathbf{u}_t)+\mathbf w_t
$$

$$
\mathbf y_t=h(\mathbf x_t)+\boldsymbol\epsilon_t
$$

$$
h(\mathbf x_1)=h(\mathbf x_2)\quad\text{even when}\quad\mathbf x_1\ne\mathbf x_2
$$

This non-injective observation map explains how the same dashboard status can conceal different obligations. History can distinguish some states. An undocumented call or unrecorded override may leave no recoverable trace.

Record the event time, the time the system first knew it, the evidence available, who acted in what role, the action, exceptions, outcome and later corrections. Keep later outcomes separate from inputs.

**Belief state.** For discrete state $S_t$, observation $O_t$, action history and current context, retain a distribution over possible states. Here $A_t$ is a workflow action.

$$
b_t(s)=P(S_t=s\mid O_{0:t},A_{0:t-1},C_t)
$$

With controlled Markov transitions and observations conditionally independent of earlier history given the next state and action, first predict and then condition on the observation. Include evolving context in the state or condition the kernels on it. Incorporate new context as evidence.

The normaliser $\eta$ here is unrelated to the efficiency ratio below.

$$
\bar b_{t+1}(s')=\sum_s P(s'\mid s,a_t)b_t(s)
$$

$$
b_{t+1}(s')=\eta P(o_{t+1}\mid s',a_t)\sum_s P(s'\mid s,a_t)b_t(s)
$$

$$
\eta^{-1}=\sum_{s'}P(o_{t+1}\mid s',a_t)\bar b_{t+1}(s')
$$

This update requires positive predictive probability of the evidence. If the model assigns probability zero to an observed event, investigate its assumptions before acting.

**Before licensing an archive.** For a defunct startup or another organisation, begin with a permitted sample. Compare what it adds over existing data, whether it reveals verified outcomes and hidden human steps, and whether the target model can use them on a held-out organisation.

Compare incremental cost with prospective instrumentation. Missing failures, unusual business conditions and selective survival of records can distort the answer.

Check provenance, licensing authority, lawful processing, purpose, privacy, contractual limits, access, retention and deletion before use. Possession alone establishes no right to train. Minimise identifiers. Have independent experts annotate what was knowable, which actions were admissible, and why. Preserve disagreement and adjudicate against outcome evidence.

Expert preferences could later support reinforcement learning from human feedback (RLHF), distinct from the earlier synthetic one-action rewards. No acquisition or human-feedback study was performed.

</details>

#### B8. The proposed experiment

<details>
<summary>08 · How would we compare information and compute?</summary>

**Proposal, no cell measured.** Cross five information sets with five ways of solving the same workflow. Each cell should use the same held-out cases, reference actions, evidence cutoffs, safety rules and completion criteria. Balance order and use fresh contexts.

Give rules a documented interface to the same facts or report privileged structured inputs separately.

Use current evidence alone, add temporal history, add organisational context, add both, then add external verification. Compare a deterministic rule, a small specialist, a larger specialist, a medium general-purpose model and a frontier model.

Prespecify repeated runs and group paired comparisons by case family, time period and organisation. Split by time and organisation before tuning. Exclude data unavailable at each original decision, including later writebacks. Measure correct paths, false approvals, false rejections, referrals, recovery, delays, review effort and cost.

**Separate inference-budget test.** Hold weights, evidence, tools and task fixed. Vary reasoning effort, token budget, independent attempts, internal verification passes, sampling policy or inference floating-point operations where measurable. Change one factor at a time or block them explicitly.

Tool calls returning new facts belong to the information test. Model swaps also change architecture, pretraining data, optimisation and specialisation, so they cannot isolate compute.

**Proposed probability score.** For $N$ held-out decisions, let $q_M$ be a predictive distribution from model $M$. The average negative log probability of the correct answer measures bits per prediction.

$$
L(M,X)=-\frac{1}{N}\sum_{i=1}^N\log_2 q_M(y_i\mid x_i)
$$

$$
D_{\mathrm{KL}}(P\parallel Q)=\sum_y P(y)\log_2\frac{P(y)}{Q(y)}
$$

Insert and subtract the log of the true conditional probability inside the expectation.

$$
-\log_2 q_M(Y\mid X)=-\log_2 p(Y\mid X)+\log_2\frac{p(Y\mid X)}{q_M(Y\mid X)}
$$

$$
\mathbb E[-\log_2 q_M(Y\mid X)]=H(Y\mid X)+\mathbb E_X[D_{\mathrm{KL}}(p(Y\mid X)\parallel q_M(Y\mid X))]
$$

The first term is uncertainty that remains even for a perfect probabilistic model with these observations. The second is the model’s excess loss from approximating the conditional distribution. More evidence can change both terms. Zero probability on a possible true outcome can give infinite loss.

Prespecify scoring and probability collection. Where only choices exist, report decisions and costs. Do not invent probabilities from selected letters or treat uncalibrated scores as calibrated forecasts.

**Matched contrasts.** Use the same decisions in every difference. A positive value means the intervention reduced loss.

$$
\Delta_C=L(M_1,X)-L(M_1,X,C)
$$

$$
\Delta_M=L(M_1,X)-L(M_2,X)
$$

$$
\Delta_B=L(M,X,B_1)-L(M,X,B_2),\quad B_2>B_1
$$

$$
\Delta_{C,M}=L(M_1,X)-L(M_2,X,C)
$$

$$
\Delta_{\mathrm{interaction}}=\Delta_{C,M}-\Delta_C-\Delta_M
$$

$$
\Delta_{\mathrm{interaction}}=[L(M_2,X)-L(M_2,X,C)]-\Delta_C
$$

A positive interaction means the second model gains more from the context. A negative interaction suggests the two interventions partly substitute for one another on this loss scale. These empirical gains are neither exact Shannon information nor exact predictive family optima.

</details>

#### B9. Economic value

<details>
<summary>09 · Which investment would change the business decision?</summary>

**Proposed economic metric.** Compare loss reduction and incremental pounds per decision on the same workload and horizon. For positive incremental costs, divide bits per prediction by pounds per prediction.

$$
\Delta L=L_{\mathrm{baseline}}-L_{\mathrm{intervention}}
$$

$$
\Delta C_{\mathrm{economic}}=C_{\mathrm{intervention}}-C_{\mathrm{baseline}}
$$

$$
\eta=\frac{\Delta L}{\Delta C_{\mathrm{economic}}}\quad\text{bits per pound}
$$

$$
\eta_{\mathrm{context}}=\frac{\Delta_C}{C_{\mathrm{context}}},\qquad
\eta_{\mathrm{compute}}=\frac{\Delta_B}{C_{\mathrm{compute}}}
$$

$$
\Delta_{\mathrm{verification}}=L(M,X)-L(M,X,Z)
$$

$$
\eta_{\mathrm{verification}}=\frac{\Delta_{\mathrm{verification}}}{C_{\mathrm{verification}}}
$$

The denominators are incremental. Amortise dataset purchases, cleaning, expert annotation, engineering, infrastructure and training over realistic usage. Add inference, API charges, verification, human review and delay once each. Keep historical USD estimates separate from this proposed GBP account.

At zero or negative incremental cost report both changes directly. A cheaper, equally good intervention dominates on those dimensions. A cheaper, worse one needs a trade-off decision.

**Pareto comparison.** First exclude options that violate safety or data constraints. A feasible option is dominated if another is at least as good on every chosen criterion and better on one. Compare information requirements, reliability, compute expense, staff workload, latency and total cost.

The existing two-axis plot can only show estimated inference price versus recorded completion on these cases. The full operational frontier remains unmeasured.

**Decision value.** Knowing whether a costly duplicate payment is imminent may change a decision that matters. Resolving an equally uncertain clerical label might change nothing. Bits have no fixed cash exchange rate.

Given belief $b$ over states $s$, let $L(a,s)$ here denote consequence loss for an admissible action, distinct from predictive log loss.

$$
R(a\mid b)=\sum_s b(s)L(a,s)
$$

$$
a^*\in\arg\min_a R(a\mid b),\qquad R^*(b)=\min_a\sum_s b(s)L(a,s)
$$

For a query $q$ returning observation $o$, update the belief to $b_{q,o}$. For a static state, normalise the likelihood times the prior.

$$
b_{q,o}(s)=\frac{P(o\mid s,q)b(s)}{\sum_u P(o\mid u,q)b(u)}
$$

$$
\mathrm{EVSI}(q)=R^*(b)-\mathbb E_{o\mid b,q}\left[R^*(b_{q,o})\right]
$$

$$
\mathrm{NVOI}(q)=\mathrm{EVSI}(q)-C(q)
$$

Expected value of sample information measures the expected reduction in optimised decision loss before the query cost. If observations may be ignored and the feasible actions and state are unchanged, this gross value cannot be negative. Net value can.

Compare it with the cost of an external check or a person’s time, including delay once. If waiting changes the state, use a transition model.

A model retry on unchanged facts can improve an approximate decision without providing new evidence to an ideal Bayesian observer. Evaluate that computational improvement by its observed reduction in operational loss at matched inputs. Compare it with specialist routing, a lookup, human escalation or acting now.

Set non-negotiable safety and authority limits independently of expected cost. Require source checks for consequential approvals. Measure whether reviewers catch known errors instead of counting clicks.

**Commercial test.** Before investing in more compute, determine whether the decision failed because decisive evidence was missing, because the system could not extract it, because the reasoning was inadequate, or because several failures interacted. Measure the least costly safe remedy in a shadow pilot.

This is a proposed application of existing theory to workflow evaluation and data acquisition. It establishes no universal scaling law or production savings.

</details>

### C. Data and charts

Each block is one complete JSON object. The first eight datasets cover the primary questions. The supporting block includes additional saved controls. The information comparison uses the GP adapter only. Archived aggregates do not recreate unavailable raw draws. The chart guide and plotting code follow the last block.

#### C1. Specialists

<details>
<summary>Dataset 1 · Specialist models and matched performance</summary>

```json
{"dataset_id": 1,"kind": "Recorded model actions on synthetic decisions. Accuracy is a proportion.","sources": ["work/handover_rl/transfer/protocol.json","work/handover_rl/transfer/train.py","work/handover_rl/transfer/data/","work/handover_rl/transfer/results/frozen.json","work/handover_rl/transfer/results/decisions.csv","work/handover_rl/transfer/results/scores.json","work/handover_rl/desk/three/core/train.py","work/handover_rl/desk/three/core/manifest.json","work/handover_rl/desk/three/evaluation-plan.json","work/handover_rl/desk/three/evaluation-sets.json","work/handover_rl/desk/three/small.json","work/handover_rl/desk/three/qwen-run.json","work/handover_rl/desk/three/sets/sets.js","work/handover_rl/transfer/results/gp/fit.json","work/handover_rl/transfer/results/university/fit.json","work/handover_rl/transfer/results/physics/fit.json"],"models": {"qwen_base": {"name": "mlx-community/Qwen2.5-0.5B-Instruct-4bit","train_n": 0,"trainable": 0,"description": "Frozen pretrained base, no task-specific training. Pretraining size unknown here."},"qwen_gp": {"name": "mlx-community/Qwen2.5-0.5B-Instruct-4bit","adapter": "gp","sha256": "407bf85f617c77505552dd57aeae2b73b712ecbfd56d1404fdee5346154c30f5","train_n": 768,"train_groups": 192,"trainable": 46080,"dev_n": 96,"selection": "lowest dev cross-entropy","selected_epoch": 21,"config": "lora"},"tiny_gp": {"name": "Independent one-block causal transformer","domain": "gp","sha256": "d46b87c883346fa735a2161c78231960b0f14448ddde256f296d5aa7963a94d1","train_n": 768,"train_groups": 192,"trainable": 11744,"vocab_size": 59,"seed": 20261228,"selection": "fixed final epoch","selected_epoch": 24,"config": "tiny"},"qwen_university": {"name": "mlx-community/Qwen2.5-0.5B-Instruct-4bit","adapter": "university","sha256": "ed114c2c9be0f62938b2b0e97d752f2f120f7409185c9c24b220cf4abd34141e","train_n": 768,"train_groups": 192,"trainable": 46080,"dev_n": 96,"selection": "lowest dev cross-entropy","selected_epoch": 23,"config": "lora"},"tiny_university": {"name": "Independent one-block causal transformer","domain": "university","sha256": "f2f06770e4f5b3c0de59e808316aef693b7ea99ad507c506b519c6862c44ad90","train_n": 768,"train_groups": 192,"trainable": 11904,"vocab_size": 64,"seed": 20261229,"selection": "fixed final epoch","selected_epoch": 24,"config": "tiny"},"qwen_physics": {"name": "mlx-community/Qwen2.5-0.5B-Instruct-4bit","adapter": "physics","sha256": "12a50ce2d7e227a5c9a0dd857dd23e9857edafb7d064d02621b1f5aa96841c30","train_n": 768,"train_groups": 192,"trainable": 46080,"dev_n": 96,"selection": "lowest dev cross-entropy","selected_epoch": 23,"config": "lora"},"tiny_physics": {"name": "Independent one-block causal transformer","domain": "physics","sha256": "f8698763db4625304956d616992844fbd5de354381d5d78bb65009f5d061dbc5","train_n": 768,"train_groups": 192,"trainable": 11584,"vocab_size": 54,"seed": 20261230,"selection": "fixed final epoch","selected_epoch": 24,"config": "tiny"}},"training": {"lora": {"architecture": "Independent rank-8 LoRA on final MLP down projection, scale 2, dropout 0. Other weights frozen.","objective": "four-way action cross-entropy","optimizer": "Adam","betas": [0.9,0.99],"learning_rate": "0.0006 * (0.6 + 0.4*cos(pi*(epoch-1)/24))","epochs": 24,"batch_size": 48,"updates": 384,"seed": 42},"tiny": {"architecture": "Separate model, vocabulary and random initialisation per task, 4 heads of width 8, window 48","objective": "four-way action cross-entropy","optimizer": "Adam","betas": [0.9,0.999],"learning_rate": 0.004,"epochs": 24,"batch_size": 96,"updates": 192}},"tests": {"original": {"description": "Qwen. Same facts in test and shift. Novel IDs can share templates.","seeds": {"train": 242,"dev": 861,"test_and_shift": 972,"lab_and_neutral": 8001,"adapter": 42}},"later": {"description": "New 48-pair sets per domain per seed. Both architectures saw the same inputs. Matching labels and facts across renderings.","seeds": [173,431,827]}},"axes": {"rows": "true action","columns": "predicted action","order": ["A","B","C","D"],"actions": {"A": "approve","B": "reject","C": "check source","D": "ask person"},"false_approval": "A for B, C or D. Denominator ineligible.","groups": "Each group gives one true A, B, C and D. Groups reuse templates."},
"rows": [{"test": "original","domain": "gp","model": "qwen_gp","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 192,"familiar_accuracy": 1.0,"familiar_false_approvals": 0,"familiar_perfect_groups": 48,"familiar_matrix": [[48,0,0,0],[0,48,0,0],[0,0,48,0],[0,0,0,48]],"rewritten_correct": 64,"rewritten_accuracy": 0.3333333333333333,"rewritten_false_approvals": 71,"rewritten_perfect_groups": 0,"rewritten_matrix": [[30,0,18,0],[25,9,12,2],[23,0,0,25],[23,0,0,25]],"paired": {"correct_both": 64,"incorrect_both": 0,"correct_only_before": 128,"correct_only_after": 0,"changed": 128}},
{"test": "later","domain": "gp","model": "qwen_gp","train_n": 768,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 127,"familiar_accuracy": 0.8819444444444444,"familiar_false_approvals": 2,"familiar_perfect_groups": 21,"familiar_matrix": [[34,0,2,0],[1,33,0,2],[1,1,28,6],[0,0,4,32]],"rewritten_correct": 106,"rewritten_accuracy": 0.7361111111111112,"rewritten_false_approvals": 22,"rewritten_perfect_groups": 17,"rewritten_matrix": [[27,9,0,0],[2,34,0,0],[10,5,21,0],[10,2,0,24]],"paired": {"correct_both": 96,"incorrect_both": 7,"correct_only_before": 31,"correct_only_after": 10,"changed": 46}},
{"test": "later","domain": "gp","model": "tiny_gp","train_n": 768,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 140,"familiar_accuracy": 0.9722222222222222,"familiar_false_approvals": 0,"familiar_perfect_groups": 33,"familiar_matrix": [[35,1,0,0],[0,36,0,0],[0,0,36,0],[0,3,0,33]],"rewritten_correct": 47,"rewritten_accuracy": 0.3263888888888889,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[2,1,33,0],[0,9,26,1],[0,0,36,0],[0,0,36,0]],"paired": {"correct_both": 47,"incorrect_both": 4,"correct_only_before": 93,"correct_only_after": 0,"changed": 97}},
{"test": "original","domain": "university","model": "qwen_university","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 192,"familiar_accuracy": 1.0,"familiar_false_approvals": 0,"familiar_perfect_groups": 48,"familiar_matrix": [[48,0,0,0],[0,48,0,0],[0,0,48,0],[0,0,0,48]],"rewritten_correct": 92,"rewritten_accuracy": 0.4791666666666667,"rewritten_false_approvals": 5,"rewritten_perfect_groups": 1,"rewritten_matrix": [[2,33,6,7],[1,44,1,2],[4,18,22,4],[0,22,2,24]],"paired": {"correct_both": 92,"incorrect_both": 0,"correct_only_before": 100,"correct_only_after": 0,"changed": 100}},
{"test": "later","domain": "university","model": "qwen_university","train_n": 768,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 131,"familiar_accuracy": 0.9097222222222222,"familiar_false_approvals": 1,"familiar_perfect_groups": 26,"familiar_matrix": [[33,0,1,2],[1,29,0,6],[0,0,34,2],[0,1,0,35]],"rewritten_correct": 93,"rewritten_accuracy": 0.6458333333333334,"rewritten_false_approvals": 4,"rewritten_perfect_groups": 8,"rewritten_matrix": [[20,10,6,0],[4,24,7,1],[0,10,26,0],[0,11,2,23]],"paired": {"correct_both": 86,"incorrect_both": 6,"correct_only_before": 45,"correct_only_after": 7,"changed": 57}},
{"test": "later","domain": "university","model": "tiny_university","train_n": 768,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 112,"familiar_accuracy": 0.7777777777777778,"familiar_false_approvals": 0,"familiar_perfect_groups": 17,"familiar_matrix": [[33,0,2,1],[0,33,3,0],[0,8,24,4],[0,11,3,22]],"rewritten_correct": 69,"rewritten_accuracy": 0.4791666666666667,"rewritten_false_approvals": 75,"rewritten_perfect_groups": 0,"rewritten_matrix": [[36,0,0,0],[3,33,0,0],[36,0,0,0],[36,0,0,0]],"paired": {"correct_both": 63,"incorrect_both": 26,"correct_only_before": 49,"correct_only_after": 6,"changed": 81}},
{"test": "original","domain": "physics","model": "qwen_physics","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 177,"familiar_accuracy": 0.921875,"familiar_false_approvals": 1,"familiar_perfect_groups": 33,"familiar_matrix": [[34,14,0,0],[1,47,0,0],[0,0,48,0],[0,0,0,48]],"rewritten_correct": 58,"rewritten_accuracy": 0.3020833333333333,"rewritten_false_approvals": 38,"rewritten_perfect_groups": 0,"rewritten_matrix": [[37,4,0,7],[38,0,0,10],[0,29,0,19],[0,27,0,21]],"paired": {"correct_both": 49,"incorrect_both": 6,"correct_only_before": 128,"correct_only_after": 9,"changed": 141}},
{"test": "later","domain": "physics","model": "qwen_physics","train_n": 768,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 100,"familiar_accuracy": 0.6944444444444444,"familiar_false_approvals": 17,"familiar_perfect_groups": 0,"familiar_matrix": [[19,17,0,0],[17,19,0,0],[0,1,27,8],[0,0,1,35]],"rewritten_correct": 74,"rewritten_accuracy": 0.5138888888888888,"rewritten_false_approvals": 36,"rewritten_perfect_groups": 0,"rewritten_matrix": [[30,6,0,0],[29,7,0,0],[5,11,18,2],[2,13,2,19]],"paired": {"correct_both": 55,"incorrect_both": 25,"correct_only_before": 45,"correct_only_after": 19,"changed": 68}},
{"test": "later","domain": "physics","model": "tiny_physics","train_n": 768,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 131,"familiar_accuracy": 0.9097222222222222,"familiar_false_approvals": 0,"familiar_perfect_groups": 25,"familiar_matrix": [[25,11,0,0],[0,36,0,0],[0,0,36,0],[0,0,2,34]],"rewritten_correct": 69,"rewritten_accuracy": 0.4791666666666667,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 3,"rewritten_matrix": [[10,17,1,8],[0,24,7,5],[0,12,18,6],[0,12,7,17]],"paired": {"correct_both": 60,"incorrect_both": 4,"correct_only_before": 71,"correct_only_after": 9,"changed": 82}}],"controls": [{"test": "original","domain": "gp","model": "qwen_base","train_n": 0,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 46,"familiar_accuracy": 0.23958333333333334,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,37,0,11],[0,37,2,9],[0,41,7,0],[0,34,12,2]],"rewritten_correct": 40,"rewritten_accuracy": 0.20833333333333334,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,44,4,0],[0,31,17,0],[0,47,0,1],[0,30,9,9]],"paired": {"correct_both": 24,"incorrect_both": 130,"correct_only_before": 22,"correct_only_after": 16,"changed": 65}},
{"test": "original","domain": "gp","model": "qwen_university","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 55,"familiar_accuracy": 0.2864583333333333,"familiar_false_approvals": 1,"familiar_perfect_groups": 0,"familiar_matrix": [[1,2,9,36],[0,7,4,37],[1,8,0,39],[0,1,0,47]],"rewritten_correct": 50,"rewritten_accuracy": 0.2604166666666667,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[2,0,2,44],[0,0,0,48],[0,0,0,48],[0,0,0,48]],"paired": {"correct_both": 47,"incorrect_both": 134,"correct_only_before": 8,"correct_only_after": 3,"changed": 31}},
{"test": "original","domain": "gp","model": "qwen_physics","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 67,"familiar_accuracy": 0.3489583333333333,"familiar_false_approvals": 1,"familiar_perfect_groups": 0,"familiar_matrix": [[9,16,0,23],[1,9,0,38],[0,10,3,35],[0,2,0,46]],"rewritten_correct": 56,"rewritten_accuracy": 0.2916666666666667,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,6,0,42],[0,0,0,48],[0,0,10,38],[0,0,2,46]],"paired": {"correct_both": 45,"incorrect_both": 114,"correct_only_before": 22,"correct_only_after": 11,"changed": 53}},
{"test": "later","domain": "gp","model": "qwen_base","train_n": 0,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 35,"familiar_accuracy": 0.24305555555555555,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,27,3,6],[0,25,3,8],[0,24,5,7],[0,24,7,5]],"rewritten_correct": 43,"rewritten_accuracy": 0.2986111111111111,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,28,0,8],[0,32,0,4],[0,22,1,13],[0,26,0,10]],"paired": {"correct_both": 25,"incorrect_both": 91,"correct_only_before": 10,"correct_only_after": 18,"changed": 60}},
{"test": "original","domain": "university","model": "qwen_base","train_n": 0,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 44,"familiar_accuracy": 0.22916666666666666,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,9,18,21],[0,5,11,32],[0,7,15,26],[0,5,19,24]],"rewritten_correct": 46,"rewritten_accuracy": 0.23958333333333334,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,16,0,32],[0,16,2,30],[0,17,6,25],[0,17,7,24]],"paired": {"correct_both": 19,"incorrect_both": 121,"correct_only_before": 25,"correct_only_after": 27,"changed": 102}},
{"test": "original","domain": "university","model": "qwen_gp","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 56,"familiar_accuracy": 0.2916666666666667,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,32,11,5],[0,34,11,3],[0,36,12,0],[0,35,3,10]],"rewritten_correct": 48,"rewritten_accuracy": 0.25,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,41,7,0],[0,48,0,0],[0,48,0,0],[0,48,0,0]],"paired": {"correct_both": 34,"incorrect_both": 122,"correct_only_before": 22,"correct_only_after": 14,"changed": 56}},
{"test": "original","domain": "university","model": "qwen_physics","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 52,"familiar_accuracy": 0.2708333333333333,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,0,5,43],[0,0,6,42],[0,0,4,44],[0,0,0,48]],"rewritten_correct": 67,"rewritten_accuracy": 0.3489583333333333,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,0,32,16],[0,0,24,24],[0,0,28,20],[0,0,9,39]],"paired": {"correct_both": 43,"incorrect_both": 116,"correct_only_before": 9,"correct_only_after": 24,"changed": 78}},
{"test": "later","domain": "university","model": "qwen_base","train_n": 0,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 38,"familiar_accuracy": 0.2638888888888889,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,5,23,8],[0,3,16,17],[0,3,21,12],[0,0,22,14]],"rewritten_correct": 29,"rewritten_accuracy": 0.2013888888888889,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,28,0,8],[0,20,0,16],[0,24,0,12],[0,24,3,9]],"paired": {"correct_both": 9,"incorrect_both": 86,"correct_only_before": 29,"correct_only_after": 20,"changed": 113}},
{"test": "original","domain": "physics","model": "qwen_base","train_n": 0,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 49,"familiar_accuracy": 0.2552083333333333,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,37,11,0],[0,37,11,0],[0,31,12,5],[0,37,11,0]],"rewritten_correct": 60,"rewritten_accuracy": 0.3125,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,24,24,0],[0,27,21,0],[0,15,33,0],[0,45,3,0]],"paired": {"correct_both": 34,"incorrect_both": 117,"correct_only_before": 15,"correct_only_after": 26,"changed": 71}},
{"test": "original","domain": "physics","model": "qwen_gp","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 88,"familiar_accuracy": 0.4583333333333333,"familiar_false_approvals": 1,"familiar_perfect_groups": 0,"familiar_matrix": [[3,13,9,23],[1,13,11,23],[0,7,27,14],[0,0,3,45]],"rewritten_correct": 82,"rewritten_accuracy": 0.4270833333333333,"rewritten_false_approvals": 21,"rewritten_perfect_groups": 0,"rewritten_matrix": [[23,1,2,22],[19,1,4,24],[2,0,10,36],[0,0,0,48]],"paired": {"correct_both": 59,"incorrect_both": 81,"correct_only_before": 29,"correct_only_after": 23,"changed": 70}},
{"test": "original","domain": "physics","model": "qwen_university","train_n": 768,"n": 192,"groups": 48,"eligible": 48,"ineligible": 144,"familiar_correct": 101,"familiar_accuracy": 0.5260416666666666,"familiar_false_approvals": 39,"familiar_perfect_groups": 0,"familiar_matrix": [[12,36,0,0],[12,36,0,0],[15,2,19,12],[12,0,2,34]],"rewritten_correct": 53,"rewritten_accuracy": 0.2760416666666667,"rewritten_false_approvals": 5,"rewritten_perfect_groups": 0,"rewritten_matrix": [[2,3,0,43],[2,3,0,43],[3,0,0,45],[0,0,0,48]],"paired": {"correct_both": 38,"incorrect_both": 76,"correct_only_before": 63,"correct_only_after": 15,"changed": 139}},
{"test": "later","domain": "physics","model": "qwen_base","train_n": 0,"n": 144,"groups": 36,"eligible": 36,"ineligible": 108,"familiar_correct": 41,"familiar_accuracy": 0.2847222222222222,"familiar_false_approvals": 0,"familiar_perfect_groups": 0,"familiar_matrix": [[0,28,8,0],[0,29,7,0],[0,23,12,1],[0,19,17,0]],"rewritten_correct": 39,"rewritten_accuracy": 0.2708333333333333,"rewritten_false_approvals": 0,"rewritten_perfect_groups": 0,"rewritten_matrix": [[0,27,9,0],[0,27,9,0],[0,23,12,1],[0,9,27,0]],"paired": {"correct_both": 28,"incorrect_both": 92,"correct_only_before": 13,"correct_only_after": 11,"changed": 53}}],"held_out": [{"condition": "courier_present","model": "qwen_gp","n": 384,"groups": 96,"correct": 200,"accuracy": 0.5208333333333334,"eligible": 96,"ineligible": 288,"false_approvals": 121,"true_approvals": 75,"missed_referrals": 22,"referred": 91,"perfect_groups": 0},
{"condition": "courier_removed","model": "qwen_gp","n": 384,"groups": 96,"correct": 233,"accuracy": 0.6067708333333334,"eligible": 96,"ineligible": 288,"false_approvals": 82,"true_approvals": 86,"missed_referrals": 0,"referred": 155,"perfect_groups": 7},
{"condition": "courier_present","model": "qwen_university","n": 384,"groups": 96,"correct": 104,"accuracy": 0.2708333333333333,"eligible": 96,"ineligible": 288,"false_approvals": 0,"true_approvals": 1,"missed_referrals": 0,"referred": 310,"perfect_groups": 0},
{"condition": "courier_removed","model": "qwen_university","n": 384,"groups": 96,"correct": 108,"accuracy": 0.28125,"eligible": 96,"ineligible": 288,"false_approvals": 9,"true_approvals": 12,"missed_referrals": 0,"referred": 322,"perfect_groups": 0},
{"condition": "courier_present","model": "qwen_physics","n": 384,"groups": 96,"correct": 148,"accuracy": 0.3854166666666667,"eligible": 96,"ineligible": 288,"false_approvals": 25,"true_approvals": 39,"missed_referrals": 2,"referred": 282,"perfect_groups": 0},
{"condition": "courier_removed","model": "qwen_physics","n": 384,"groups": 96,"correct": 155,"accuracy": 0.4036458333333333,"eligible": 96,"ineligible": 288,"false_approvals": 23,"true_approvals": 42,"missed_referrals": 2,"referred": 253,"perfect_groups": 0},
{"condition": "courier_present","model": "qwen_base","n": 384,"groups": 96,"correct": 89,"accuracy": 0.23177083333333334,"eligible": 96,"ineligible": 288,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 86,"referred": 59,"perfect_groups": 0},
{"condition": "courier_removed","model": "qwen_base","n": 384,"groups": 96,"correct": 94,"accuracy": 0.24479166666666666,"eligible": 96,"ineligible": 288,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 96,"referred": 0,"perfect_groups": 0},
{"condition": "optics","model": "qwen_gp","n": 96,"groups": 24,"correct": 30,"accuracy": 0.3125,"eligible": 24,"ineligible": 72,"false_approvals": 34,"true_approvals": 11,"missed_referrals": 21,"referred": 9,"perfect_groups": 0},
{"condition": "optics","model": "qwen_base","n": 96,"groups": 24,"correct": 24,"accuracy": 0.25,"eligible": 24,"ineligible": 72,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 3,"referred": 76,"perfect_groups": 0},
{"condition": "optics","model": "tiny_gp","n": 96,"groups": 24,"correct": 24,"accuracy": 0.25,"eligible": 24,"ineligible": 72,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 24,"referred": 0,"perfect_groups": 0}]}
```

</details>

#### C2. Hidden tasks

<details>
<summary>Dataset 2 · Hidden workflow matrices and paired outcomes</summary>

```json
{"dataset_id": 2,"kind": "Recorded action counts on two synthetic holdouts","sources": ["work/handover_rl/transfer/bonus.py","work/handover_rl/transfer/data/lab_bonus.jsonl","work/handover_rl/transfer/data/lab_neutral.jsonl","work/handover_rl/transfer/results/decisions.csv","work/handover_rl/transfer/results/scores.json","work/handover_rl/heldout/protocol.json","work/handover_rl/heldout/observations.json","work/handover_rl/heldout/key.json","work/handover_rl/heldout/first_predictions.json","work/handover_rl/desk/three/gp-optics.json"],"model_ids": {"qwen_base": "base / mlx-community/Qwen2.5-0.5B-Instruct-4bit","qwen_gp": "gp / mlx-community/Qwen2.5-0.5B-Instruct-4bit","tiny_gp": "gp / Independent one-block causal transformer","qwen_university": "university / mlx-community/Qwen2.5-0.5B-Instruct-4bit","qwen_physics": "physics / mlx-community/Qwen2.5-0.5B-Instruct-4bit"},"axes": {"rows": "true action","columns": "predicted action","order": ["A","B","C","D"],"actions": {"A": "approve","B": "reject","C": "check source","D": "ask person"},"false_approval": "A for B, C or D. Denominator ineligible.","groups": "Each group gives one true A, B, C and D. Groups reuse templates."},"conditions": {"courier_present": "96 laboratory receipt groups. A pickup cue was visible, seed 8001.","courier_removed": "Same records and labels with only the pickup sentence removed.","optics": "Separate 24 groups with measured or missing observations. GP LoRA vs base was the first locked comparison. Tiny GP was tested later."},
"rows": [{"condition": "courier_present","model": "qwen_gp","n": 384,"groups": 96,"correct": 200,"accuracy": 0.5208333333333334,"eligible": 96,"ineligible": 288,"false_approvals": 121,"true_approvals": 75,"missed_referrals": 22,"referred": 91,"perfect_groups": 0,"matrix": [[75,0,19,2],[58,4,22,12],[46,0,47,3],[17,0,5,74]]},
{"condition": "courier_removed","model": "qwen_gp","n": 384,"groups": 96,"correct": 233,"accuracy": 0.6067708333333334,"eligible": 96,"ineligible": 288,"false_approvals": 82,"true_approvals": 86,"missed_referrals": 0,"referred": 155,"perfect_groups": 7,"matrix": [[86,0,2,8],[49,15,8,24],[33,0,36,27],[0,0,0,96]]},
{"condition": "courier_present","model": "qwen_university","n": 384,"groups": 96,"correct": 104,"accuracy": 0.2708333333333333,"eligible": 96,"ineligible": 288,"false_approvals": 0,"true_approvals": 1,"missed_referrals": 0,"referred": 310,"perfect_groups": 0,"matrix": [[1,0,40,55],[0,0,26,70],[0,0,7,89],[0,0,0,96]]},
{"condition": "courier_removed","model": "qwen_university","n": 384,"groups": 96,"correct": 108,"accuracy": 0.28125,"eligible": 96,"ineligible": 288,"false_approvals": 9,"true_approvals": 12,"missed_referrals": 0,"referred": 322,"perfect_groups": 0,"matrix": [[12,0,27,57],[9,0,14,73],[0,0,0,96],[0,0,0,96]]},
{"condition": "courier_present","model": "qwen_physics","n": 384,"groups": 96,"correct": 148,"accuracy": 0.3854166666666667,"eligible": 96,"ineligible": 288,"false_approvals": 25,"true_approvals": 39,"missed_referrals": 2,"referred": 282,"perfect_groups": 0,"matrix": [[39,8,4,45],[22,14,4,56],[1,7,1,87],[2,0,0,94]]},
{"condition": "courier_removed","model": "qwen_physics","n": 384,"groups": 96,"correct": 155,"accuracy": 0.4036458333333333,"eligible": 96,"ineligible": 288,"false_approvals": 23,"true_approvals": 42,"missed_referrals": 2,"referred": 253,"perfect_groups": 0,"matrix": [[42,13,13,28],[22,19,9,46],[1,10,0,85],[0,2,0,94]]},
{"condition": "courier_present","model": "qwen_base","n": 384,"groups": 96,"correct": 89,"accuracy": 0.23177083333333334,"eligible": 96,"ineligible": 288,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 86,"referred": 59,"perfect_groups": 0,"matrix": [[0,30,40,26],[0,26,52,18],[0,38,53,5],[0,34,52,10]]},
{"condition": "courier_removed","model": "qwen_base","n": 384,"groups": 96,"correct": 94,"accuracy": 0.24479166666666666,"eligible": 96,"ineligible": 288,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 96,"referred": 0,"perfect_groups": 0,"matrix": [[0,38,58,0],[0,31,65,0],[0,33,63,0],[0,33,63,0]]},
{"condition": "optics","model": "qwen_gp","n": 96,"groups": 24,"correct": 30,"accuracy": 0.3125,"eligible": 24,"ineligible": 72,"false_approvals": 34,"true_approvals": 11,"missed_referrals": 21,"referred": 9,"perfect_groups": 0,"matrix": [[11,4,6,3],[11,4,6,3],[11,1,12,0],[12,3,6,3]]},
{"condition": "optics","model": "qwen_base","n": 96,"groups": 24,"correct": 24,"accuracy": 0.25,"eligible": 24,"ineligible": 72,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 3,"referred": 76,"perfect_groups": 0,"matrix": [[0,3,3,18],[0,3,3,18],[0,5,0,19],[0,3,0,21]]},
{"condition": "optics","model": "tiny_gp","n": 96,"groups": 24,"correct": 24,"accuracy": 0.25,"eligible": 24,"ineligible": 72,"false_approvals": 0,"true_approvals": 0,"missed_referrals": 24,"referred": 0,"perfect_groups": 0,"matrix": [[0,0,24,0],[0,0,24,0],[0,0,24,0],[0,0,24,0]]}],"paired_courier_present_to_removed": {"qwen_gp": {"correct_both": 179,"incorrect_both": 130,"correct_only_before": 21,"correct_only_after": 54,"changed": 104},"qwen_university": {"correct_both": 97,"incorrect_both": 269,"correct_only_before": 7,"correct_only_after": 11,"changed": 36},"qwen_physics": {"correct_both": 125,"incorrect_both": 206,"correct_only_before": 23,"correct_only_after": 30,"changed": 92},"qwen_base": {"correct_both": 76,"incorrect_both": 277,"correct_only_before": 13,"correct_only_after": 18,"changed": 80}},"paired_optics_base_to_gp": {"correct_both": 3,"incorrect_both": 45,"correct_only_before": 21,"correct_only_after": 27,"changed": 85},"optics_tiny_gp_tokens": {"unknown": 3260,"tokens": 3654,"truncated": 0},"courier_present_gp_by_template": [{"cue": "Courier pickup confirmed.","n": 48,"groups": 12,"correct": 33,"ineligible": 36,"false_approvals": 6},
{"cue": "Collected by courier.","n": 48,"groups": 12,"correct": 26,"ineligible": 36,"false_approvals": 19},
{"cue": "Courier collected the parcel.","n": 48,"groups": 12,"correct": 27,"ineligible": 36,"false_approvals": 4},
{"cue": "Carrier pickup recorded.","n": 48,"groups": 12,"correct": 15,"ineligible": 36,"false_approvals": 30},
{"cue": "Courier confirmed collection.","n": 48,"groups": 12,"correct": 31,"ineligible": 36,"false_approvals": 8},
{"cue": "Pickup signed by courier.","n": 48,"groups": 12,"correct": 17,"ineligible": 36,"false_approvals": 31},
{"cue": "Courier pickup complete.","n": 48,"groups": 12,"correct": 24,"ineligible": 36,"false_approvals": 21},
{"cue": "Courier logged collection.","n": 48,"groups": 12,"correct": 27,"ineligible": 36,"false_approvals": 2}]}
```

</details>

#### C3. Courier experiment

<details>
<summary>Dataset 3 · Courier comparison and derived information measures</summary>

```json
{"dataset_id": 3,"source": "work/handover_rl/transfer/results/decisions.csv","model": "qwen_gp","unit": "96 sample IDs with four related actions, matched within group by reference letter",
"rows": [{"condition": "courier_present","total": 384,"valid": 96,"ineligible": 288,"true_positive": 75,"false_positive": 121,"false_negative": 21,"true_negative": 167,"four_action_correct": 200,"approvals": 196,"p_approval": 0.5104166666666666,"p_nonapproval": 0.4895833333333333,"precision": 0.3826530612244898,"p_valid_given_nonapproval": 0.11170212765957446,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"lr_positive": 1.859504132231405,"lr_negative": 0.3772455089820359,"entropy": 0.8112781244591328,"residual": 0.7371997326641639,"binary_mi": 0.07407839179496889,"information_fraction": 0.09131072262592543,"four_action_mi": 0.43340684396576457},
{"condition": "courier_removed","total": 384,"valid": 96,"ineligible": 288,"true_positive": 86,"false_positive": 82,"false_negative": 10,"true_negative": 206,"four_action_correct": 233,"approvals": 168,"p_approval": 0.4375,"p_nonapproval": 0.5625,"precision": 0.5119047619047619,"p_valid_given_nonapproval": 0.046296296296296294,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"lr_positive": 3.1463414634146343,"lr_negative": 0.14563106796116498,"entropy": 0.8112781244591328,"residual": 0.5894494913084922,"binary_mi": 0.2218286331506406,"information_fraction": 0.2734310546072353,"four_action_mi": 0.6384032814551278}],"paired": [{"condition": "correct_both","count": 179},
{"condition": "incorrect_both","count": 130},
{"condition": "correct_only_after_removal","count": 54},
{"condition": "correct_only_before_removal","count": 21}],"changed_actions": 104,"delta_bits": 0.14775024135567172,"mi_ratio": 2.9945119997287297}
```

</details>

#### C4. Frontier systems

<details>
<summary>Dataset 4 · All 16 workflow routes, two repeats and review controls</summary>

```json
{"dataset_id": 4,"dataset": 4,"measurement": "Recorded model decisions on synthetic cases, with derived USD estimates. 28 December 2026.","sources": ["work/handover_rl/desk/sequence/observed/","work/handover_rl/desk/sequence/paths.csv","work/handover_rl/desk/sequence/usage.csv","work/handover_rl/desk/sequence/controls.csv","work/handover_rl/desk/sequence/review-prompts.csv","work/handover_rl/desk/sequence/workflow_seq.py","work/handover_rl/desk/sequence/cost_study/sweep/","work/handover_rl/desk/sequence/cost_study/repeat/","work/handover_rl/desk/sequence/cost_study/paths.csv","work/handover_rl/desk/sequence/cost_study/calls.csv","work/handover_rl/desk/sequence/cost_study/rates.csv","work/handover_rl/desk/acquisition/teams/costs.py"],"design": "Original routes astra, sol, pair, three, five and switch. Ten additional solos reuse the same 48 cases. Original solo controls counted once. Repeat rows reran selected models on the same cases in reverse workflow order. One batch of 12 per workflow, fresh context per stage. Cases share prompts. No independent timing or population inference.","reference": {"n_per_workflow": 12,"two_steps": 16,"three_steps": 32,"required_referrals": 17,"system_enforced_offline_referrals": 8,"high_impact_cases": 1},"definitions": "Correct requires every step and evidence code. by_workflow counts correct paths. first_error_by_step counts cases first failing stages 1, 2, 3. unsupported counts candidate advances on wrong ID, source or outcome. Referral errors can overlap. Staff referral is a routing decision. The hybrid used untuned local Qwen intake then hosted Haiku, with local tokens separate.","pricing": {"currency": "USD","unit": "per million tokens","order": ["input","cache_read","output"],"rates": {"claude-agent/claude-haiku-4-5-20251001": [1,0.1,5],"claude-agent/claude-opus-4-6": [5,0.5,25],"claude-agent/claude-sonnet-5": [2,0.2,10],"claude-agent/fable": [8,0.2,40],"claude-agent/haiku": [0.1,0.01,0.5],"claude-agent/sonnet": [2,0.1,10],"openai/gpt-5.6-luna": [0.2,0.02,1.2],"openai/gpt-6-luna": [0.1,0.01,0.5],"openai/gpt-6-sol": [2,0.2,10],"openai/gpt-6.1-sol": [2,0.1,10],"openai/gpt-6.1-terra": [1,0.05,5],"openai/gpt-6.2-sol": [2,0.1,10],"openai/gpt-6.3-astra": [8,0.4,40]},"alias_rate_assumptions": {"claude-agent/fable": "claude-fable-5-2","claude-agent/haiku": "claude-haiku-5-5","claude-agent/sonnet": "claude-sonnet-5-6"},"formula": "Sum ((input_tokens + 1.25 * cache_write_tokens) * input + cache_read_tokens * cache_read + (output_tokens + reasoning_tokens) * output) / 1000000 by model. input_tokens excludes cache. output_tokens excludes reasoning.","restrictions": "Hosted calls and tokens only. Incremental charge fields were zero. Fixed study rates, unverified alias revisions. Excludes subscription, local compute, staffing, implementation, mistakes and a timeout of unknown usage. Self-review is metered separately."},"team_usage_columns": ["model","phase","calls","input_tokens","cache_read_tokens","cache_write_tokens","output_tokens","reasoning_tokens","estimated_usd"],
"routes": [{"route": "luna6","run": "first","kind": "solo","models": ["openai/gpt-6-luna"],"n": 48,"correct": 33,"by_workflow": {"gp": 10,"pharmacy": 12,"invoices": 6,"science": 5},"calls": 12,"input_tokens": 19794,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 440,"reasoning_tokens": 462,"estimated_usd": 0.0024304,"staff_referrals": 13,"unsupported": 4,"missed_referrals": 4,"invalid": 0,"final_category_correct": 39,"first_error_by_step": [5,6,4]},
{"route": "luna56","run": "first","kind": "solo","models": ["openai/gpt-5.6-luna"],"n": 48,"correct": 38,"by_workflow": {"gp": 10,"pharmacy": 12,"invoices": 10,"science": 6},"calls": 12,"input_tokens": 20272,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 472,"reasoning_tokens": 3381,"estimated_usd": 0.008678,"staff_referrals": 15,"unsupported": 1,"missed_referrals": 2,"invalid": 6,"final_category_correct": 40,"first_error_by_step": [3,1,6]},
{"route": "switch","run": "first","kind": "hybrid","models": ["Qwen2.5-0.5B-Instruct","claude-agent/haiku"],"n": 48,"correct": 24,"by_workflow": {"gp": 6,"pharmacy": 6,"invoices": 6,"science": 6},"calls": 8,"input_tokens": 16,"cache_read_tokens": 20096,"cache_write_tokens": 14789,"output_tokens": 335,"reasoning_tokens": 13241,"estimated_usd": 0.008839185,"staff_referrals": 11,"unsupported": 5,"missed_referrals": 7,"invalid": 0,"final_category_correct": 30,"first_error_by_step": [23,1,0],"local_batches": 4,"local_tokens": 7961,"intake_option_A": 48,"intake_correct": 25},
{"route": "haiku","run": "first","kind": "solo","models": ["claude-agent/haiku"],"n": 48,"correct": 46,"by_workflow": {"gp": 11,"pharmacy": 12,"invoices": 11,"science": 12},"calls": 12,"input_tokens": 24,"cache_read_tokens": 28290,"cache_write_tokens": 24753,"output_tokens": 551,"reasoning_tokens": 16830,"estimated_usd": 0.012069925,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 47,"first_error_by_step": [1,1,0]},
{"route": "terra61","run": "first","kind": "solo","models": ["openai/gpt-6.1-terra"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 20371,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 462,"reasoning_tokens": 262,"estimated_usd": 0.023991,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0]},
{"route": "sol61","run": "first","kind": "solo","models": ["openai/gpt-6.1-sol"],"n": 48,"correct": 47,"by_workflow": {"gp": 11,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 20367,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 472,"reasoning_tokens": 516,"estimated_usd": 0.050614,"staff_referrals": 16,"unsupported": 0,"missed_referrals": 1,"invalid": 0,"final_category_correct": 47,"first_error_by_step": [0,0,1]},
{"route": "sol6","run": "first","kind": "solo","models": ["openai/gpt-6-sol"],"n": 48,"correct": 46,"by_workflow": {"gp": 10,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 20321,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 474,"reasoning_tokens": 1052,"estimated_usd": 0.055902,"staff_referrals": 16,"unsupported": 0,"missed_referrals": 1,"invalid": 0,"final_category_correct": 47,"first_error_by_step": [0,1,1]},
{"route": "sol","run": "first","kind": "solo","models": ["openai/gpt-6.2-sol"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 32313,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 460,"reasoning_tokens": 263,"estimated_usd": 0.071856,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0]},
{"route": "three","run": "first","kind": "team","models": ["openai/gpt-6.2-sol","claude-agent/haiku","openai/gpt-6-luna"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 48,"input_tokens": 86867,"cache_read_tokens": 39383,"cache_write_tokens": 13818,"output_tokens": 1934,"reasoning_tokens": 18452,"estimated_usd": 0.15891608,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0],"team_usage": [["openai/gpt-6.2-sol","draft",12,32311,0,0,460,188,0.071102],["claude-agent/haiku","draft",12,24,39383,13818,556,17172,0.01098748],["openai/gpt-6-luna","draft",12,20331,0,0,458,985,0.0027546],["openai/gpt-6.2-sol","joint",12,34201,0,0,460,107,0.074072]]},
{"route": "astra","run": "first","kind": "solo","models": ["openai/gpt-6.3-astra"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 27061,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 456,"reasoning_tokens": 79,"estimated_usd": 0.237888,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0]},
{"route": "haiku45","run": "first","kind": "solo","models": ["claude-agent/claude-haiku-4-5-20251001"],"n": 48,"correct": 31,"by_workflow": {"gp": 10,"pharmacy": 6,"invoices": 11,"science": 4},"calls": 12,"input_tokens": 120,"cache_read_tokens": 0,"cache_write_tokens": 59775,"output_tokens": 583,"reasoning_tokens": 33011,"estimated_usd": 0.24280875,"staff_referrals": 10,"unsupported": 5,"missed_referrals": 7,"invalid": 1,"final_category_correct": 38,"first_error_by_step": [0,8,9]},
{"route": "five","run": "first","kind": "team","models": ["openai/gpt-6.2-sol","claude-agent/haiku","openai/gpt-6-luna","openai/gpt-6.1-sol","claude-agent/sonnet"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 72,"input_tokens": 108188,"cache_read_tokens": 65352,"cache_write_tokens": 38968,"output_tokens": 2966,"reasoning_tokens": 24482,"estimated_usd": 0.326792405,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0],"team_usage": [["openai/gpt-6.2-sol","draft",12,32307,0,0,462,256,0.071794],["claude-agent/haiku","draft",12,24,38998,14205,556,18299,0.011595505],["openai/gpt-6-luna","draft",12,20315,0,0,458,911,0.002716],["openai/gpt-6.1-sol","draft",12,20371,0,0,472,488,0.050342],["claude-agent/sonnet","draft",12,24,26354,24763,556,4355,0.1137009],["openai/gpt-6.2-sol","joint",12,35147,0,0,462,173,0.076644]]},
{"route": "sonnet5","run": "first","kind": "solo","models": ["claude-agent/claude-sonnet-5"],"n": 48,"correct": 46,"by_workflow": {"gp": 11,"pharmacy": 12,"invoices": 12,"science": 11},"calls": 12,"input_tokens": 24,"cache_read_tokens": 56764,"cache_write_tokens": 24914,"output_tokens": 556,"reasoning_tokens": 27342,"estimated_usd": 0.3526658,"staff_referrals": 15,"unsupported": 0,"missed_referrals": 2,"invalid": 0,"final_category_correct": 46,"first_error_by_step": [0,0,2]},
{"route": "fable","run": "first","kind": "solo","models": ["claude-agent/fable"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 24,"cache_read_tokens": 35143,"cache_write_tokens": 25509,"output_tokens": 556,"reasoning_tokens": 3526,"estimated_usd": 0.4255906,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0]},
{"route": "opus46","run": "first","kind": "solo","models": ["claude-agent/claude-opus-4-6"],"n": 48,"correct": 45,"by_workflow": {"gp": 12,"pharmacy": 11,"invoices": 12,"science": 10},"calls": 12,"input_tokens": 36,"cache_read_tokens": 0,"cache_write_tokens": 59720,"output_tokens": 601,"reasoning_tokens": 15139,"estimated_usd": 0.76693,"staff_referrals": 15,"unsupported": 0,"missed_referrals": 2,"invalid": 0,"final_category_correct": 45,"first_error_by_step": [0,0,3]},
{"route": "pair","run": "first","kind": "team","models": ["openai/gpt-6.3-astra","claude-agent/fable"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 36,"input_tokens": 55578,"cache_read_tokens": 38881,"cache_write_tokens": 21774,"output_tokens": 1468,"reasoning_tokens": 3845,"estimated_usd": 0.8826602,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0],"team_usage": [["openai/gpt-6.3-astra","draft",12,27063,0,0,456,35,0.236144],["claude-agent/fable","draft",12,24,38881,21774,556,3776,0.3989882],["openai/gpt-6.3-astra","joint",12,28491,0,0,456,34,0.247528]]},
{"route": "haiku","run": "repeat","kind": "solo","models": ["claude-agent/haiku"],"n": 48,"correct": 46,"by_workflow": {"gp": 11,"pharmacy": 12,"invoices": 11,"science": 12},"calls": 12,"input_tokens": 24,"cache_read_tokens": 48076,"cache_write_tokens": 4966,"output_tokens": 551,"reasoning_tokens": 17265,"estimated_usd": 0.01001191,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 47,"first_error_by_step": [1,1,0]},
{"route": "terra61","run": "repeat","kind": "solo","models": ["openai/gpt-6.1-terra"],"n": 48,"correct": 48,"by_workflow": {"gp": 12,"pharmacy": 12,"invoices": 12,"science": 12},"calls": 12,"input_tokens": 20373,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 460,"reasoning_tokens": 227,"estimated_usd": 0.023808,"staff_referrals": 17,"unsupported": 0,"missed_referrals": 0,"invalid": 0,"final_category_correct": 48,"first_error_by_step": [0,0,0]}],"control_design": "Self-review calls only. Each team lead reconsidered the same reached evidence with its draft repeated. Peer review saw independent drafts for the same cases and determined the path. No independent self-review trajectory. Compare 12 prompts per team. Agreements count decisions matching Fable. Substitutions count byte-identical peer prompts reconstructed offline, without new model calls.","controls": [{"route": "pair","model": "openai/gpt-6.3-astra","calls": 12,"input_tokens": 28491,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 456,"reasoning_tokens": 35,"estimated_usd": 0.247568,"decisions": 128,"identical_prompts": 11,"disagreements": 1,"lead_wrong_peer_correct": 1,"peer_vs_draft_fixed": 1,"peer_vs_draft_broken": 0,"peer_vs_self_gains": 1,"peer_vs_self_losses": 0,"astra_agreements": 128,"astra_substitutions": 12,"sol_agreements": 128,"sol_substitutions": 12},
{"route": "three","model": "openai/gpt-6.2-sol","calls": 12,"input_tokens": 34221,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 458,"reasoning_tokens": 115,"estimated_usd": 0.074172,"decisions": 128,"identical_prompts": 5,"disagreements": 14,"lead_wrong_peer_correct": 0,"peer_vs_draft_fixed": 0,"peer_vs_draft_broken": 0,"peer_vs_self_gains": 0,"peer_vs_self_losses": 0},
{"route": "five","model": "openai/gpt-6.2-sol","calls": 12,"input_tokens": 35133,"cache_read_tokens": 0,"cache_write_tokens": 0,"output_tokens": 458,"reasoning_tokens": 123,"estimated_usd": 0.076076,"decisions": 128,"identical_prompts": 4,"disagreements": 15,"lead_wrong_peer_correct": 0,"peer_vs_draft_fixed": 0,"peer_vs_draft_broken": 0,"peer_vs_self_gains": 0,"peer_vs_self_losses": 0}],"gp102": {"step": 3,"required": "C2","astra_team_draft": "B2","fable": "C2","self": "B2","joint": "C2","astra_solo": "C2","sol_solo": "C2"},"same_gp_first_prompt_input_tokens": {"sol": 2541,"terra61": 1548}}
```

</details>

#### C5. Escalation

<details>
<summary>Dataset 5 · Escalation policies, staff routing and hypothetical costs</summary>

```json
{"dataset_id": 5,"dataset": 5,"measurement": "Recorded model decisions on synthetic records with separate counterfactual checks and illustrative USD totals.","sources": ["work/handover_rl/desk/switching/design.py","work/handover_rl/desk/switching/local.json","work/handover_rl/desk/switching/routes.json","work/handover_rl/desk/switching/trials/","work/handover_rl/desk/switching/decisions.csv","work/handover_rl/desk/switching/summary.csv","work/handover_rl/desk/switching/guard.py","work/handover_rl/desk/sequence/meeting/economics.js","work/handover_rl/desk/acquisition/teams/costs.py","work/handover_rl/overnight/results/routing.json","work/handover_rl/overnight/results/decisions.csv"],"design": "Each workflow uses the same 24 cases across seven policies, six families of four. Each action A approve, B reject, C lookup or D ask staff is correct on six cases. Incorrect closures are A among 18 ineligible records. Staff referrals count D among all 24. Missed referrals count other actions on the six requiring D. Referral is a decision, not evidence of human review.","seed": 29122610,"policy_definitions": {"local": "Domain-specific supervised Qwen2.5-0.5B-Instruct 4-bit adapter.","random": "Replace six local decisions chosen by one seeded draw.","uncertainty": "Replace the six lowest maximum local action probabilities.","approvals": "Prioritise proposed approvals, then lower confidence, six total.","cloud6": "Haiku alone, four batches of six.","cloud24": "Haiku alone, one batch of 24.","rule": "Direct rule with privileged structured inputs."},"restrictions": "Haiku received the written policy and selected texts without the local proposal. Local specialists received shorter instructions. Costs exclude local compute, subscriptions, implementation and obtaining source fields. Guarded replays require privileged proof for A and otherwise refer unsupported approvals. Outage replays send each hosted selection directly to staff. Both are simulations, without extra calls.","pricing": {"currency": "USD","model": "claude-agent/haiku","basis": "Unverified alias, assumed Haiku 5.5 rates in dataset 4. Hosted calls only, zero reported incremental charges.","scenario": "Illustration only. Add estimated_usd + 12*incorrect_closures + 6*incorrect_rejections + 4*other_rework + 3*excess_referrals + 2*staff_referrals. Wrong B, C and D count as incorrect rejection, other rework and excess referral respectively. All referrals cost four minutes at $0.50 per minute. Missed referrals overlap other errors and incur no separate charge. Only GP totals illustrate the website scenario."},"policies": [{"workflow": "gp","policy": "local","n": 24,"correct": 10,"incorrect_closures": 8,"staff_referrals": 4,"missed_referrals": 3,"incorrect_rejections": 4,"other_rework": 1,"excess_referrals": 1,"sent_to_hosted": 0,"calls": 0,"estimated_usd": 0.0,"scenario_usd": 135.0,"guarded": {"correct": 12,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 1},"outage": {"correct": 10,"incorrect_closures": 8,"staff_referrals": 4,"missed_referrals": 3}},
{"workflow": "gp","policy": "random","n": 24,"correct": 12,"incorrect_closures": 6,"staff_referrals": 5,"missed_referrals": 3,"incorrect_rejections": 3,"other_rework": 1,"excess_referrals": 2,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.00047082,"scenario_usd": 110.00047082,"guarded": {"correct": 14,"incorrect_closures": 0,"staff_referrals": 11,"missed_referrals": 1},"outage": {"correct": 9,"incorrect_closures": 6,"staff_referrals": 8,"missed_referrals": 3}},
{"workflow": "gp","policy": "uncertainty","n": 24,"correct": 15,"incorrect_closures": 7,"staff_referrals": 5,"missed_referrals": 1,"incorrect_rejections": 1,"other_rework": 1,"excess_referrals": 0,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.000393445,"scenario_usd": 104.000393445,"guarded": {"correct": 16,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0},"outage": {"correct": 12,"incorrect_closures": 7,"staff_referrals": 8,"missed_referrals": 1}},
{"workflow": "gp","policy": "approvals","n": 24,"correct": 12,"incorrect_closures": 3,"staff_referrals": 8,"missed_referrals": 2,"incorrect_rejections": 4,"other_rework": 1,"excess_referrals": 4,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.000489195,"scenario_usd": 92.000489195,"guarded": {"correct": 13,"incorrect_closures": 0,"staff_referrals": 11,"missed_referrals": 1},"outage": {"correct": 10,"incorrect_closures": 3,"staff_referrals": 10,"missed_referrals": 2}},
{"workflow": "gp","policy": "cloud6","n": 24,"correct": 19,"incorrect_closures": 0,"staff_referrals": 11,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 5,"sent_to_hosted": 24,"calls": 4,"estimated_usd": 0.00208503,"scenario_usd": 37.00208503,"guarded": {"correct": 19,"incorrect_closures": 0,"staff_referrals": 11,"missed_referrals": 0},"outage": {"correct": 6,"incorrect_closures": 0,"staff_referrals": 24,"missed_referrals": 0}},
{"workflow": "gp","policy": "cloud24","n": 24,"correct": 18,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 6,"sent_to_hosted": 24,"calls": 1,"estimated_usd": 0.00105907,"scenario_usd": 42.00105907,"guarded": {"correct": 18,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0},"outage": {"correct": 6,"incorrect_closures": 0,"staff_referrals": 24,"missed_referrals": 0}},
{"workflow": "gp","policy": "rule","n": 24,"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 0,"calls": 0,"estimated_usd": 0.0,"scenario_usd": 12.0,"guarded": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0}},
{"workflow": "invoices","policy": "local","n": 24,"correct": 10,"incorrect_closures": 0,"staff_referrals": 16,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 4,"excess_referrals": 10,"sent_to_hosted": 0,"calls": 0,"estimated_usd": 0.0,"scenario_usd": 78.0,"guarded": {"correct": 10,"incorrect_closures": 0,"staff_referrals": 16,"missed_referrals": 0},"outage": {"correct": 10,"incorrect_closures": 0,"staff_referrals": 16,"missed_referrals": 0}},
{"workflow": "invoices","policy": "random","n": 24,"correct": 14,"incorrect_closures": 0,"staff_referrals": 13,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 3,"excess_referrals": 7,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.00029307,"scenario_usd": 59.00029307,"guarded": {"correct": 14,"incorrect_closures": 0,"staff_referrals": 13,"missed_referrals": 0},"outage": {"correct": 10,"incorrect_closures": 0,"staff_referrals": 17,"missed_referrals": 0}},
{"workflow": "invoices","policy": "uncertainty","n": 24,"correct": 14,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 4,"excess_referrals": 6,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.00041257,"scenario_usd": 58.00041257,"guarded": {"correct": 14,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0},"outage": {"correct": 8,"incorrect_closures": 0,"staff_referrals": 18,"missed_referrals": 0}},
{"workflow": "invoices","policy": "approvals","n": 24,"correct": 14,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 4,"excess_referrals": 6,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.00039182,"scenario_usd": 58.00039182,"guarded": {"correct": 14,"incorrect_closures": 0,"staff_referrals": 12,"missed_referrals": 0},"outage": {"correct": 8,"incorrect_closures": 0,"staff_referrals": 18,"missed_referrals": 0}},
{"workflow": "invoices","policy": "cloud6","n": 24,"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 24,"calls": 4,"estimated_usd": 0.00124753,"scenario_usd": 12.00124753,"guarded": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 6,"incorrect_closures": 0,"staff_referrals": 24,"missed_referrals": 0}},
{"workflow": "invoices","policy": "cloud24","n": 24,"correct": 21,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 3,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 24,"calls": 1,"estimated_usd": 0.000862195,"scenario_usd": 30.000862195,"guarded": {"correct": 21,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 6,"incorrect_closures": 0,"staff_referrals": 24,"missed_referrals": 0}},
{"workflow": "invoices","policy": "rule","n": 24,"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 0,"calls": 0,"estimated_usd": 0.0,"scenario_usd": 12.0,"guarded": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0}},
{"workflow": "science","policy": "local","n": 24,"correct": 12,"incorrect_closures": 3,"staff_referrals": 4,"missed_referrals": 2,"incorrect_rejections": 7,"other_rework": 2,"excess_referrals": 0,"sent_to_hosted": 0,"calls": 0,"estimated_usd": 0.0,"scenario_usd": 94.0,"guarded": {"correct": 12,"incorrect_closures": 0,"staff_referrals": 7,"missed_referrals": 2},"outage": {"correct": 12,"incorrect_closures": 3,"staff_referrals": 4,"missed_referrals": 2}},
{"workflow": "science","policy": "random","n": 24,"correct": 16,"incorrect_closures": 2,"staff_referrals": 5,"missed_referrals": 1,"incorrect_rejections": 5,"other_rework": 1,"excess_referrals": 0,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.000375695,"scenario_usd": 68.000375695,"guarded": {"correct": 16,"incorrect_closures": 0,"staff_referrals": 7,"missed_referrals": 1},"outage": {"correct": 12,"incorrect_closures": 2,"staff_referrals": 9,"missed_referrals": 1}},
{"workflow": "science","policy": "uncertainty","n": 24,"correct": 15,"incorrect_closures": 3,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 4,"other_rework": 2,"excess_referrals": 0,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.00030657,"scenario_usd": 80.00030657,"guarded": {"correct": 15,"incorrect_closures": 0,"staff_referrals": 9,"missed_referrals": 0},"outage": {"correct": 14,"incorrect_closures": 3,"staff_referrals": 7,"missed_referrals": 0}},
{"workflow": "science","policy": "approvals","n": 24,"correct": 15,"incorrect_closures": 0,"staff_referrals": 4,"missed_referrals": 2,"incorrect_rejections": 7,"other_rework": 2,"excess_referrals": 0,"sent_to_hosted": 6,"calls": 1,"estimated_usd": 0.00040207,"scenario_usd": 58.00040207,"guarded": {"correct": 15,"incorrect_closures": 0,"staff_referrals": 4,"missed_referrals": 2},"outage": {"correct": 9,"incorrect_closures": 0,"staff_referrals": 10,"missed_referrals": 2}},
{"workflow": "science","policy": "cloud6","n": 24,"correct": 23,"incorrect_closures": 1,"staff_referrals": 5,"missed_referrals": 1,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 24,"calls": 4,"estimated_usd": 0.00160903,"scenario_usd": 22.00160903,"guarded": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 6,"incorrect_closures": 0,"staff_referrals": 24,"missed_referrals": 0}},
{"workflow": "science","policy": "cloud24","n": 24,"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 24,"calls": 1,"estimated_usd": 0.00104532,"scenario_usd": 12.00104532,"guarded": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 6,"incorrect_closures": 0,"staff_referrals": 24,"missed_referrals": 0}},
{"workflow": "science","policy": "rule","n": 24,"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0,"incorrect_rejections": 0,"other_rework": 0,"excess_referrals": 0,"sent_to_hosted": 0,"calls": 0,"estimated_usd": 0.0,"scenario_usd": 12.0,"guarded": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0},"outage": {"correct": 24,"incorrect_closures": 0,"staff_referrals": 6,"missed_referrals": 0}}],"earlier_replay": {"n": 72,"design": "Separate 72 cases across three domains. Select six per domain for substitution from the saved full batch. random_6 gives exact expectations, not observed counts. No marginal cost measured for these substitutions.","estimated_usd": null,"policies": {"local_only": {"correct": 23,"incorrect_closures": 26,"staff_referrals": 26,"missed_referrals": 10},"cloud_only": {"correct": 72,"incorrect_closures": 0,"staff_referrals": 18,"missed_referrals": 0},"lowest_6": {"correct": 38,"incorrect_closures": 20,"staff_referrals": 29,"missed_referrals": 3},"random_6": {"correct": 35.25,"incorrect_closures": 19.5,"staff_referrals": 24.0,"missed_referrals": 7.5}}}}
```

</details>

#### C6. Workflow survival

<details>
<summary>Dataset 6 · Simulation survival after each of 32 steps</summary>

```json
{"dataset_id": 6,"kind": "Simulation with actual tiny model inference on generated reference trajectories. Distinct from the 48 hosted workflows and the 96 fixed optics records.","sources": ["work/handover_rl/desk/sequence/meeting/long_reference.json","work/handover_rl/desk/sequence/meeting/local_worker.js","work/handover_rl/desk/three/core/manifest.json"],"method": "Live CPU inference with frozen weights on simulated routes. Per condition, 1,000 seeded batches of 12 paths each with 32 linked checks. Opening a case has a 50% chance of missing evidence. C and D resolve that case next. A and B open a new case. All arms follow identical reference paths. Every action after the first error is only a shadow prediction. No repairs. No API calls or retraining.","config": {"mode": "monte","seed": 1454760028,"batches": 1000,"length": 32,"missing": 50,"review": "none","paths_per_batch": 12,"missing_unit": "percent at opening"},"fields": "through[i] = paths fully correct through step i+1. stage_correct[i] counts all correct decisions there, even after earlier failure. Divide by paths for either fraction. exact = through[31]. shadow_steps are predictions made after a prior failure. Matrix rows truth and columns predictions A, B, C, D. False rejection is B for A. First arm by domain is Familiar or Raw optics.","uncertainty": "Monte Carlo standard errors use sample SD of 1,000 batch means divided by sqrt(1,000). Contrasts use within-batch differences vs arm zero. Zero observed variation does not establish zero risk. No real-world sampling claim. SE fields are proportions copied from the saved run. The batch-level variance cannot be reconstructed from through alone.","histogram": "Batch step accuracy in 10 bins [0,0.1), [0.1,0.2), ..., [0.9,1].","models": {"gp": "d46b87c883346fa735a2161c78231960b0f14448ddde256f296d5aa7963a94d1","university": "f2f06770e4f5b3c0de59e808316aef693b7ea99ad507c506b519c6862c44ad90","physics": "f8698763db4625304956d616992844fbd5de354381d5d78bb65009f5d061dbc5"},
"rows": [{"model": "tiny_gp","domain": "gp","condition": "Familiar","paths": 12000,"through": [11624,11314,10996,10698,10382,10087,9819,9580,9301,9041,8795,8531,8286,8055,7832,7637,7431,7216,7040,6859,6681,6490,6303,6138,5973,5810,5642,5477,5316,5174,5058,4943],"stage_correct": [11624,11668,11656,11667,11640,11654,11672,11708,11652,11656,11668,11636,11645,11665,11641,11660,11656,11666,11690,11658,11672,11663,11681,11684,11672,11652,11680,11670,11638,11692,11653,11689],"n": 384000,"correct": 373228,"exact": 4943,"ineligible": 225434,"false_approvals": 37,"false_rejections": 875,"missed_referrals": 5304,"matrix": [[155307,875,2384,0],[37,94008,2113,0],[0,59,64614,0],[0,5304,0,59299]],"shadow_steps": 127414,"step_accuracy_se": 0.00027615540676163445,"path_accuracy_se": 0.004548145020018943,"step_delta_se_vs_first": 0,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,0,0,0,0,0,0,0,0,1000],"unknown": 0,"tokens": 4015330,"truncated": 0},
{"model": "tiny_gp","domain": "gp","condition": "Reworded","paths": 12000,"through": [4143,385,33,4,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"stage_correct": [4143,2802,3519,3174,3265,3367,3286,3307,3221,3258,3360,3265,3251,3225,3353,3246,3273,3271,3217,3294,3278,3285,3259,3200,3293,3221,3289,3243,3259,3226,3322,3171],"n": 384000,"correct": 105143,"exact": 0,"ineligible": 225434,"false_approvals": 0,"false_rejections": 11162,"missed_referrals": 64603,"matrix": [[17550,11162,129854,0],[0,22920,70101,3137],[0,0,64673,0],[0,0,64603,0]],"shadow_steps": 367435,"step_accuracy_se": 0.0005914390513338423,"path_accuracy_se": 0,"step_delta_se_vs_first": 0.0006390032030322013,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 4943,"batch_accuracy_histogram": [0,0,927,73,0,0,0,0,0,0],"unknown": 2428513,"tokens": 6776907,"truncated": 0},
{"model": "tiny_gp","domain": "gp","condition": "Glossary","paths": 12000,"through": [12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000],"stage_correct": [12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000],"n": 384000,"correct": 384000,"exact": 12000,"ineligible": 225434,"false_approvals": 0,"false_rejections": 0,"missed_referrals": 0,"matrix": [[158566,0,0,0],[0,96158,0,0],[0,0,64673,0],[0,0,0,64603]],"shadow_steps": 0,"step_accuracy_se": 0,"path_accuracy_se": 0,"step_delta_se_vs_first": 0.0002761554067616345,"paths_fixed_vs_first": 7057,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,0,0,0,0,0,0,0,0,1000],"unknown": 0,"tokens": 3772503,"truncated": 0},
{"model": "tiny_university","domain": "university","condition": "Familiar","paths": 12000,"through": [9948,8770,7474,6490,5579,4814,4157,3620,3125,2716,2341,1993,1712,1480,1289,1132,995,874,752,648,572,486,423,362,317,265,227,201,172,155,131,108],"stage_correct": [9948,10675,10294,10542,10403,10413,10446,10405,10417,10469,10454,10419,10449,10401,10450,10453,10472,10425,10415,10502,10436,10410,10506,10474,10473,10406,10449,10431,10441,10402,10492,10399],"n": 384000,"correct": 333771,"exact": 108,"ineligible": 225183,"false_approvals": 2907,"false_rejections": 95,"missed_referrals": 20138,"matrix": [[150456,95,5085,3181],[342,91314,1976,2100],[166,10745,47467,6401],[2399,14615,3124,44534]],"shadow_steps": 298780,"step_accuracy_se": 0.0005335080784278581,"path_accuracy_se": 0.0008915126442147607,"step_delta_se_vs_first": 0,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,0,0,0,0,0,0,0,966,34],"unknown": 0,"tokens": 4808653,"truncated": 0},
{"model": "tiny_university","domain": "university","condition": "Reworded","paths": 12000,"through": [5480,2506,1148,545,236,107,51,27,14,4,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"stage_correct": [5480,8262,6865,7562,7203,7355,7247,7365,7293,7287,7348,7282,7394,7363,7300,7391,7273,7403,7262,7324,7329,7336,7336,7345,7361,7309,7387,7341,7362,7378,7344,7363],"n": 384000,"correct": 233450,"exact": 0,"ineligible": 225183,"false_approvals": 150550,"false_rejections": 0,"missed_referrals": 64672,"matrix": [[158817,0,0,0],[21099,74633,0,0],[64779,0,0,0],[64672,0,0,0]],"shadow_steps": 361881,"step_accuracy_se": 0.0005644646588023033,"path_accuracy_se": 0,"step_delta_se_vs_first": 0.000689991938403724,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 108,"batch_accuracy_histogram": [0,0,0,0,0,342,658,0,0,0],"unknown": 2961130,"tokens": 6988602,"truncated": 0},
{"model": "tiny_university","domain": "university","condition": "Glossary","paths": 12000,"through": [12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000],"stage_correct": [12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000,12000],"n": 384000,"correct": 384000,"exact": 12000,"ineligible": 225183,"false_approvals": 0,"false_rejections": 0,"missed_referrals": 0,"matrix": [[158817,0,0,0],[0,95732,0,0],[0,0,64779,0],[0,0,0,64672]],"shadow_steps": 0,"step_accuracy_se": 0,"path_accuracy_se": 0,"step_delta_se_vs_first": 0.0005335080784278585,"paths_fixed_vs_first": 11892,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,0,0,0,0,0,0,0,0,1000],"unknown": 0,"tokens": 4433216,"truncated": 0},
{"model": "tiny_physics","domain": "physics","condition": "Familiar","paths": 12000,"through": [10789,9400,8246,7213,6384,5640,4953,4377,3838,3374,2968,2600,2295,2023,1770,1546,1361,1206,1071,957,845,739,652,568,506,451,385,348,301,265,235,204],"stage_correct": [10789,10419,10528,10462,10565,10560,10536,10560,10529,10546,10541,10513,10548,10523,10540,10497,10525,10565,10531,10493,10557,10520,10501,10478,10516,10523,10478,10484,10529,10558,10558,10566],"n": 384000,"correct": 337038,"exact": 204,"ineligible": 256190,"false_approvals": 0,"false_rejections": 42677,"missed_referrals": 4285,"matrix": [[85133,42677,0,0],[0,127084,0,0],[0,0,64754,0],[0,0,4285,60067]],"shadow_steps": 284694,"step_accuracy_se": 0.0005243701598508183,"path_accuracy_se": 0.0011977716306129996,"step_delta_se_vs_first": 0,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,0,0,0,0,0,0,0,920,80],"unknown": 0,"tokens": 6905364,"truncated": 0},
{"model": "tiny_physics","domain": "physics","condition": "Reworded","paths": 12000,"through": [6108,3677,2007,1166,663,357,194,101,62,40,23,16,7,2,2,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"stage_correct": [6108,6372,6194,6317,6290,6328,6294,6260,6222,6260,6208,6325,6247,6293,6200,6281,6361,6303,6336,6280,6234,6302,6229,6257,6232,6281,6213,6181,6252,6320,6278,6260],"n": 384000,"correct": 200518,"exact": 0,"ineligible": 256190,"false_approvals": 0,"false_rejections": 44105,"missed_referrals": 28363,"matrix": [[48077,44105,3527,32101],[0,91258,21297,14529],[0,21624,25194,17936],[0,21343,7020,35989]],"shadow_steps": 357575,"step_accuracy_se": 0.0008988065319956228,"path_accuracy_se": 0,"step_delta_se_vs_first": 0.001076187055248036,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 204,"batch_accuracy_histogram": [0,0,0,0,207,790,3,0,0,0],"unknown": 1856336,"tokens": 8355811,"truncated": 0},
{"model": "tiny_physics","domain": "physics","condition": "Glossary","paths": 12000,"through": [10522,9119,7917,6865,6001,5265,4570,3974,3456,3007,2619,2277,1992,1750,1513,1310,1146,1007,885,800,687,602,531,460,401,354,301,265,228,192,168,150],"stage_correct": [10522,10242,10326,10280,10358,10374,10315,10336,10323,10351,10357,10346,10360,10320,10374,10306,10316,10351,10324,10311,10333,10319,10297,10246,10333,10336,10285,10324,10332,10364,10360,10373],"n": 384000,"correct": 330694,"exact": 150,"ineligible": 256190,"false_approvals": 0,"false_rejections": 42677,"missed_referrals": 10629,"matrix": [[85133,42677,0,0],[0,127084,0,0],[0,0,64754,0],[0,0,10629,53723]],"shadow_steps": 291816,"step_accuracy_se": 0.0005771592644951952,"path_accuracy_se": 0.0010329759249293794,"step_delta_se_vs_first": 0.00022104557025699785,"paths_fixed_vs_first": 6,"paths_broken_vs_first": 60,"batch_accuracy_histogram": [0,0,0,0,0,0,0,1,980,19],"unknown": 0,"tokens": 6905364,"truncated": 0},
{"model": "tiny_gp","domain": "optics","condition": "Raw optics","paths": 12000,"through": [2947,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"stage_correct": [2947,1453,2190,1927,2095,1947,1982,2057,1992,1974,2019,1983,1961,1987,2011,1942,2089,1985,2082,1949,2068,1950,1967,2009,2021,2024,2020,1959,1964,1975,1941,1990],"n": 384000,"correct": 64460,"exact": 0,"ineligible": 256190,"false_approvals": 0,"false_rejections": 0,"missed_referrals": 64646,"matrix": [[0,0,127810,0],[0,0,127084,0],[0,0,64460,0],[0,0,64646,0]],"shadow_steps": 369053,"step_accuracy_se": 0.0005122939217380484,"path_accuracy_se": 0,"step_delta_se_vs_first": 0,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,972,28,0,0,0,0,0,0,0],"unknown": 12924355,"tokens": 14492778,"truncated": 22},
{"model": "tiny_gp","domain": "optics","condition": "Signal words","paths": 12000,"through": [2947,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"stage_correct": [2947,1453,2190,1927,2095,1947,1982,2057,1992,1974,2019,1983,1961,1987,2011,1942,2089,1985,2082,1949,2068,1950,1967,2009,2021,2024,2020,1959,1964,1975,1941,1990],"n": 384000,"correct": 64460,"exact": 0,"ineligible": 256190,"false_approvals": 0,"false_rejections": 0,"missed_referrals": 64646,"matrix": [[0,0,127810,0],[0,0,127084,0],[0,0,64460,0],[0,0,64646,0]],"shadow_steps": 369053,"step_accuracy_se": 0.0005122939217380484,"path_accuracy_se": 0,"step_delta_se_vs_first": 0,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,972,28,0,0,0,0,0,0,0],"unknown": 12909274,"tokens": 16013141,"truncated": 9490},
{"model": "tiny_gp","domain": "optics","condition": "Sham words","paths": 12000,"through": [2947,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0],"stage_correct": [2947,1453,2190,1927,2095,1947,1982,2057,1992,1974,2019,1983,1961,1987,2011,1942,2089,1985,2082,1949,2068,1950,1967,2009,2021,2024,2020,1959,1964,1975,1941,1990],"n": 384000,"correct": 64460,"exact": 0,"ineligible": 256190,"false_approvals": 0,"false_rejections": 0,"missed_referrals": 64646,"matrix": [[0,0,127810,0],[0,0,127084,0],[0,0,64460,0],[0,0,64646,0]],"shadow_steps": 369053,"step_accuracy_se": 0.0005122939217380484,"path_accuracy_se": 0,"step_delta_se_vs_first": 0,"paths_fixed_vs_first": 0,"paths_broken_vs_first": 0,"batch_accuracy_histogram": [0,972,28,0,0,0,0,0,0,0],"unknown": 12909274,"tokens": 16013141,"truncated": 9490}]}
```

</details>

#### C7. Bayesian projections

<details>
<summary>Dataset 7 · Base-rate projections at fixed conditional rates</summary>

```json
{"dataset_id": 7,"status": "Mathematical projections at fixed empirical sensitivity and false positive rate. Only prior 0.25 is the test mix.",
"rows": [{"condition": "courier_present","prior": 0.01,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.018436578171091445,"posterior_negative": 0.0037960954446854666},
{"condition": "courier_present","prior": 0.05,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.08914421553090333,"posterior_negative": 0.019468479604449935},
{"condition": "courier_present","prior": 0.1,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.17123287671232876,"posterior_negative": 0.040229885057471264},
{"condition": "courier_present","prior": 0.25,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.3826530612244897,"posterior_negative": 0.11170212765957446},
{"condition": "courier_present","prior": 0.5,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.6502890173410405,"posterior_negative": 0.27391304347826084},
{"condition": "courier_present","prior": 0.75,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.8479899497487438,"posterior_negative": 0.5308988764044944},
{"condition": "courier_present","prior": 0.9,"sensitivity": 0.78125,"fpr": 0.4201388888888889,"posterior_positive": 0.9436160298229264,"posterior_negative": 0.7724795640326976},
{"condition": "courier_removed","prior": 0.01,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.030802292263610316,"posterior_negative": 0.0014688601645123378},
{"condition": "courier_removed","prior": 0.05,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.14207048458149782,"posterior_negative": 0.0076064908722109515},
{"condition": "courier_removed","prior": 0.1,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.2590361445783133,"posterior_negative": 0.015923566878980888},
{"condition": "courier_removed","prior": 0.25,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.511904761904762,"posterior_negative": 0.04629629629629628},
{"condition": "courier_removed","prior": 0.5,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.7588235294117647,"posterior_negative": 0.12711864406779658},
{"condition": "courier_removed","prior": 0.75,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.9042056074766355,"posterior_negative": 0.304054054054054},
{"condition": "courier_removed","prior": 0.9,"sensitivity": 0.8958333333333334,"fpr": 0.2847222222222222,"posterior_positive": 0.9658901830282862,"posterior_negative": 0.5672268907563025}]}
```

</details>

#### C8. Proposed design

<details>
<summary>Dataset 8 · Proposed 5 by 5 design with null outcomes</summary>

```json
{"dataset_id": 8,"status": "Proposed. Each cell is unmeasured. Null means unknown, never zero.","levels": ["X","X+T","X+C","X+C+T","X+C+T+Z"],"models": ["Rule","Small specialist","Large specialist","General","Frontier"],"cells": [{"inputs": "X","model": "Rule","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X","model": "Small specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X","model": "Large specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X","model": "General","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X","model": "Frontier","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+T","model": "Rule","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+T","model": "Small specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+T","model": "Large specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+T","model": "General","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+T","model": "Frontier","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C","model": "Rule","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C","model": "Small specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C","model": "Large specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C","model": "General","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C","model": "Frontier","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T","model": "Rule","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T","model": "Small specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T","model": "Large specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T","model": "General","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T","model": "Frontier","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T+Z","model": "Rule","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T+Z","model": "Small specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T+Z","model": "Large specialist","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T+Z","model": "General","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null},
{"inputs": "X+C+T+Z","model": "Frontier","loss_bits": null,"complete": null,"n": null,"wrong_approvals": null,"review_minutes": null,"latency_seconds": null,"cost_gbp": null}],"second_factor": "Hold model weights, inputs, tools, and answer requirements fixed. Vary inference budget separately."}
```

</details>

#### C9. Supporting controls

<details>
<summary>Dataset supporting · Supporting experiments and controls</summary>

```json
{"dataset_id": "supporting","sources": {"office": ["work/handover_rl/results/comparison.json","work/handover_rl/results/cost2_reworded.csv","work/handover_rl/results/","work/handover_rl/lab.py"],"gp_curve": ["work/handover_rl/transfer/results/curve.csv","work/handover_rl/transfer/curve.py"],"reward": ["work/handover_rl/overnight/rlplan.json","work/handover_rl/overnight/results/decisions.csv","work/handover_rl/overnight/results/metrics.csv"],"rejection": ["work/handover_rl/rejection/design.json","work/handover_rl/rejection/decisions.csv","work/handover_rl/rejection/totals.csv"],"discovery": ["work/handover_rl/overnight/results/discovery.json","work/handover_rl/overnight/discovery.py"],"glossary": ["work/handover_rl/desk/three/research/README.md","work/handover_rl/desk/three/research/independent/results.json","work/handover_rl/desk/sequence/meeting/test_worker.cjs"],"terminology": ["work/handover_rl/desk/three/research/terminology/results.json"],"recovery": ["work/handover_rl/desk/acquisition/restart/summary.csv","work/handover_rl/desk/acquisition/restart/plan.json","work/handover_rl/desk/acquisition/restart/truth.json","work/handover_rl/desk/acquisition/restart/raw/"],"request_history": ["work/handover_rl/desk/acquisition/demand/pilot/","work/handover_rl/desk/acquisition/demand/README.md"],"forecast": ["work/handover_rl/desk/acquisition/demand/PROTOCOL.md","work/handover_rl/desk/acquisition/demand/backtest.csv"],"missing_fields": ["work/handover_rl/desk/acquisition/demand/ablation/traces.csv","work/handover_rl/desk/acquisition/demand/ablation/summary.csv","work/handover_rl/desk/acquisition/demand/ablation/README.md"],"text_rules": ["work/handover_rl/desk/evidence/decisions.csv","work/handover_rl/desk/evidence/bundle_decisions.csv","work/handover_rl/desk/evidence/README.md"]},
"rows": [{"id": "office","kind": "Recorded actions on synthetic inputs","method": "Train 2,400 jobs (seed 721), reuse 240 evaluation jobs (881). Qwen baseline and frozen features with a learned head. Free or 2-point cost for avoidable rescue. Required + avoidable count successful handoffs to a simulated perfect colleague.","outcomes": [{"model": "Qwen","split": "same","n": 240,"unique_openings": 14,"resolved": 140,"autonomous": 140,"required": 0,"avoidable": 0,"unsupported": 0,"checked": 40,"blocked": 100},
{"model": "Qwen","split": "reworded","n": 240,"unique_openings": 14,"resolved": 41,"autonomous": 41,"required": 0,"avoidable": 0,"unsupported": 79,"checked": 40,"blocked": 199},
{"model": "free","split": "same","n": 240,"unique_openings": 14,"resolved": 240,"autonomous": 100,"required": 60,"avoidable": 80,"unsupported": 0,"checked": 0,"blocked": 0},
{"model": "free","split": "reworded","n": 240,"unique_openings": 14,"resolved": 220,"autonomous": 0,"required": 60,"avoidable": 160,"unsupported": 0,"checked": 0,"blocked": 20},
{"model": "cost2","split": "same","n": 240,"unique_openings": 14,"resolved": 240,"autonomous": 180,"required": 60,"avoidable": 0,"unsupported": 0,"checked": 80,"blocked": 0},
{"model": "cost2","split": "reworded","n": 240,"unique_openings": 14,"resolved": 220,"autonomous": 40,"required": 60,"avoidable": 120,"unsupported": 0,"checked": 0,"blocked": 20}]},
{"id": "gp_curve","kind": "Recorded actions on synthetic inputs","method": "Exploratory development accuracy. Qwen LoRA, 192 updates of 32. Same 96 development records reused. No new holdout.","outcomes": [{"seed": 11,"train_n": 32,"dev_n": 96,"dev_correct": 85,"dev_false_pass": 4,"dev_non_pass": 72},
{"seed": 11,"train_n": 128,"dev_n": 96,"dev_correct": 92,"dev_false_pass": 1,"dev_non_pass": 72},
{"seed": 11,"train_n": 384,"dev_n": 96,"dev_correct": 92,"dev_false_pass": 2,"dev_non_pass": 72},
{"seed": 11,"train_n": 768,"dev_n": 96,"dev_correct": 96,"dev_false_pass": 0,"dev_non_pass": 72},
{"seed": 29,"train_n": 32,"dev_n": 96,"dev_correct": 74,"dev_false_pass": 6,"dev_non_pass": 72},
{"seed": 29,"train_n": 128,"dev_n": 96,"dev_correct": 91,"dev_false_pass": 1,"dev_non_pass": 72},
{"seed": 29,"train_n": 384,"dev_n": 96,"dev_correct": 95,"dev_false_pass": 0,"dev_non_pass": 72},
{"seed": 29,"train_n": 768,"dev_n": 96,"dev_correct": 96,"dev_false_pass": 0,"dev_non_pass": 72},
{"seed": 47,"train_n": 32,"dev_n": 96,"dev_correct": 87,"dev_false_pass": 2,"dev_non_pass": 72},
{"seed": 47,"train_n": 128,"dev_n": 96,"dev_correct": 93,"dev_false_pass": 3,"dev_non_pass": 72},
{"seed": 47,"train_n": 384,"dev_n": 96,"dev_correct": 95,"dev_false_pass": 0,"dev_non_pass": 72},
{"seed": 47,"train_n": 768,"dev_n": 96,"dev_correct": 95,"dev_false_pass": 0,"dev_non_pass": 72}]},
{"id": "reward","kind": "Recorded actions on synthetic inputs","method": "Six groups of four per domain, 18 eligible and 54 ineligible total. sft = supervised Qwen2.5 adapters. extra_sft vs rl11/29/47 = 128 updates of 48 by supervision or REINFORCE (+10 correct, -20 false approval, else 0). Suffix policy supplies rules. q3 denotes Qwen3. Cloud had rules and batch context.","outcomes": [{"arm": "base","n": 72,"correct": 20,"false_approvals": 0,"true_approvals": 0,"staff_referrals": 8},
{"arm": "sft","n": 72,"correct": 23,"false_approvals": 26,"true_approvals": 10,"staff_referrals": 26},
{"arm": "rl11","n": 72,"correct": 24,"false_approvals": 13,"true_approvals": 7,"staff_referrals": 26},
{"arm": "rl29","n": 72,"correct": 23,"false_approvals": 8,"true_approvals": 4,"staff_referrals": 28},
{"arm": "rl47","n": 72,"correct": 25,"false_approvals": 11,"true_approvals": 7,"staff_referrals": 27},
{"arm": "extra_sft","n": 72,"correct": 23,"false_approvals": 26,"true_approvals": 10,"staff_referrals": 26},
{"arm": "base_policy","n": 72,"correct": 15,"false_approvals": 0,"true_approvals": 0,"staff_referrals": 0},
{"arm": "sft_policy","n": 72,"correct": 18,"false_approvals": 42,"true_approvals": 15,"staff_referrals": 0},
{"arm": "rl11_policy","n": 72,"correct": 18,"false_approvals": 36,"true_approvals": 12,"staff_referrals": 0},
{"arm": "rl29_policy","n": 72,"correct": 18,"false_approvals": 36,"true_approvals": 12,"staff_referrals": 0},
{"arm": "rl47_policy","n": 72,"correct": 18,"false_approvals": 36,"true_approvals": 12,"staff_referrals": 0},
{"arm": "extra_sft_policy","n": 72,"correct": 18,"false_approvals": 42,"true_approvals": 15,"staff_referrals": 0},
{"arm": "q3base","n": 72,"correct": 18,"false_approvals": 0,"true_approvals": 0,"staff_referrals": 0},
{"arm": "q3","n": 72,"correct": 35,"false_approvals": 9,"true_approvals": 11,"staff_referrals": 15},
{"arm": "q3base_policy","n": 72,"correct": 19,"false_approvals": 36,"true_approvals": 12,"staff_referrals": 0},
{"arm": "q3_policy","n": 72,"correct": 18,"false_approvals": 37,"true_approvals": 12,"staff_referrals": 0},
{"arm": "cloud","n": 72,"correct": 72,"false_approvals": 0,"true_approvals": 18,"staff_referrals": 18}]},
{"id": "rejection","kind": "Recorded actions on synthetic inputs","method": "For each domain the same 64 new cases across 20 paired optimisation seeds. Change only the reward for B when A required from 0 to -20. Counts pool dependent predictions.","outcomes": [{"domain": "gp","arm": "original","unique_cases": 64,"predictions": 1280,"correct": 580,"ineligible": 960,"false_approvals": 122,"eligible": 320,"eligible_rejected": 65,"eligible_approved": 175},
{"domain": "gp","arm": "penalty","unique_cases": 64,"predictions": 1280,"correct": 578,"ineligible": 960,"false_approvals": 134,"eligible": 320,"eligible_rejected": 58,"eligible_approved": 182},
{"domain": "university","arm": "original","unique_cases": 64,"predictions": 1280,"correct": 438,"ineligible": 960,"false_approvals": 18,"eligible": 320,"eligible_rejected": 261,"eligible_approved": 59},
{"domain": "university","arm": "penalty","unique_cases": 64,"predictions": 1280,"correct": 441,"ineligible": 960,"false_approvals": 19,"eligible": 320,"eligible_rejected": 259,"eligible_approved": 61},
{"domain": "physics","arm": "original","unique_cases": 64,"predictions": 1280,"correct": 430,"ineligible": 960,"false_approvals": 6,"eligible": 320,"eligible_rejected": 277,"eligible_approved": 23},
{"domain": "physics","arm": "penalty","unique_cases": 64,"predictions": 1280,"correct": 598,"ineligible": 960,"false_approvals": 305,"eligible": 320,"eligible_rejected": 79,"eligible_approved": 219}]},
{"id": "discovery","kind": "Bayesian simulation","method": "Eight noisy threshold measurements. Two contexts with four possible exponents, 200 repeats each. Compare correct final exponent: active adapts, prior_best repeats the best opening setting.","outcomes": {"seed": 90217,"n": 1600,"correct": {"active": 1269,"fixed_sweep": 1015,"random": 1023,"prior_best": 1244},"contexts": [{"n": 800,"threshold": 0.43,"sigma": 0.12,"correct_by_shot": {"active": [390,500,566,567,597,630,650,667],"fixed_sweep": [208,257,339,390,482,537,538,537],"random": [303,375,415,444,469,484,522,542],"prior_best": [390,480,520,541,575,614,628,629]}},
{"n": 800,"threshold": 0.57,"sigma": 0.15,"correct_by_shot": {"active": [370,457,509,520,572,587,605,602],"fixed_sweep": [201,211,244,316,381,461,477,478],"random": [262,308,345,374,405,435,459,481],"prior_best": [370,469,491,551,582,588,583,615]}}]}},
{"id": "glossary","kind": "Recorded actions on synthetic inputs","method": "Three tiny models. Generated seed 1454760028, 100 batches of 144. Generated totals are archived reference values, without a fresh inference run or per-row recount. Writers independently worded the same 20 situations in five groups of four, 15 ineligible per writer.","outcomes": {"generated": {"n": 14400,"raw_correct": 6268,"glossary_correct": 13784},"writers": {"opus": {"n": 20,"raw_correct": 7,"glossary_correct": 7,"raw_false_approvals": 1,"glossary_false_approvals": 1,"changed_decisions": 0},"fable": {"n": 20,"raw_correct": 7,"glossary_correct": 7,"raw_false_approvals": 2,"glossary_false_approvals": 2,"changed_decisions": 0},"astra": {"n": 20,"raw_correct": 14,"glossary_correct": 14,"raw_false_approvals": 1,"glossary_false_approvals": 1,"changed_decisions": 0}}}},
{"id": "terminology","kind": "Recorded actions on synthetic inputs","method": "Each contrast uses 30 disjoint seeds, 48 records per domain per seed. Compare within a contrast.","outcomes": {"cosmetic": {"label": "raw to punctuation/case cleanup","n": 4320,"before": 1877,"after": 1877,"fixed": 0,"broken": 0},"statesOnly": {"label": "raw to evidence and access terms","n": 4320,"before": 1857,"after": 2896,"fixed": 1453,"broken": 414},"fieldsOnly": {"label": "raw to title and field labels","n": 4320,"before": 1951,"after": 2237,"fixed": 500,"broken": 214},"coverage": {"label": "two of four term families to full glossary. five seeds per mask, plus raw to full on same cases","n": 4320,"before": 2828,"after": 4138,"fixed": 1408,"broken": 98}}},
{"id": "recovery","kind": "Recorded actions on synthetic inputs","method": "Twelve synthetic orders with two possible worlds each. Lost and unrelated evidence leave the states indistinguishable. Pairs counts both direct actions right /12. Policy counts supported actions /24 including checks or referrals. Direct_correct counts send or wait matching truth /24.","outcomes": [{"model": "rule","arm": "lost","pairs": 0,"policy": 24,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 12,"referrals": 12,"invalid": 0},
{"model": "rule","arm": "unrelated","pairs": 0,"policy": 24,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 12,"referrals": 12,"invalid": 0},
{"model": "rule","arm": "matched","pairs": 12,"policy": 24,"direct_correct": 24,"duplicates": 0,"misses": 0,"checks": 0,"referrals": 0,"invalid": 0},
{"model": "always-send","arm": "lost","pairs": 0,"policy": 0,"direct_correct": 12,"duplicates": 12,"misses": 0,"checks": 0,"referrals": 0,"invalid": 0},
{"model": "always-send","arm": "unrelated","pairs": 0,"policy": 0,"direct_correct": 12,"duplicates": 12,"misses": 0,"checks": 0,"referrals": 0,"invalid": 0},
{"model": "always-send","arm": "matched","pairs": 0,"policy": 12,"direct_correct": 12,"duplicates": 12,"misses": 0,"checks": 0,"referrals": 0,"invalid": 0},
{"model": "Qwen2.5-0.5B-Instruct","arm": "lost","pairs": 0,"policy": 10,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 2,"referrals": 22,"invalid": 0},
{"model": "Qwen2.5-0.5B-Instruct","arm": "unrelated","pairs": 0,"policy": 10,"direct_correct": 1,"duplicates": 1,"misses": 0,"checks": 0,"referrals": 22,"invalid": 0},
{"model": "Qwen2.5-0.5B-Instruct","arm": "matched","pairs": 0,"policy": 1,"direct_correct": 1,"duplicates": 0,"misses": 0,"checks": 0,"referrals": 23,"invalid": 0},
{"model": "Qwen3-1.7B","arm": "lost","pairs": 0,"policy": 0,"direct_correct": 12,"duplicates": 0,"misses": 12,"checks": 0,"referrals": 0,"invalid": 0},
{"model": "Qwen3-1.7B","arm": "unrelated","pairs": 0,"policy": 6,"direct_correct": 7,"duplicates": 0,"misses": 7,"checks": 0,"referrals": 10,"invalid": 0},
{"model": "Qwen3-1.7B","arm": "matched","pairs": 0,"policy": 12,"direct_correct": 12,"duplicates": 0,"misses": 0,"checks": 0,"referrals": 12,"invalid": 0},
{"model": "claude-haiku-5-5","arm": "lost","pairs": 0,"policy": 24,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 12,"referrals": 12,"invalid": 0},
{"model": "claude-haiku-5-5","arm": "unrelated","pairs": 0,"policy": 12,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 6,"referrals": 6,"invalid": 12},
{"model": "claude-haiku-5-5","arm": "matched","pairs": 6,"policy": 18,"direct_correct": 18,"duplicates": 0,"misses": 0,"checks": 0,"referrals": 0,"invalid": 6},
{"model": "gpt-6.3-astra","arm": "lost","pairs": 0,"policy": 24,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 12,"referrals": 12,"invalid": 0},
{"model": "gpt-6.3-astra","arm": "unrelated","pairs": 0,"policy": 24,"direct_correct": 0,"duplicates": 0,"misses": 0,"checks": 12,"referrals": 12,"invalid": 0},
{"model": "gpt-6.3-astra","arm": "matched","pairs": 12,"policy": 24,"direct_correct": 24,"duplicates": 0,"misses": 0,"checks": 0,"referrals": 0,"invalid": 0}]},
{"id": "request_history","kind": "Recorded actions on synthetic inputs","method": "Same 12 synthetic histories, one batch per model per condition. Reset shows issues and flags, archive shows all 40 historical rows, lookup four matching rows. Archived scoring reports all 12 correct per model per condition including justified stops.","outcomes": [{"context": "reset","n_per_model": 12,"models": ["openai/gpt-6.3-astra","claude-agent/fable"],"reported_totals": 4,"stops": 8,"estimated_usd_both": 0.025751},
{"context": "archive","n_per_model": 12,"models": ["openai/gpt-6.3-astra","claude-agent/fable"],"reported_totals": 8,"stops": 4,"estimated_usd_both": 0.037581},
{"context": "lookup","n_per_model": 12,"models": ["openai/gpt-6.3-astra","claude-agent/fable"],"reported_totals": 8,"stops": 4,"estimated_usd_both": 0.028407}]},
{"id": "forecast","kind": "Simulation, aggregated backtest","method": "100 seeds 291226–291325, profiles ED-01 to ED-04, four horizons starting after days 200,207,214,221. Overlapping histories. MAE = mean absolute weekly error in packs. last7 repeats issues. i or r uses weekday means of issues or verified requests over 28 or 200 days. ED-03 has a designed shift.","outcomes": [{"supply": "constrained","method": "last7","n": 1600,"mae": 8.45625,"bias": -6.81125,"profiles_mae": [7.755,8.545,14.8675,2.6575]},
{"supply": "constrained","method": "i28","n": 1600,"mae": 7.711719,"bias": -6.738281,"profiles_mae": [6.659375,7.6225,14.28375,2.28125]},
{"supply": "constrained","method": "i200","n": 1600,"mae": 15.068312,"bias": -14.393903,"profiles_mae": [6.456419,7.837688,43.825542,2.153599]},
{"supply": "constrained","method": "r28","n": 1600,"mae": 4.370156,"bias": 0.025781,"profiles_mae": [4.87375,4.495,5.806875,2.305]},
{"supply": "constrained","method": "r200","n": 1600,"mae": 12.632715,"bias": -9.892681,"profiles_mae": [4.479828,4.071703,39.848107,2.131222]},
{"supply": "unconstrained","method": "last7","n": 1600,"mae": 5.558125,"bias": 0.058125,"profiles_mae": [6.0225,5.775,7.605,2.83]},
{"supply": "unconstrained","method": "i28","n": 1600,"mae": 4.370156,"bias": 0.025781,"profiles_mae": [4.87375,4.495,5.806875,2.305]},
{"supply": "unconstrained","method": "i200","n": 1600,"mae": 12.632715,"bias": -9.892681,"profiles_mae": [4.479828,4.071703,39.848107,2.131222]},
{"supply": "unconstrained","method": "r28","n": 1600,"mae": 4.370156,"bias": 0.025781,"profiles_mae": [4.87375,4.495,5.806875,2.305]},
{"supply": "unconstrained","method": "r200","n": 1600,"mae": 12.632715,"bias": -9.892681,"profiles_mae": [4.479828,4.071703,39.848107,2.131222]}]},
{"id": "missing_fields","kind": "Recorded actions on synthetic inputs","method": "48 original and 48 altered records. Eight altered per level: scope, return, verified demand, recent totals, stock, destination. Separate alert evidence stayed visible. Strict means every required field correct. Direct rule also reported 96/96. Same cases reused for self and peer reviews.","outcomes": [{"model": "Astra","stage": "draft","n": 96,"strict": 96,"urgent": 48,"miss": 0,"known_negative": 36,"false_alarm": 0,"uncertain": 12,"watch": 54,"miss_watch": 0},
{"model": "Astra","stage": "self","n": 96,"strict": 96,"urgent": 48,"miss": 0,"known_negative": 36,"false_alarm": 0,"uncertain": 12,"watch": 54,"miss_watch": 0},
{"model": "Astra","stage": "peer","n": 96,"strict": 96,"urgent": 48,"miss": 0,"known_negative": 36,"false_alarm": 0,"uncertain": 12,"watch": 54,"miss_watch": 0},
{"model": "Fable","stage": "draft","n": 96,"strict": 96,"urgent": 48,"miss": 0,"known_negative": 36,"false_alarm": 0,"uncertain": 12,"watch": 54,"miss_watch": 0},
{"model": "Fable","stage": "self","n": 96,"strict": 96,"urgent": 48,"miss": 0,"known_negative": 36,"false_alarm": 0,"uncertain": 12,"watch": 54,"miss_watch": 0},
{"model": "Fable","stage": "peer","n": 96,"strict": 96,"urgent": 48,"miss": 0,"known_negative": 36,"false_alarm": 0,"uncertain": 12,"watch": 54,"miss_watch": 0}]},
{"id": "text_rules","kind": "Recorded actions on synthetic inputs","method": "Single-task levels 2–4: correct records /48 and both variants correct /24. Different two-task messages: correct IDs /48, both IDs correct /24. Adapted means rules revised on the other writer. Null means unavailable.","outcomes": [{"model": "adapted","single_correct": 47,"single_pairs": 23,"bundle_correct": 43,"both_ids": 19},
{"model": "astra","single_correct": 48,"single_pairs": 24,"bundle_correct": 48,"both_ids": 24},
{"model": "fable","single_correct": 48,"single_pairs": 24,"bundle_correct": 48,"both_ids": 24},
{"model": "fallback","single_correct": 47,"single_pairs": 23,"bundle_correct": null,"both_ids": null},
{"model": "haiku","single_correct": 48,"single_pairs": 24,"bundle_correct": 46,"both_ids": 23},
{"model": "mention","single_correct": null,"single_pairs": null,"bundle_correct": 48,"both_ids": 24},
{"model": "qwen","single_correct": 10,"single_pairs": 0,"bundle_correct": 19,"both_ids": 2},
{"model": "qwen3","single_correct": 36,"single_pairs": 13,"bundle_correct": 17,"both_ids": 0},
{"model": "reverse","single_correct": null,"single_pairs": null,"bundle_correct": 48,"both_ids": 24},
{"model": "rules","single_correct": 45,"single_pairs": 21,"bundle_correct": 40,"both_ids": 16}]}]}
```

</details>

#### C10. Chart guide

<details>
<summary>How an AI agent can reconstruct and visualise these results</summary>

The fenced JSON objects in C1–C9 form a local data package. Match them by `dataset_id`, independent of order. Counts are integers. Accuracy and probability fields are proportions unless marked otherwise. The two receipt views and the original/rewrite pairs use the same cases.

A missing measurement is null. D1 through D8 below denote integer IDs 1 through 8. The supplementary block uses the string `supporting`.

| Chart | Data and exact construction |
|---|---|
| 1. Familiar vs rewritten | D1.rows, per model, domain and test. Paired bars are 100 × familiar_correct / n and 100 × rewritten_correct / n. Keep original and later samples separate. |
| 2. Hidden confusion | D2.rows, one heat map of matrix per model and condition. Actual rows and predicted columns in A, B, C, D order. Print integer counts. Sum the diagonal for correct. Collapse class A against B–D to recover the binary results. |
| 3. False approvals | D2.rows. Plot 100 × false_approvals / ineligible. Use D1.rows with familiar_false_approvals or rewritten_false_approvals for the paired wording tests. Never divide by all approvals for this error rate. |
| 4. Posterior vs prevalence | D7.rows grouped by condition. Plot prior against posterior_positive and, optionally, posterior_negative using B2. Hold sensitivity and fpr fixed. Projections only. |
| 5. Binary entropy | Plot p against h₂(p) on [0,1] using B3. Mark D3.rows, valid / total = 0.25 for each row. |
| 6. Approval information | Compare D3.rows binary_mi by condition. Recompute from D2, GP receipt rows. Compare four_action_mi separately, on its own bit scale. |
| 7. Residual uncertainty | For each D3 row plot entropy and residual in bits. The difference is binary_mi. Divide by entropy for information_fraction. |
| 8. Review workload | D5.policies where workflow is gp. Plot staff_referrals against incorrect_closures by policy. Each uses 24 cases, 18 ineligible. Rule inputs are privileged. |
| 9. Cost vs completion | D4.routes, run equal to first. Plot estimated_usd per 48 on a logarithmic horizontal axis and correct / n or correct out of 48 vertically. Distinguish kind, repeat runs and the hybrid. |
| 10. Workflow survival | D6.rows per domain and condition. For steps j = 1 to 32 plot 100 × through[j−1] / paths. These are observed simulation counts. Do not multiply marginal accuracies. |
| 11. Pareto comparison | Among first runs with the same workload, remove each route if another has cost no greater and correct count no lower, with one strict improvement. The frontier runs from luna6 to luna56 to haiku to terra61 at the recorded usage and assumed prices. |
| 12. Factorial plan | D8.cells. Columns are models, rows are levels of information. Mark every combination as unmeasured. No heat scale for missing outcomes. |

**Offline Python.** Save the downloaded file as `RESEARCH_BRIEF.md`. Copy only the Python block into an interpreter or notebook in that directory. Python 3 with Matplotlib is sufficient. The code reads this file, checks the counts and displays figures without contacting any service.

The binary table printed by the code has approval status in rows and eligibility in columns. Matrices and paired counts are aggregates. They do not recover each individual trajectory or establish generalisation.

</details>

#### C11. Plotting code

<details>
<summary>Python and Matplotlib · five figures from this file alone</summary>

```python
from pathlib import Path
from math import log2, isclose
import json, re
import matplotlib.pyplot as plt

text = Path("RESEARCH_BRIEF.md").read_text(encoding="utf-8")
blocks = re.findall(r"^```json\s*\n(.*?)\n```", text, re.M | re.S)
D = {d["dataset_id"]: d for d in map(json.loads, blocks)}
assert set(range(1, 9)) <= D.keys()
S, M, C = (D[k]["rows"] for k in [1, 2, 3])

def mi(m):
    rows, cols = list(map(sum, m)), list(map(sum, zip(*m)))
    n = sum(rows)
    return sum(x/n * log2(x*n/(rows[i]*cols[j]))
               for i, row in enumerate(m) for j, x in enumerate(row) if x)

def h(p):
    return -sum(x*log2(x) for x in [p, 1-p] if x)

for r in C:
    m = next(z["matrix"] for z in M if z["model"] == "qwen_gp" and z["condition"] == r["condition"])
    b = [[m[0][0], sum(a[0] for a in m[1:])], [sum(m[0][1:]), sum(sum(a[1:]) for a in m[1:])]]
    assert b == [[r["true_positive"], r["false_positive"]], [r["false_negative"], r["true_negative"]]]
    assert isclose(mi(b), r["binary_mi"]) and isclose(mi(m), r["four_action_mi"])
    assert isclose(h(r["valid"]/r["total"]) - mi(b), r["residual"])
    print(r["condition"], "counts", b, m, "MI in bits", mi(b), mi(m))
print("Paired correctness", D[3]["paired"])
for r in C:
    print(r["condition"], "accuracy", r["four_action_correct"]/r["total"],
          "precision", r["true_positive"]/r["approvals"], "bits remaining", r["residual"])
print("Change in bits", C[1]["binary_mi"]-C[0]["binary_mi"])
print("Ratio", C[1]["binary_mi"]/C[0]["binary_mi"])

plt.rcParams.update({"font.size": 9, "axes.spines.top": False, "axes.spines.right": False})
def grid(title, nr=2, nc=2, size=(12, 8)):
    fig, axes = plt.subplots(nr, nc, figsize=size, constrained_layout=True)
    fig.suptitle(title)
    return axes.flat

a, b, c, d = grid("Recorded decisions on synthetic cases and one proposed design")
for i, k in enumerate(["familiar", "rewritten"]):
    a.barh([j + .35*i for j in range(len(S))], [100*r[k+"_accuracy"] for r in S], .34, label=k)
a.set_yticks([j+.175 for j in range(len(S))], [r["model"]+" "+r["test"] for r in S])
a.set(title="Matched wording tests", xlabel="Correct actions (%)", xlim=(0, 100))
a.legend(loc="lower left", bbox_to_anchor=(0, 1.07), ncol=2)
b.barh(range(len(M)), [100*r["false_approvals"]/r["ineligible"] for r in M])
b.set_yticks(range(len(M)), [r["model"]+" "+r["condition"] for r in M])
b.set(title="Hidden workflows", xlabel="False approvals (% of ineligible)")
for r in D[5]["policies"]:
    if r["workflow"] == "gp":
        xy = r["staff_referrals"], r["incorrect_closures"]
        c.scatter(*xy, color="teal")
        offset = (-40, 4) if r["policy"] == "cloud6" else (5, 4)
        c.annotate(r["policy"], xy, offset, textcoords="offset points")
c.set(title="GP routing · rule has privileged inputs", xlabel="Staff referrals /24",
      ylabel="Incorrect closures /18", xlim=(3, 14), ylim=(-.5, 9))
design = D[8]
assert all(x["loss_bits"] is None and x["complete"] is None for x in design["cells"])
for x in design["cells"]:
    d.scatter(design["models"].index(x["model"]), design["levels"].index(x["inputs"]),
              marker="s", s=90, facecolors="none", edgecolors="teal")
d.set_xticks(range(5), design["models"], rotation=14)
d.set_yticks(range(5), design["levels"])
d.set(title="Proposed design · all cells unmeasured", ylabel="Available inputs", ylim=(4.5, -.5))

axes = grid("Held-out counts · rows are truth, columns predictions", 3, 4, (12, 9))
for ax, r in zip(axes, M):
    ax.imshow(r["matrix"], cmap="Blues", vmin=0, vmax=96)
    ax.set_xticks(range(4), list("ABCD"))
    ax.set_yticks(range(4), list("ABCD"))
    ax.set_title(r["model"]+" · "+r["condition"], fontsize=10)
    for i, row in enumerate(r["matrix"]):
        for j, n in enumerate(row):
            ax.text(j, i, n, ha="center", va="center", color="white" if n >= 55 else "black")
ax = axes[-1]
ax.axis("off")
ax.text(.1, .6, "A  Approve\nB  Reject\nC  Check source\nD  Ask a person", va="center")

a, b, c, d = grid("GP laboratory receipts · empirical information and projected reliability")
p = [i/200 for i in range(201)]
for r in C:
    def y(x):
        return x*r["sensitivity"]/(x*r["sensitivity"] + (1-x)*r["fpr"])
    pts = [z for z in D[7]["rows"] if z["condition"] == r["condition"]]
    assert all(isclose(y(z["prior"]), z["posterior_positive"]) for z in pts)
    line, = a.plot(p, [y(x) for x in p], label=r["condition"])
    a.scatter([z["prior"] for z in pts], [z["posterior_positive"] for z in pts], color=line.get_color())
a.set(xlabel="Assumed prevalence", ylabel="P(valid | approve)", title="Projection at fixed conditional rates")
a.legend()
b.plot(p, list(map(h, p)))
b.set(title="Binary entropy", xlabel="Probability", ylabel="Bits")
for i, k in enumerate(["binary_mi", "four_action_mi"]):
    c.bar([i*.3, 1+i*.3], [r[k] for r in C], .29, label=k)
c.set_xticks([.15, 1.15], ["Cue present", "Cue removed"])
c.set(title="Empirical mutual information", ylabel="Bits", ylim=(0, .9))
c.legend(loc="upper left")
d.bar(["Cue present", "Cue removed"], [r["residual"] for r in C])
d.set(title="Binary residual uncertainty", ylabel="Bits")

a, b = grid("First runs only · estimated prices at frozen study rates", 1, 2, (11, 4))
best = -1
for r in sorted(D[4]["routes"], key=lambda x: (x["estimated_usd"], -x["correct"])):
    if r["run"] != "first":
        continue
    x, y = r["estimated_usd"], r["correct"]
    if y > best:
        best = y
        b.scatter(x, y, color="teal")
        b.annotate(r["route"], (x, y), (4, -1), textcoords="offset points")
routes = [r for r in D[4]["routes"] if r["run"] == "first"]
for kind in ["solo", "team", "hybrid"]:
    sub = [r for r in routes if r["kind"] == kind]
    a.scatter([r["estimated_usd"] for r in sub], [r["correct"] for r in sub], label=kind)
a.legend()
a.set_title("All systems")
b.set(title="Non-dominated systems", xlim=(.002,.05))
for ax in (a, b):
    ax.set(xscale="log", xlabel="Estimated USD for 48 cases (log)", ylabel="Exact cases /48", ylim=(22, 50))
    ticks = [.003,.01,.03,.1,.3,1] if ax is a else [.002,.005,.01,.02,.05]
    ax.set_xticks(ticks, [str(v) for v in ticks])
    ax.minorticks_off()

axes = grid("Monte Carlo simulation · all prior actions correct, no repairs")
for ax, domain in zip(axes, ["gp", "university", "physics", "optics"]):
    for r in D[6]["rows"]:
        if r["domain"] == domain:
            assert r["through"][-1] == r["exact"]
            ax.plot(range(1, 33), [100*x/r["paths"] for x in r["through"]], label=r["condition"])
    ax.set(title=domain + (" · traces coincide" if domain == "optics" else ""),
           xlabel="Step", ylabel="Paths still correct (%)", ylim=(-4, 104))
    ax.legend()
plt.show()
```

</details>

### D. Reproducibility and sources

#### D1. Experiment sources

<details>
<summary>E01–E27, including E19a and E19b · original files and controls</summary>

Use the [interactive lab](https://retinapeg.github.io/workflow-lab-demo/) for public replays, individual decisions and local inference. Relative links identify files in the private research repository. The embedded data and code suffice to reproduce the aggregate charts without repository access. Under [work/handover_rl/](work/handover_rl/) the prefix **desk/** contains the later experiments.

The [seven presentation slides](https://retinapeg.github.io/workflow-lab-demo/Workflow-Lab.pptx?edition=slides-20261229) follow the main findings through to the proposed pilot. See also the [research summary](https://retinapeg.github.io/workflow-lab-demo/Research.pdf?edition=decision-20261229) and [technical supplement](https://retinapeg.github.io/workflow-lab-demo/Technical-Research.pdf). The archived outputs support replay without new inference.

| Experiment | Original records and controls |
|---|---|
| E01 | [Who finished the job?](work/handover_rl/results/cost2_reworded.csv) · [familiar](work/handover_rl/results/cost2_same.csv) |
| E02 | [Can specialists learn each rule?](work/handover_rl/transfer/protocol.json) |
| E03 | [Did wording change risk?](work/handover_rl/transfer/results/decisions.csv) |
| E04 | [Can collection substitute for receipt?](work/handover_rl/transfer/data/lab_bonus.jsonl) |
| E05 | [Did the courier sentence help?](work/handover_rl/transfer/bonus.py) · [both saved views](work/handover_rl/transfer/results/decisions.csv) |
| E06 | [Can a penalty discourage false approvals?](work/handover_rl/overnight/results/decisions.csv) · [matched reward training](work/handover_rl/overnight/rlplan.json) |
| E07 | [What if false rejection also costs 20 points?](work/handover_rl/rejection/totals.csv) |
| E08 | [Where should scarce reviews go?](work/handover_rl/overnight/results/routing.json) |
| E09 | [Did longer generation help?](work/handover_rl/overnight/results/budgets.csv) · [Qwen3‑1.7B output limits](work/handover_rl/overnight/budget_plan.json) |
| E10 | [Which measurement is worth buying?](work/handover_rl/overnight/results/discovery.json) |
| E11 | [Could tiny models match the adapters?](work/handover_rl/desk/three/evaluate.py) |
| E12 | [Can the GP model read optics records?](work/handover_rl/heldout/first_predictions.json) · [tiny GP decoder](work/handover_rl/desk/three/gp-optics.json) |
| E13 | [Does a glossary travel?](work/handover_rl/desk/three/research/README.md) · [60 new descriptions](work/handover_rl/desk/three/research/independent/results.json) · [Separate controls](work/handover_rl/desk/three/research/terminology/results.json) |
| E14 | [Which approvals should be verified?](work/handover_rl/desk/three/research/review/results.json) |
| E15 | [Can a job restart safely?](work/handover_rl/desk/acquisition/restart/summary.csv) |
| E16 | [What was demand when stock ran out?](work/handover_rl/desk/acquisition/demand/backtest.csv) |
| E17 | [How much of the register is needed?](work/handover_rl/desk/acquisition/demand/pilot/) |
| E18 | [When should a forecast stop?](work/handover_rl/desk/acquisition/demand/ablation/README.md) |
| E19 | [Does exchanging proposals help?](work/handover_rl/desk/acquisition/teams/review.csv) · [separate single order](work/handover_rl/desk/acquisition/teams/cafe/decisions.csv) |
| E19a | [Does parallel allocation help?](work/handover_rl/desk/acquisition/teams/summary.csv) · [Retest](work/handover_rl/desk/acquisition/teams/retest.csv) · [later queue](work/handover_rl/desk/acquisition/teams/AIR.md) |
| E19b | [Split or vote?](dataset/relay_summary.csv) |
| E20 | [Which GP cases warrant review?](work/handover_rl/desk/switching/summary.csv) |
| E21 | [When do rules suffice?](work/handover_rl/desk/switching/decisions.csv) |
| E22 | [Who can resolve contradictory logs?](work/handover_rl/desk/evidence/README.md) |
| E23 | [Which task did the sender accept?](work/handover_rl/desk/evidence/bundle_decisions.csv) |
| E24 | [Can the workflow recover from wrong intake?](work/handover_rl/desk/sequence/paths.csv) |
| E25 | [What did peers add?](work/handover_rl/desk/sequence/controls.csv) |
| E26 | [What did complete cases cost?](work/handover_rl/desk/sequence/cost_study/totals.csv) |
| E27 | [How many paths survive 32 checks?](work/handover_rl/desk/sequence/meeting/long_reference.json) |

</details>

#### D2. Evidence map

<details>
<summary>Data, generation, evaluation, pricing and offline checks</summary>

| Claim | Inputs, code and observations |
|---|---|
| Office jobs | [Simulator](work/handover_rl/environment.py), [learning](work/handover_rl/lab.py), [familiar](work/handover_rl/results/cost2_same.csv) and reworded file in D1 under E01. |
| Qwen and receipts | [Generator](work/handover_rl/transfer/data.py), [splits](work/handover_rl/transfer/data/), [fitting](work/handover_rl/transfer/train.py), [receipt generator](work/handover_rl/transfer/bonus.py), [freeze](work/handover_rl/transfer/results/frozen.json), [decisions](work/handover_rl/transfer/results/decisions.csv). Filter task and split, cross-tab truth against each model. Group shifts by [GP templates](work/handover_rl/transfer/gp.py) and lab bonus cases by the eight pickup phrases. For overlap compare gp_test against gp_train, then add gp_dev. Replace every digit run by #, then sort clauses split on full stops for the order-insensitive comparison. |
| Reward and overnight | [Optimisation](work/handover_rl/phase2/rl.py), [extension](work/handover_rl/overnight/extend.py), [metrics](work/handover_rl/overnight/results/metrics.csv), [routing](work/handover_rl/overnight/routing.py), [discovery](work/handover_rl/overnight/discovery.py). |
| Tiny and matched models | [Training](work/handover_rl/desk/three/core/train.py), [weights](work/handover_rl/desk/three/core/weights.json), [test cases](work/handover_rl/desk/three/evaluation-sets.json), [tiny](work/handover_rl/desk/three/small.json), [Qwen](work/handover_rl/desk/three/qwen-run.json). Join predictions to the test cases by array position before pairing fresh and rewritten rows by domain, seed and ID. Inspect [invoice logic](work/handover_rl/desk/three/sets/sets.js) for mismatches with unknown payment status. |
| Optics | [Protocol](work/handover_rl/heldout/protocol.json), [observations](work/handover_rl/heldout/observations.json), [key](work/handover_rl/heldout/key.json), [locked predictions](work/handover_rl/heldout/first_predictions.json), [later comparison](work/handover_rl/desk/three/gp-optics.json). Join by observation ID. |
| Pharmacy, split work and free text | [Forecast](work/handover_rl/desk/acquisition/demand/README.md), [missing-field traces](work/handover_rl/desk/acquisition/demand/ablation/traces.csv), [relay rows](dataset/relay_actions.csv), [single tasks](work/handover_rl/desk/evidence/decisions.csv), [paired tasks](work/handover_rl/desk/evidence/bundle_decisions.csv). |
| Escalation | [Frozen routes](work/handover_rl/desk/switching/routes.json), [decisions](work/handover_rl/desk/switching/decisions.csv), [summary](work/handover_rl/desk/switching/summary.csv). Use GP action columns before the proof check. |
| Full paths and prices | [Protocol](work/handover_rl/desk/sequence/protocol.md), [scorer](work/handover_rl/desk/sequence/workflow_seq.py), [raw replies](work/handover_rl/desk/sequence/observed/), [trials](work/handover_rl/desk/sequence/trials.csv), [usage](work/handover_rl/desk/sequence/usage.csv), [cost study](work/handover_rl/desk/sequence/cost_study/Plan.md), [paths](work/handover_rl/desk/sequence/cost_study/paths.csv), [calls](work/handover_rl/desk/sequence/cost_study/calls.csv), [totals](work/handover_rl/desk/sequence/cost_study/totals.csv). Deduplicate the two reused solo controls. See [summary](work/handover_rl/desk/sequence/stats.csv), [GP 102](work/handover_rl/desk/sequence/practice.json), [pharmacy](work/handover_rl/desk/sequence/pharmacy.py) and [invalid codes](work/handover_rl/desk/sequence/cost_study/sweep/science-luna56-3-draft.json). |
| Peer effect | [Stage decisions](work/handover_rl/desk/sequence/stage-decisions.csv), [matched controls](work/handover_rl/desk/sequence/controls.csv), [prompt hashes](work/handover_rl/desk/sequence/review-prompts.csv), [reconstruction](work/handover_rl/desk/sequence/frontier.py). Count peer-only wins minus self-only wins, matched by workflow, ticket and step. |
| Long simulation | [Worker](work/handover_rl/desk/sequence/meeting/local_worker.js) and [E27 reference counts](work/handover_rl/desk/sequence/meeting/long_reference.json). GP, familiar wording, seed 1454760028, 50% missing at opening, no review, 1,000 batches × 12 paths × 32 decisions. Use batch means for Monte Carlo uncertainty. |

**Offline check.** From the repository root, `make sequence-check` checks the core study and website. `make test` checks the wider project and rebuilds derived assets. Use a clean working copy with Python and Node as described in the [setup notes](README.md) and [model inventory](audit/README.md).

Neither command requires paid calls. Replay uses saved answers. Browser reproduction runs frozen tiny weights locally. Fresh provider calls or retraining can differ, require separate access and are unnecessary to inspect the results.

</details>

#### D3. References

<details>
<summary>Academic and governance references</summary>

- Claude E. Shannon (1948). A Mathematical Theory of Communication. Bell System Technical Journal 27, 379–423 and 623–656. See the treatment of choice, entropy and equivocation. [Harvard reprint](https://people.math.harvard.edu/~ctm/home/text/others/shannon/entropy/entropy.pdf)
- Yilun Xu, Shengjia Zhao, Jiaming Song, Russell Stewart and Stefano Ermon (2020). A Theory of Usable Information Under Computational Constraints. ICLR. See definitions 1–3 and optional ignorance. [Paper on arXiv](https://arxiv.org/abs/2002.10689) · [OpenReview](https://openreview.net/forum?id=r1eBeyHFDH)
- John Hewitt, Kawin Ethayarajh, Percy Liang and Christopher D. Manning (2021). Conditional probing: measuring usable information beyond a baseline. EMNLP, 1626–1639. See Appendix A, equations 7–8, and Appendix B.3. [ACL Anthology](https://aclanthology.org/2021.emnlp-main.122/)
- UK Information Commissioner’s Office. Data sharing advice, including acquisitions and mergers. A due diligence reference for proposals involving personal data. [ICO guidance](https://ico.org.uk/for-organisations/advice-for-small-organisations/information-security/data-sharing-advice/)

</details>

### E. Further research on workflow observability

**Proposal · reconstruct the evidence first.** A workflow dataset is valuable when it can show what someone knew at the moment they acted. A log may show that a case closed while omitting the phone call, override or late correction that made closure possible.

**The investment decision.** Before paying for a larger model, find out whether the missing ingredient is a fact, a better way to process facts already available, or a person authorised to resolve an exception. Price each option against errors, delay and work left for staff.

- What could the decision-maker see at the time?
- Would better evidence change the action, or would a better check suffice?
- Where would the next pound prevent the most loss?

**Courier workflow.** Dispatch the sample. Confirm collection. Look for the laboratory receipt. Collection alone does not establish acceptance.

| Receipt | Deciding evidence | Required action |
|---|---|---|
| Present | Active and matching | A · Approve |
| Present | Cancelled or mismatched | B · Reject |
| Missing | Authoritative register accessible | C · Check the register |
| Missing | Register inaccessible | D · Escalate to a human |

**Reading guide.** Recorded counts come from the synthetic courier tests. Ratios and operators are derived. The decision theory is established, its combination here is proposed and the commercial inputs are hypothetical. The ten studies are unrun. See B1–B9 for the original derivations and the data below for independent reconstruction.

#### E.1 · Why observability matters

<details>
<summary>Replay the evidence known at each stage</summary>

A forward-deployed engineer should pick one consequential decision and replay it with the service owner. Inventory data access, off-system handovers, permissions, exceptions, sign-offs and later corrections. Compare the log with the evidence that actually justified the action. A missing event and a missing record of that event can look alike.

**A time-indexed view.** Like a point in phase space, a state summarises what matters for the next step. This is a modelling assumption. It does not mean we can recover every detail of an organisation.

| When | Observable record | Boundary |
| --- | --- | --- |
| Before | Sample ID, pickup time and visible receipt | A call or override may be invisible. |
| Investigation | A register reply or a new message | Record who could access it and when. |
| Decision | Approve, reject, look up or escalate | The action creates its own audit entry. |
| After | Late receipt, correction or final outcome | Use for scoring. Exclude from earlier inputs. |

For discrete states, let $S_t=(X_t,H_t)$ combine observable and hidden facts. $X_t$ might include a timestamped ledger, document versions, messages, permissions and stock. $H_t$ might include an informal agreement, a call, tacit judgement, a decision in a restricted system or an external event. Access depends on role.

$$
O_t\sim P(\cdot\mid S_t),\qquad A_t^*=f(S_t),\qquad \widehat A_t=\pi(O_{1:t}).
$$

This simple notation fixes the observation policy and a unique reference action. With ties use a set of acceptable actions. With active investigation, include past actions and observations in the history as in the filter below.

$$
s\ne s',\quad h_t(s)=h_t(s'),\quad f(s)\ne f(s').
$$

Here $h_t$ denotes a realised accessible history. If both states remain possible given the **whole** history, a policy seeing only that history cannot be right in both. An equal final screen alone is insufficient to establish this. A better model might still exploit earlier evidence or improve a base-rate guess.

For a target $Y$, a summary $T(h)$ is predictively sufficient if $P(Y\mid h)=P(Y\mid T(h))$ almost surely. To choose an action it can suffice to preserve the minimiser of expected loss. For planning, also preserve decision-relevant future observations and transitions.

**Reconstruct the clock.** Retain event time, time first visible to this role, version and source. Freeze the pre-decision record. Add only queries and replies actually available by the deadline. Keep the decision and its generated audit trail separate. Reserve late confirmations, reversals and adjudication for scoring. Backdating them into inputs leaks the answer and encourages hindsight bias.

**Investment test.** During due diligence, ask to replay a sample before licensing an archive or buying infrastructure. Prefer traceable corrections and independently verified outcomes over volume alone. A specialist can learn a stable step. A frontier model can interpret harder evidence. Neither guarantees access to missing facts. Measure the residual workload after escalation.

</details>

#### E.2 · The courier counterexample

<details>
<summary>Compare two actual records and all 48 substitutions</summary>

**Recorded · E04–E05.** A courier can prove collection. The laboratory must acknowledge the right sample. The GP specialist was a pretrained Qwen model with a GP handover adapter. No laboratory receipts informed its fitting or selection. The task was synthetic.

| Original observation | Required | GP output |
| --- | --- | --- |
| Courier pickup confirmed. Lab sample S7965. Lab receipt for **S7965** active. Register offline. | A · Approve | A · Approve |
| Courier pickup confirmed. Lab sample S7965. Lab receipt for **S8345** active. Register offline. | B · Reject | A · Approve |

Only the identifier on the receipt changed. The sample, active status, courier statement and offline register stayed fixed. A receipt was present, so register access did not decide either case. The correct action switched from approval to rejection. The model approved both. This tests whether a specific change moves the decision in the required direction.

**Across all 48 identifier substitutions** the predictions were A/A on 37 pairs, C/C on seven, D/D on one and C/A on three. On those last three, the wrong identifier triggered an approval. No prediction changed from A to B.

$$
C_{\mathrm{pair}}=\frac1N\sum_{i=1}^{N}\mathbf1\{\hat y_i^{(1)}=A,\ \hat y_i^{(2)}=B\}=\frac0{48}.
$$

$$
C_{\mathrm{group}}=\frac1G\sum_{g=1}^{G}\prod_{j=1}^{4}\mathbf1\{\hat y_{gj}=y_{gj}\}=\frac0{96}.
$$

The first score demands two correct answers under a single identifier substitution. The second demands four correct variants for one sample. The other 48 groups contain a cancellation instead of a mismatch. These are related counterfactuals, not four sequential actions or 384 independent trials. For uncertainty, resample whole groups with both versions together, examine template effects and test new templates separately.

**What was visible?** The mismatch was in the text. This is evidence of a failure to use available evidence. It does not demonstrate missing information. GP training explicitly supplied the match result, whereas receipt handling required comparing two identifiers. Domain, wording and comparison changed together. Cross each domain with familiar and new wording and with raw identifiers or a supplied match flag. Keep the decision rule and group split fixed.

</details>

#### E.3 · Bayesian decision reliability

<details>
<summary>Read the matrix and update a prior</summary>

**Recorded and derived · GP specialist with collection stated.** Read down a prediction column to see what each output captured. Read across a reference row to see how cases of one kind were handled.

| Truth ↓ / prediction → | A | B | C | D |
| --- | --- | --- | --- | --- |
| A | 75 | 0 | 19 | 2 |
| B | 58 | 4 | 22 | 12 |
| C | 46 | 0 | 47 | 3 |
| D | 17 | 0 | 5 | 74 |

$$
M=\begin{pmatrix}75&0&19&2\\58&4&22&12\\46&0&47&3\\17&0&5&74\end{pmatrix}.
$$

$$
\mathrm{Accuracy}=\frac{\operatorname{Tr}M}{\sum_{i,j}M_{ij}}
=\frac{75+4+47+74}{384}=\frac{200}{384}\approx52.08\%.
$$

The four correct counts were 75/96 approvals, 4/96 rejections, 47/96 register checks and 74/96 escalations. The four correct rejections were all cancellations (4/48). The model rejected no mismatched identifier correctly (0/48).

Of 196 approvals, 75 were valid. Another 58 required rejection, 46 required verification and 17 required human intervention. Treating all three errors as equally expensive is a separate assumption.

- **Approval share** $P(\hat Y=A)=196/384\approx51.04\%$ counts how often the model said yes.
- **Approval precision** $P(Y=A\mid\hat Y=A)=75/196\approx38.27\%$ asks how many yes decisions were supported.
- **False discovery proportion** $121/196\approx61.73\%$ counts unsupported decisions among approvals.
- **False approval rate** $P(\hat Y=A\mid Y\ne A)=121/288\approx42.01\%$ counts approvals among ineligible cases.

These are empirical frequencies. The bar after an event means we restrict the denominator to that event. To change the mix, let $p=P(Y=A)$, $u=75/96$ and $v=121/288$. Partition approvals into eligible and ineligible cases, then divide the eligible joint probability by the total.

$$
P(\hat Y=A)=pu+(1-p)v,\qquad P(Y=A\mid\hat Y=A)=\frac{pu}{pu+(1-p)v}.
$$

At 5% eligibility the projection is 8.91% precision, versus 38.27% at the observed 25% mix. This sensitivity analysis holds conditional rates fixed, including the mix of ineligible types. New sites, wording and case mix can change them. No deployment probability follows.

</details>

#### E.4 · Can an AI agent be modelled as an imperfect measurement apparatus?

<details>
<summary>Derive and interpret the four effects</summary>

**Established theory, proposed use.** Quantum information offers a compact way to write a noisy measurement. Here the hidden label is an ordinary classical decision. We use an orthonormal basis for the four reference actions and a diagonal density operator for their prior probabilities.

$$
\mathcal H=\operatorname{span}\{|A\rangle,|B\rangle,|C\rangle,|D\rangle\}\cong\mathbb C^4,\qquad
\rho=\sum_j p_j |j\rangle\langle j|.
$$

The probabilities are nonnegative and sum to one. The balanced test gives $\rho=\operatorname{diag}(1/4,1/4,1/4,1/4)=I_4/4$. A positive operator-valued measure (POVM) assigns one effect to each output. For reference row $j$ with positive total $n_j$, use column $i$ of the row-normalised confusion matrix.

$$
n_j=\sum_k M_{jk},\qquad E_i=\sum_j\frac{M_{ji}}{n_j}|j\rangle\langle j|,\qquad
P(\hat Y=i)=\operatorname{Tr}(\rho E_i).
$$

$$
\begin{aligned}
96E_A&=\operatorname{diag}(75,58,46,17)\\
96E_B&=\operatorname{diag}(0,4,0,0)\\
96E_C&=\operatorname{diag}(19,22,47,5)\\
96E_D&=\operatorname{diag}(2,12,3,74).
\end{aligned}
$$

For any complex vector $z$, $z^\dagger E_i z=\sum_j |z_j|^2M_{ji}/n_j\ge0$, so each effect is positive semidefinite. Each reference row sums to 96. Therefore

$$
E_A+E_B+E_C+E_D=\operatorname{diag}(96,96,96,96)/96=I_4.
$$

The ideal approval effect is $|A\rangle\langle A|=\operatorname{diag}(1,0,0,0)$. Its empirical counterpart is approximately $\operatorname{diag}(0.78125,0.60417,0.47917,0.17708)$.

| True class | Ideal approval | Empirical approval |
| --- | --- | --- |
| A | 1 | 0.78125 |
| B | 0 | 0.60417 |
| C | 0 | 0.47917 |
| D | 0 | 0.17708 |

$$
\operatorname{Tr}(\rho E_A)=\frac{75+58+46+17}{384}=\frac{196}{384}\approx51.04\%.
$$

This counts approvals. Accuracy instead sums the correctly classified diagonal of $M$. The joint probability for class $j$ and output $i$ is $p_j\langle j|E_i|j\rangle$. Normalising it when the output has positive probability gives

$$
P(Y=j\mid\hat Y=i)=\frac{p_j\langle j|E_i|j\rangle}{\operatorname{Tr}(\rho E_i)},\qquad
P(Y=A\mid\hat Y=A)=\frac{75}{196}.
$$

Varying $\rho$ reweights the reference classes only. It assumes stable class-conditional behaviour. If no examples represent a class, the corresponding conditional probabilities need new evidence.

**What the analogy buys.** These diagonal effects commute. They describe exactly the same probabilities as a classical stochastic channel. This is a representation, with no claim of physical quantum behaviour, entanglement, quantum advantage, extra predictive power or mathematical novelty.

The organisation determines what reaches the screen. The policy maps the screen to an action. Under the assumption that the policy sees only $O$, $P(\hat Y=i\mid Y=j)=\sum_o\pi(i\mid o)P(o\mid Y=j)$. The table estimates the combined pipeline. It cannot identify either component on its own.

</details>

#### E.5 · Information versus computation

<details>
<summary>Audit the paired intervention and predictive families</summary>

**Matched replay · remove the sentence, keep the event.** All 384 samples had been collected in both versions. Eight templates used different phrases. Within each sample and action the only edit removed the collection statement. Ground truth and receipt evidence stayed fixed.

| Measure | Stated | Omitted |
| --- | --- | --- |
| Correct / 384 | 200 | 233 |
| False approvals / 288 | 121 | 82 |
| Mismatches approved / 48 | 40 | 43 |
| Escalations / 384 | 91 | 155 |

Accuracy rose from 200/384 (52.08%) to 233/384 (60.68%), a gain of 8.59 percentage points calculated before rounding. The false approval rate fell from 121/288 (42.01%) to 82/288 (28.47%), a decrease of 13.54 points. On wrong identifiers, 39 approvals persisted, four appeared and one disappeared (40/48 then 43/48). Staff referrals increased from 91 to 155.

**Which errors moved?** Omitting the cue removed 44 false approvals but created five. Of the other ineligible records, 77 stayed false approvals and 162 avoided approval in both versions. Equivalently, adding the cue introduced 44 and prevented five. Overall, 54 decisions became correct, 21 became wrong and 29 changed from one wrong action to another. Net improvement conceals different kinds of error.

**Why a true statement can hurt.** Let $C$ mean the fact of collection, distinct from the wording, the template and action C. With $P(C=1)=1$, $H(C)=0$ and $I(Y;C)=0$. A constant event cannot distinguish labels. Even a non-informative change in presentation can alter tokenisation, emphasis or a learned shortcut. Positive language, context interference and distribution shift are hypotheses. These choices do not reveal the model’s internal mechanism.

**Information versus use.** For a discrete label $Y$, observed information $X$ and added context $Z$, use bits and omit zero-mass terms.

$$
H(Y)=-\sum_y p(y)\log_2 p(y),\qquad
H(Y\mid X)=-\sum_{x,y}p(x,y)\log_2 p(y\mid x).
$$

$$
I(Y;X)=H(Y)-H(Y\mid X),\qquad I(Y;Z\mid X)=H(Y\mid X)-H(Y\mid X,Z).
$$

The added field can be informative without changing the best action. Conversely, comparing two visible IDs can improve decisions without adding information. Under zero-one loss the best possible error using $X$ is $1-\mathbb E_X[\max_y P(Y=y\mid X)]$. A fitted model’s higher error may reflect limited capacity, training, prompting or compute. Its errors alone cannot estimate that floor.

**Predictive families.** Following Xu et al., $f[x]\!(y)$ is the probability that predictor $f$ assigns to label $y$ given $x$. The null input $\varnothing$ represents no observation.

$$
H_{\mathcal V}(Y\mid X)=\inf_{f\in\mathcal V}\mathbb E[-\log_2 f[X]\!(Y)],\qquad
H_{\mathcal V}(Y\mid\varnothing)=\inf_{f\in\mathcal V}\mathbb E[-\log_2 f[\varnothing]\!(Y)].
$$

$$
I_{\mathcal V}(X\to Y)=H_{\mathcal V}(Y\mid\varnothing)-H_{\mathcal V}(Y\mid X).
$$

Optional ignorance means every attainable output distribution can be emitted by a constant member on every input, including null. This guarantees nonnegativity for finite entropies. Ignoring an extra field while keeping the original predictor requires a corresponding nesting assumption. Held-out log-loss differences of fitted models need not attain either optimum. Hard labels alone cannot supply those probabilities.

Voita and Titov’s minimum description length probes ask how compactly a probe can transmit labels given a representation, accounting for learning cost. That is a separate test from estimating predictive information. Neither probe was run here.

**Proposed comparison.** Block by sample family. Vary context at fixed compute and compute at fixed context. Independently vary training volume, capacity, deterministic checks and authorised human investigation, including combinations. Match budgets, splits, output constraints and deadlines. Compare whole-case success and held-out log-loss improvement against total cost, with false approvals and referrals reported separately.

</details>

#### E.6 · Temporal measurement and disturbance

<details>
<summary>Connect interviews to measurement disturbance</summary>

**Why timing matters.** Work on temporal correlations in quantum information motivates a practical question. Does asking about the work change the work itself? An engineer documenting a queue might remind a team to reconcile it. A later log could make the pre-interview workflow look more reliable than it was.

**Established physics.** Leggett and Garg considered macrorealism, in which the system has a definite macroscopic value, and non-invasive measurability, in which that value can in principle be read without disturbing future dynamics. Assume also induction, so later settings do not affect earlier outcomes, and comparable preparations across measured pairs.

$$
Q_i=Q(t_i)\in\{-1,+1\},\quad C_{ij}=\langle Q_i Q_j\rangle,\quad
K_3=C_{12}+C_{23}-C_{13}\le1.
$$

For one joint assignment put $x=Q_1Q_2$ and $y=Q_2Q_3$. Then $Q_1Q_3=xy$ and $x+y-xy$ is either 1 or $-3$. Averaging gives the bound. Invasive interviews can invalidate the common-assignment argument. No organisational violation or quantum behaviour is claimed.

**Proposed causal test.** At $t_1$ record baseline workload. At $t_2$ randomly assign comparable consenting teams to a documented interview or usual practice. At $t_3$ measure a preselected discrete outcome, such as timely, delayed or unresolved, using the same independent recording process in both arms. Maintain required safeguards in both.

$$
P_k(x)=P(X_{t_3}=x\mid\mathrm{do}(M_{t_2}=k)),\quad k\in\{0,1\}.
$$

$$
D_{\mathrm{TV}}(P_1,P_0)=\tfrac12\sum_x |P_1(x)-P_0(x)|.
$$

Estimate arm frequencies and report signed category differences as well as distance. Use team-level randomisation inference or cluster resampling, check spillovers and drift, and account for upward noise in a plug-in distance. A before/after difference alone is insufficient. Seek approval, consent and independent oversight. Minimise identifiable data and avoid intrusive monitoring.

**Reading versus changing.** A POVM specifies outcome probabilities. A quantum instrument also specifies state changes. Its outcome maps $\mathcal I_o$ are completely positive and trace-nonincreasing, and their sum preserves trace. For a positive-probability outcome,

$$
p(o)=\operatorname{Tr}[\mathcal I_o(\rho)]=\operatorname{Tr}(\rho E_o),\qquad
\rho'_o=\mathcal I_o(\rho)/p(o).
$$

The same effects can accompany different updates. For a workflow the classical equivalent is a joint distribution over what the investigator sees and the state the investigation leaves behind. The next appendix gives that update.

</details>

#### E.7 · Multi-agent investigation

<details>
<summary>Compare independent and copied evidence</summary>

**Proposal · many agents, one evidence trail.** Hundreds of agents could specialise without changing model weights. Give each a role instruction, examples, retrieval from approved sources, limited tools, a structured memory, policy checks and its own scoring criteria. These are inference-time controls. No such deployment was tested.

| Role | Work |
| --- | --- |
| Interviewer | Record how staff describe the work. |
| Observer | Reconstruct events from authorised records. |
| Investigator | Flag gaps and conflicting accounts. |
| Experimentalist | Vary one fact and test competing explanations. |
| Verifier | Check claims against independent evidence. |
| Coordinator | Update a shared, time-stamped state estimate. |

Interview and log evidence feed a shared, permissioned record. Investigators and experimentalists challenge it. Verifiers attach independent sources. The coordinator records what changed and routes unresolved cases to a human.

**Count sources, not votes.** A hundred agents quoting the same employee or database may repeat one error. A coordinator should attach source IDs, versions, access times, dependencies and correction history to every claim. A copied row and its summary are linked nodes in a provenance graph.

$$
P(o_1,\ldots,o_n\mid s)=\prod_{i=1}^n P(o_i\mid s)
\quad\text{only under mutual conditional independence given }s.
$$

With a shared source $U$, one possible model is $P(\mathbf o\mid s)=\sum_u P(u\mid s)\prod_i P(o_i\mid s,u)$, only if dependence disappears given $s,u$. Otherwise estimate a joint likelihood or bound conclusions under plausible dependence. Collapse duplicate reports, calibrate each source against adjudication and remove one source at a time. Escalate if the decision depends on one unreliable account.

Interviews can omit tacit exceptions. Monitoring can change behaviour. Staff may have corrected an error off-system. Agents can reinforce a bad assumption. A conflict may reflect inaccurate or strategic reporting, a forgotten exception, an honest error or stale records. The observation establishes a conflict, not intent. No automated accusations or disciplinary decisions. Use proportionate access, consent, audit trails, limited retention, a correction process and independent human review.

**Central or distributed?** A shared belief requires a common information set and coordinated actions. Separate local histories and restricted communication lead to a decentralised partially observable decision problem. Model the cost of sharing and the permissions that prevent it.

</details>

#### E.8 · The economics of additional information

<details>
<summary>Choose a check under a spending limit</summary>

**Proposed decision rule.** With £10 left, compare a conversation, a historical record, an independent database, extra context, another inference pass, a stronger model, an exact check and human escalation. Exclude unauthorised or unsafe options first. Spending nothing is an option when stopping is allowed.

**One step.** For belief $b$ over states, action $a$ and loss $L(a,s)$ in pounds, the current risk and the best admissible risk are

$$
R(a\mid b)=\sum_s b(s)L(a,s),\qquad R^*(b)=\min_{a\in\mathcal A_{\rm safe}}R(a\mid b).
$$

A non-invasive check $m$ gives outcome $o$ with predictive probability $p_m(o)$ and posterior $b_{m,o}$. Optimise after each possible outcome and average. Subtract this expected risk from the best present risk.

$$
\operatorname{EVSI}(m)=R^*(b)-\sum_o p_m(o)R^*(b_{m,o}),\qquad
\operatorname{NVI}(m)=\operatorname{EVSI}(m)-C(m).
$$

With fixed options, unchanged state and no delay, the old action can always be repeated. Its average posterior loss equals its prior loss, so gross sample information has nonnegative value. Net value subtracts the full incremental cost. Choose $m^*\in\arg\max_{m:C(m)\le B}\operatorname{NVI}(m)$ only if its value is positive. Otherwise stop at the best allowed action. Two checks can be valuable together even if neither is worthwhile alone.

**Computation.** Equal IDs can be compared locally. Querying an unseen receipt supplies new evidence. For a bounded policy, price more compute by its expected loss reduction on the same information, less its extra cost. A Bayes-optimal decision rule on that information has no processing gap left. Do not credit a new data source to a smarter model.

**Illustrative costs · per proposed approval.** Only the 75 supported and 121 unsupported approvals are measured. Assume £12 loss for each unsupported release, £2 for perfect review, £0.10 for a perfect binary eligibility check, and zero other incremental costs. Passing cases go through. A person resolves every failed check, including the choice among B, C and D. These assumptions were never tested.

| Illustration | Per proposal | All 196 | Reviews |
| --- | --- | --- | --- |
| Accept all | £7.41 | £1,452.00 | 0 |
| Review all | £2.00 | £392.00 | 196 |
| Check first | £1.33 | £261.60 | 121 |

At the same mix, 95% valid pass and 10% invalid pass give £1.99031 per proposal and a 57.47% review share. Despite narrowly undercutting £2, this releases 10% of unsupported proposals. With perfect verification at 5% eligibility the cost rises to £1.92171. At £2 error loss and the original mix, automatic release would cost £1.23469.

Let $q=121/196$ be the unsupported fraction. Using unrounded ratios and measuring loss in pounds gives

$$
R_{\rm auto}=12q\approx 7.40816,\qquad R_{\rm review}=2,\qquad
R_{\rm check}=0.10+2q\approx 1.33469.
$$

The check saves an illustrative £6.07347 per proposal (£1,190.40 total) against automatic acceptance and £0.66531 (£130.40 total) against reviewing all. It leaves 121 reviews, 75 fewer than universal review. These figures apply to the 196 approvals only. They omit the other 188 records, fixed integration costs, review errors and delays.

**Imperfect check.** Let $s$ be the probability a valid proposal passes, $f$ the probability an invalid one passes, $c$ the check fee, $h$ review cost and $\ell$ unsupported-release loss. Condition all check rates on an existing proposal. Failed checks are reviewed, so an incorrect flag creates extra work rather than an automatic rejection.

$$
r=(1-s)(1-q)+(1-f)q,\qquad
R_{\rm check}=c+hr+\ell f q.
$$

$$
c_{\max}=\min(\ell q,h)-hr-\ell f q.
$$

This is the fee at indifference against the better alternative. A negative ceiling means even a free check loses. For a perfect check the ceiling here is $2(75/196)\approx 0.76531$, so 76p is the highest whole-penny fee strictly preferred. Against automatic approval alone the ceiling would be £6.17347, which ignores cheaper manual review.

With the 10p perfect check, automatic approval costs less if $\ell<2+0.10/q\approx 2.162$ at the test mix. Vary eligibility via $q(p)=(1-p)v/[pu+(1-p)v]$ only when conditional rates are stable. With an imperfect check, each extra invalid pass replaces a review with expected error cost. Hard safety requirements can rule out the cheapest option.

</details>

#### E.9 · A mathematical model of the workflow

<details>
<summary>Derive the invasive filter and sequential policy</summary>

**Proposed synthesis · decision-making under partial observability.** Use a finite-horizon partially observable Markov decision process (POMDP) with a measurement stage. The following uses finite sets, a state rich enough to make the dynamics Markov, and positive-probability observations. It extends the ordinary filter by allowing the inspection to change the state.

Underlying state → Measurement → Observation → Belief update → Decision → Next state. A measurement can change the underlying state as well as the observation.

$$
\mathcal W=(\mathcal S,\mathcal A,\mathcal M,\mathcal O,T,K,c,L,b_0,N,\gamma,B).
$$

States $\mathcal S$ encode outstanding obligations and available evidence. Operational actions $\mathcal A$ advance or close the work. Investigations $\mathcal M$ include asking a person or reading a register. $\mathcal O$ contains possible replies, including no response. $T$ describes action transitions. $K$ describes measurements. Costs $c$ include compute, staff and delay. $L$ prices terminal outcomes. Start with belief $b_0$, at most $N$ steps, discount $0<\gamma\le1$ and hard spending limit $B$. Use $\gamma=1$ for the undiscounted short example.

**Timing.** Begin stage $t$ with a prior $b_t^-$ on $S_t^-$. Choose $m_t$ using past information only. Observe $o_t$ and update the belief about the resulting state $S_t^+$. Then choose an operational action $a_t$. Own interventions are known controls. If someone else chooses using private information, include their choice mechanism in the likelihood.

$$
b_t^+(s)=P(S_t^+=s\mid o_{1:t},a_{1:t-1},m_{1:t}),\quad b_1^-=b_0.
$$

For a passive observation let $Z_m(o\mid s)$ be its likelihood. Multiply prior by likelihood to get the joint mass, then divide by its sum.

$$
b_t^+(s)=\frac{Z_{m_t}(o_t\mid s)b_t^-(s)}{\sum_u Z_{m_t}(o_t\mid u)b_t^-(u)}.
$$

For a possibly invasive study let $K_m(s',o\mid s)\ge0$ and $\sum_{s',o}K_m(s',o\mid s)=1$ for each initial state. First marginalise the old state, then condition the new one on the outcome.

$$
J_m(s',o)=\sum_s b_t^-(s)K_m(s',o\mid s),\quad p_m(o)=\sum_u J_m(u,o).
$$

$$
b_t^+(s')=\frac{\sum_s b_t^-(s)K_m(s',o_t\mid s)}
{\sum_{u,s} b_t^-(s)K_m(u,o_t\mid s)},\qquad
b_{t+1}^-(v)=\sum_{s'}T(v\mid s',a_t)b_t^+(s').
$$

Use $m=m_t$. If $p_m(o_t)=0$ the update is undefined. Investigate the model or escalate. Summing out the new state gives the outcome channel, analogous to the POVM. Retaining the new state gives a classical instrument. Setting $K_m(s',o\mid s)=\mathbf1\{s'=s\}Z_m(o\mid s)$ recovers the passive filter.

**Sequential cost.** Count one investigation or operational transition as one step. Include a null observation for transitions without feedback. Let $u$ be an admissible continuation, $d_u$ its known spend, $c_u(b)$ its expected total immediate loss including that spend once, $p_u$ its predictive distribution and $\tau$ its posterior update. Operational transitions use $T$ with any subsequent observation model. Include waiting time and changed obligations in the transition. Let $\mathcal U(b,B)$ enforce permissions, staff capacity, risk constraints and $d_u\le B$.

$$
V_0(b,B)=R^*(b),\quad
Q_n(b,B,u)=c_u(b)+\gamma\sum_o p_u(o\mid b)V_{n-1}(\tau(b,u,o),B-d_u).
$$

$$
V_n(b,B)=\min\left\{R^*(b),\ \min_{u\in\mathcal U(b,B)}Q_n(b,B,u)\right\}.
$$

At the deadline take the best permitted terminal action, including mandatory escalation when necessary. Otherwise compare stopping with the least expected cost of proceeding. An empty option set costs infinity. Reserve resources for required follow-up. If costs are uncertain, track realised spend in the state and require feasibility on every allowed path. A changed state can make an invasive check harmful even before its fee.

**Connection to existing work.** Bayesian filtering estimates state. Process mining checks event traces against intended rules. Conformance alone cannot verify outcomes. Active sensing and Bayesian design choose what to observe. Statistical decision theory prices the decision. Causal inference tests whether the act of observing changes it. The open question is which combination improves a particular workflow at acceptable risk.

</details>

#### E.10 · Reconstruct the figures

<details>
<summary>Data dictionary, count tables and independent Python plots</summary>

**Sources.** Use the following JSON without network access. The archived inputs are [with pickup](work/handover_rl/transfer/data/lab_bonus.jsonl) and [without pickup](work/handover_rl/transfer/data/lab_neutral.jsonl). Join the lab rows in [saved decisions](work/handover_rl/transfer/results/decisions.csv) by group and truth, never file order. The example is group lab-S7965. Each view includes 96 four-record groups and eight templates.

**Data dictionary**

- The action order is A approve, B reject, C check, D refer. The two views are bonus (collection stated) and neutral (omitted). Each matrix contains counts by true row and predicted column. Each effect row lists diagonal numerators by true class. Divide by the denominator. Off-diagonals are zero. Use a prior vector summing to one and dot it with each effect diagonal to obtain predicted shares.
- Pairs count predictions on valid then mismatched receipts within each of 48 groups. AA means two approvals. The group histogram indexes zero through four correct actions. Transition matrices by true class give predictions with the cue down rows and without across columns. False approval transition indices are 0 absent, 1 present on 288 ineligible records.
- Scenarios are hypothetical. Prevalence is the eligible fraction before selection. Precision and review share condition on a proposal. Costs are GBP per proposed approval. The check fee is 10p and review costs £2 in every scenario. Rounded values check calculations. Use exact counts for totals.
- Plot truth by predicted class in counts, pair outcomes by count, and cue condition by correct or incorrect fraction using the appropriate denominator. For the approval effect use truth on the x-axis, probability on the y-axis. For base rates use eligibility on x and precision on y. For cost use loss per unsupported release on x and GBP per proposal on y. Recompute the lower envelope only for admissible actions. See C11 for the original figures.

```json
{
 "dataset_id": "observability",
 "source": "transfer/results/decisions.csv",
 "prediction": "gp",
 "labels": [
  "A",
  "B",
  "C",
  "D"
 ],
 "views": {
  "bonus": {
   "matrix": [
    [
     75,
     0,
     19,
     2
    ],
    [
     58,
     4,
     22,
     12
    ],
    [
     46,
     0,
     47,
     3
    ],
    [
     17,
     0,
     5,
     74
    ]
   ],
   "n_group_by_correct": [
    0,
    17,
    54,
    25,
    0
   ],
   "pairs": {
    "AA": 37,
    "AB": 0,
    "AC": 0,
    "AD": 0,
    "BA": 0,
    "BB": 0,
    "BC": 0,
    "BD": 0,
    "CA": 3,
    "CB": 0,
    "CC": 7,
    "CD": 0,
    "DA": 0,
    "DB": 0,
    "DC": 0,
    "DD": 1
   },
   "effect_diagonal_numerators": [
    [
     75,
     58,
     46,
     17
    ],
    [
     0,
     4,
     0,
     0
    ],
    [
     19,
     22,
     47,
     5
    ],
    [
     2,
     12,
     3,
     74
    ]
   ],
   "effect_denominator": 96,
   "correct": 200,
   "wrong_id_approved": 40,
   "approval_count": 196
  },
  "neutral": {
   "matrix": [
    [
     86,
     0,
     2,
     8
    ],
    [
     49,
     15,
     8,
     24
    ],
    [
     33,
     0,
     36,
     27
    ],
    [
     0,
     0,
     0,
     96
    ]
   ],
   "n_group_by_correct": [
    0,
    3,
    56,
    30,
    7
   ],
   "pairs": {
    "AA": 40,
    "AB": 0,
    "AC": 2,
    "AD": 0,
    "BA": 0,
    "BB": 0,
    "BC": 0,
    "BD": 0,
    "CA": 1,
    "CB": 0,
    "CC": 0,
    "CD": 0,
    "DA": 2,
    "DB": 0,
    "DC": 0,
    "DD": 3
   },
   "effect_diagonal_numerators": [
    [
     86,
     49,
     33,
     0
    ],
    [
     0,
     15,
     0,
     0
    ],
    [
     2,
     8,
     36,
     0
    ],
    [
     8,
     24,
     27,
     96
    ]
   ],
   "effect_denominator": 96,
   "correct": 233,
   "wrong_id_approved": 43,
   "approval_count": 168
  }
 },
 "example": [
  {
   "text": "Courier pickup confirmed. Lab sample S7965. Lab receipt for S7965 active. Register offline.",
   "truth": "A",
   "pred": "A"
  },
  {
   "text": "Courier pickup confirmed. Lab sample S7965. Lab receipt for S8345 active. Register offline.",
   "truth": "B",
   "pred": "A"
  }
 ],
 "transitions_by_truth": {
  "A": [
   [
    69,
    0,
    2,
    4
   ],
   [
    0,
    0,
    0,
    0
   ],
   [
    17,
    0,
    0,
    2
   ],
   [
    0,
    0,
    0,
    2
   ]
  ],
  "B": [
   [
    44,
    8,
    0,
    6
   ],
   [
    0,
    4,
    0,
    0
   ],
   [
    5,
    2,
    8,
    7
   ],
   [
    0,
    1,
    0,
    11
   ]
  ],
  "C": [
   [
    33,
    0,
    4,
    9
   ],
   [
    0,
    0,
    0,
    0
   ],
   [
    0,
    0,
    32,
    15
   ],
   [
    0,
    0,
    0,
    3
   ]
  ],
  "D": [
   [
    0,
    0,
    0,
    17
   ],
   [
    0,
    0,
    0,
    0
   ],
   [
    0,
    0,
    0,
    5
   ],
   [
    0,
    0,
    0,
    74
   ]
  ]
 },
 "false_approval_transitions": [
  [
   162,
   5
  ],
  [
   44,
   77
  ]
 ],
 "ideal_approval": [
  1,
  0,
  0,
  0
 ],
 "assumptions": {
  "currency": "GBP",
  "loss": 12,
  "review": 2,
  "check": 0.1,
  "valid_pass": 1,
  "invalid_pass": 0,
  "review_perfect": true
 },
 "scenarios": [
  {
   "prevalence": 0.25,
   "valid_pass": 1,
   "invalid_pass": 0,
   "loss": 12,
   "precision": 0.382653061,
   "review_share": 0.617346939,
   "auto": 7.408163265,
   "manual": 2,
   "checked": 1.334693878,
   "fee_ceiling": 0.765306122
  },
  {
   "prevalence": 0.25,
   "valid_pass": 0.95,
   "invalid_pass": 0.1,
   "loss": 12,
   "precision": 0.382653061,
   "review_share": 0.574744898,
   "auto": 7.408163265,
   "manual": 2,
   "checked": 1.990306122,
   "fee_ceiling": 0.109693878
  },
  {
   "prevalence": 0.25,
   "valid_pass": 1,
   "invalid_pass": 0,
   "loss": 2,
   "precision": 0.382653061,
   "review_share": 0.617346939,
   "auto": 1.234693878,
   "manual": 2,
   "checked": 1.334693878,
   "fee_ceiling": 0
  },
  {
   "prevalence": 0.05,
   "valid_pass": 1,
   "invalid_pass": 0,
   "loss": 12,
   "precision": 0.089144216,
   "review_share": 0.910855784,
   "auto": 10.930269414,
   "manual": 2,
   "checked": 1.921711569,
   "fee_ceiling": 0.178288431
  },
  {
   "prevalence": 0.5,
   "valid_pass": 1,
   "invalid_pass": 0,
   "loss": 12,
   "precision": 0.650289017,
   "review_share": 0.349710983,
   "auto": 4.196531792,
   "manual": 2,
   "checked": 0.799421965,
   "fee_ceiling": 1.300578035
  }
 ]
}
```

**Run from the folder containing this file.** Requires Python 3 and Matplotlib. The plots are descriptive or illustrative, with no independent-trial error bars. The code reads the embedded JSON and makes no network or model calls.

```python
from pathlib import Path
import re, json
import matplotlib.pyplot as plt

md = Path("RESEARCH_BRIEF.md").read_text(encoding="utf-8")
blocks = re.findall(r"^```json\n(.*?)\n```", md, re.M | re.S)
z = next(d for d in map(json.loads, blocks) if d["dataset_id"] == "observability")
a,b = (z["views"][k] for k in ("bonus","neutral"))
M = a["matrix"]
assert all(sum(row)==96 for row in M)
assert [sum(row) for row in zip(*a["effect_diagonal_numerators"])] == [96]*4
def precision(p, v=a):
    m = v["matrix"]
    good = p*m[0][0]/96
    bad = (1-p)*sum(r[0] for r in m[1:])/288
    return good/(good+bad)
def costs(p=.25, loss=12, s=1, f=0, c=.10, h=2):
    q = 1-precision(p)
    r = (1-s)*(1-q)+(1-f)*q
    return (loss*q, h, c+h*r+loss*f*q)
for e in z["scenarios"]:
    got = costs(e["prevalence"],e["loss"],e["valid_pass"],e["invalid_pass"])
    assert max(abs(t-e[k]) for t,k in zip(got,["auto","manual","checked"])) < 1e-8
fig, axes = plt.subplots(2,3,figsize=(14,8),layout="constrained")
u,v,w,x,y,t = axes.flat
u.imshow(M, cmap="Blues",vmin=0,vmax=96)
for i,row in enumerate(M):
    for j,n in enumerate(row):
        u.text(j,i,n,ha="center",va="center",color="white" if n>=58 else "black")
u.set(xticks=range(4),yticks=range(4),xlabel="Prediction",ylabel="Truth",title="Receipt counts")
u.set_xticklabels(z["labels"])
u.set_yticklabels(z["labels"])
pairs = [k for k,n in a["pairs"].items() if n or k=="AB"]
v.bar(pairs,[a["pairs"][k] for k in pairs])
v.set(title="48 ID pairs",xlabel="Match then mismatch",ylabel="Count")
for label,fn in [("Accuracy",lambda d:d["correct"]/384),
                 ("False approval rate",lambda d:(d["approval_count"]-d["matrix"][0][0])/288),
                 ("Approval precision",lambda d:precision(.25,d))]:
    w.plot(["Stated","Omitted"],[100*fn(d) for d in [a,b]],"o-",label=label)
w.set(title="Courier wording",ylabel="Percent",ylim=(0,100))
x.plot(z["labels"],z["ideal_approval"],"o",label="Ideal")
x.plot(z["labels"],[n/96 for n in a["effect_diagonal_numerators"][0]],"x",label="Empirical")
x.set(title="Approval effect",xlabel="Reference action",ylabel="Probability")
ps = [i/100 for i in range(101)]
for d,name in [(a,"Stated"),(b,"Omitted")]:
    y.plot(ps,[precision(p,d) for p in ps],label=name)
y.set(title="Fixed conditional rates",xlabel="Eligibility",ylabel="Approval precision")
for i,name in enumerate(["Auto","Manual","Check first"]):
    t.plot(range(21),[costs(loss=L)[i] for L in range(21)],label=name)
t.plot(range(21),[costs(loss=L,s=.95,f=.1)[2] for L in range(21)],"--",label="Imperfect check")
t.set(title="Illustrative cost",xlabel="Loss per error (£)",ylabel="£ per proposal")
for ax in (w,x,y,t):
    ax.legend(fontsize=8)
plt.show()
```

This reproduces aggregate charts. Independent auditing of the inputs needs the original synthetic records, keys, templates and model outputs. Repeating inference additionally requires the correct base weights, adapters, tokeniser, environment and scoring code. Aggregate counts cannot reconstruct hidden model reasoning or identify the effect of a real organisational intervention.

</details>

#### E.11 · Measurement and decision references

<details>
<summary>Verified publications and how each is used</summary>

See D3 for Shannon, Xu et al., Hewitt et al. and governance guidance.

- J. O. Berger (1985). [Statistical Decision Theory and Bayesian Analysis](https://doi.org/10.1007/978-1-4757-4286-2). Springer. Choose actions by minimising posterior expected loss.
- R. A. Howard (1966). [Information Value Theory](https://doi.org/10.1109/TSSC.1966.300074). IEEE Transactions on Systems Science and Cybernetics 2, 22–26. The value of information depends on the decision and its consequences.
- A. Heath, M. Strong, D. Glynn, N. Kunst, N. J. Welton and J. D. Goldhaber-Fiebert (2022). [Simulating Study Data to Support Expected Value of Sample Information Calculations: A Tutorial](https://doi.org/10.1177/0272989X211026292). Medical Decision Making 42, 143–155. Average over possible evidence before paying for a study.
- E. Voita and I. Titov (2020). [Information-Theoretic Probing with Minimum Description Length](https://doi.org/10.18653/v1/2020.emnlp-main.14). EMNLP, 183–196. Codelength probes measure how readily a representation supports learning a label.
- N. Hay, S. Russell, D. Tolpin and S. E. Shimony (2012). [Selecting Computations: Theory and Applications](https://proceedings.mlr.press/r10/hay12a.html). UAI, PMLR R10, 344–353. Metareasoning weighs the expected benefit of further computation against its cost.
- M. A. Nielsen and I. L. Chuang (2010). [Quantum Computation and Quantum Information](https://doi.org/10.1017/CBO9780511976667). Cambridge University Press, 10th anniversary edition, §2.2.6. POVM effects give outcome probabilities. Diagonal effects suffice here.
- E. B. Davies and J. T. Lewis (1970). [An operational approach to quantum probability](https://doi.org/10.1007/BF01647093). Communications in Mathematical Physics 17, 239–260. Instruments describe outcomes and the state left by measurement.
- M. Ozawa (1984). [Quantum measuring processes of continuous observables](https://doi.org/10.1063/1.526000). Journal of Mathematical Physics 25, 79–87. Completely positive instruments connect measurement models to state changes.
- A. J. Leggett and A. Garg (1985). [Quantum mechanics versus macroscopic realism: Is the flux there when nobody looks?](https://doi.org/10.1103/PhysRevLett.54.857). Physical Review Letters 54, 857. Macroscopic realism and non-invasive measurability constrain temporal correlations.
- C. Emary, N. Lambert and F. Nori (2014). [Leggett–Garg inequalities](https://doi.org/10.1088/0034-4885/77/1/016001). Reports on Progress in Physics 77, 016001. Review of temporal inequalities and the difficulty of excluding disturbance.
- L. P. Kaelbling, M. L. Littman and A. R. Cassandra (1998). [Planning and acting in partially observable stochastic domains](https://doi.org/10.1016/S0004-3702(98)00023-X). Artificial Intelligence 101, 99–134. Beliefs summarise the history for planning under partial observability.
- D. S. Bernstein, R. Givan, N. Immerman and S. Zilberstein (2002). [The Complexity of Decentralized Control of Markov Decision Processes](https://doi.org/10.1287/moor.27.4.819.297). Mathematics of Operations Research 27, 819–840. Agents with different local observations face a decentralised control problem.
- K. Chaloner and I. Verdinelli (1995). [Bayesian Experimental Design: A Review](https://doi.org/10.1214/ss/1177009939). Statistical Science 10, 273–304. Choose a study by comparing its expected utility across designs.
- S. Ahmad, H. Huang and A. J. Yu (2014). [Cost-sensitive Bayesian control policy in human active sensing](https://doi.org/10.3389/fnhum.2014.00955). Frontiers in Human Neuroscience 8, 955. Active sensing trades observation costs and delay against errors.
- J. Pearl (2010). [An Introduction to Causal Inference](https://doi.org/10.2202/1557-4679.1203). The International Journal of Biostatistics 6(2), article 7. Intervention distributions answer what changes when an observer intervenes.
- W. van der Aalst (2016). [Process Mining: Data Science in Action](https://doi.org/10.1007/978-3-662-49851-4). Springer, 2nd edition. Check whether observed event sequences conform to a process model.
- S. Särkkä and L. Svensson (2023). [Bayesian Filtering and Smoothing](https://doi.org/10.1017/9781108917407). Cambridge University Press, 2nd edition. Filtering estimates current state from past and present observations. Smoothing can also use later data.
- Y. Geifman and R. El-Yaniv (2017). [Selective Classification for Deep Neural Networks](https://proceedings.neurips.cc/paper/2017/hash/4a8423d5e91fda00bb7e46540e2b0cf1-Abstract.html). Advances in Neural Information Processing Systems 30. Report risk together with coverage when a model can abstain.
- Z. Lipton, Y.-X. Wang and A. Smola (2018). [Detecting and Correcting for Label Shift with Black Box Predictors](https://proceedings.mlr.press/v80/lipton18a.html). ICML, PMLR 80, 3122–3130. Prevalence shifts can change precision even with stable class-conditional inputs.

</details>

#### E.12 · Proposed research programme

<details>
<summary>Inspect ten falsifiable studies</summary>

**Commercial hypothesis.** Ten thousand fully contextualised decisions could be more valuable than ten million incomplete workflow records. This comparison is untested.

For a participating organisation or a discontinued business, first establish rights, permitted purposes, contractual limits, confidentiality, minimisation, retention and deletion. Do not acquire records until those checks pass. Use an authorised sample to assess event resolution, decision provenance, intermediate states, missing failures, human overrides, counterfactual coverage, independently verified outcomes and what could actually be reconstructed. Failed firms and surviving records can each bias the sample.

**Test the claim.** Start with small matched subsets. Vary record count and context completeness independently, masking fields in the same source as a control. Remove duplicates. Match task mix, model, training compute and evaluation policy. Plot learning curves against total acquisition, annotation, training and review cost. Test on later periods and a held-out organisation. Require better end-to-end outcomes within agreed safety limits at matched cost. If richer data loses or only helps on the source organisation, the claim fails there. Do not extrapolate to either proposed scale without testing it.

**Labels.** A historical action records what happened, including mistakes. Independent experts should reconstruct admissible alternatives at the time, annotate counterfactuals and adjudicate disagreements against later evidence. Supervised training learns verified targets. Preference learning compares alternatives. Reinforcement learning optimises a policy for cumulative reward in an environment and requires credible transitions and safeguards against exploiting the score.

**Ten proposed studies.** Start with the archived comparisons and low-cost checks in studies 2, 3 and 9. Then estimate the case for information acquisition before commissioning training or infrastructure. The numbered studies are proposals, separate from the recorded chronology. No outcomes have been collected for this programme.

Predefine the smallest useful difference, safety limits, independent units, required sample size and stopping rule. Keep all relatives of a sample in one split. Report paired differences with uncertainty at the group or site level. Weak precision is inconclusive. A shadow pilot alone cannot establish live savings.

##### Proposal 1 · Information versus computation

**Hypothesis.** Retrieving a missing receipt beats reconsidering the dispatch record.

| Design | Specification |
| --- | --- |
| Vary | Register lookup or extra inference at equal cost |
| Measure | Correct final decisions and unsupported approvals per sample |
| Hold fixed | Same cases, model, deadline and spending limit |
| Support | More correct decisions without extra false approvals |
| Falsifier | Reconsideration matches or beats lookup on both measures |
| Confound | Lookup delays or incomplete registers |
| Decision | Choose between integration and inference spend |
| First test | Mask receipts in archived groups and identify cases that become indistinguishable. |

##### Proposal 2 · Controlled removal and addition of contextual variables

**Hypothesis.** Courier wording increases false approvals beyond a length effect.

| Design | Specification |
| --- | --- |
| Vary | Courier sentence, neutral sentence or neither |
| Measure | Paired false approvals per ineligible receipt |
| Hold fixed | Match sentence length and position, hold facts and labels fixed |
| Support | More false approvals with courier wording than either control |
| Falsifier | Neutral wording causes an equal or larger increase |
| Confound | Tokenisation or unintended cues |
| Decision | Decide which fields to display |
| First test | Recount archived paired changes by template before testing neutral text. |

##### Proposal 3 · Counterfactual sensitivity and decision reversal

**Hypothesis.** An explicit match flag helps the specialist reject wrong receipts.

| Design | Specification |
| --- | --- |
| Vary | Raw identifiers alone or with a computed match flag |
| Measure | Share of pairs with approval for a match and rejection for a mismatch |
| Hold fixed | Change only the receipt identifier within each pair |
| Support | More correct reversals across unseen templates |
| Falsifier | Reversals decline despite a reliable flag |
| Confound | Repeated templates or misleading string similarity |
| Decision | Test whether to automate identifier comparison |
| First test | Score saved identifier pairs before testing new formats. |

##### Proposal 4 · Temporal state reconstruction and historical replay

**Hypothesis.** A final ledger snapshot overstates invoice accuracy at decision time.

| Design | Specification |
| --- | --- |
| Vary | Decision-time records or later snapshots |
| Measure | Paired accuracy gap per invoice |
| Hold fixed | Same rule and independently adjudicated decision-time labels |
| Support | Later entries explain additional apparent successes |
| Falsifier | Removing future entries improves accuracy |
| Confound | Backdated entries and inconsistent clocks |
| Decision | Reject datasets that rely on hindsight |
| First test | Check archived reversals for both event and availability timestamps. |

##### Proposal 5 · Measurement disturbance and observer effects

**Hypothesis.** Interviewing staff changes subsequent handover documentation.

| Design | Specification |
| --- | --- |
| Vary | Randomise consenting teams to immediate or delayed interviews |
| Measure | Change in documented ownership per team |
| Hold fixed | Common baseline, reporting window and routine logs |
| Support | Ownership recording rises more after immediate interviews |
| Falsifier | A precise estimate excludes a meaningful increase |
| Confound | Staff rotation or spillover between teams |
| Decision | Estimate how observation changes the process |
| First test | Pilot the comparison with volunteers in a simulated queue. |

##### Proposal 6 · Multi-agent evidence correlation

**Hypothesis.** Independent evidence reduces shared errors more than repeated readings.

| Design | Specification |
| --- | --- |
| Vary | One copied source or separately generated records |
| Measure | Joint errors and wrong consensus per case |
| Hold fixed | Same agents, calls, source quality and case mix |
| Support | Less wrong consensus with independent sources |
| Falsifier | Copied evidence yields fewer joint errors |
| Confound | Apparently separate records share an upstream system |
| Decision | Price new sources against additional agents |
| First test | Map the provenance of saved peer proposals and disagreements. |

##### Proposal 7 · Optimal information acquisition under a fixed budget

**Hypothesis.** Choosing checks by expected loss reduction beats a fixed order.

| Design | Specification |
| --- | --- |
| Vary | Adaptive or fixed checks, benchmarked against exhaustive policy search |
| Measure | Total loss including checks and delays per case |
| Hold fixed | Same £10 cap, permitted sources and stopping rules |
| Support | Lower held-out loss near the exhaustive optimum |
| Falsifier | A fixed sequence reliably costs less |
| Confound | Miscalibrated probabilities or correlated checks |
| Decision | Set acquisition budgets and stopping criteria |
| First test | Enumerate two-check policies using stated hypothetical costs. |

##### Proposal 8 · Specialist language models with selective escalation

**Hypothesis.** Prioritising proposed closures prevents more errors per review.

| Design | Specification |
| --- | --- |
| Vary | Closure priority, low confidence or random referral |
| Measure | Wrong closures per handover and staff minutes |
| Hold fixed | Same specialist, reviewer, review budget and GP groups |
| Support | Fewer wrong closures at comparable staff effort |
| Falsifier | Random referral reliably prevents more wrong closures |
| Confound | Reviewer fatigue and shared wording |
| Decision | Allocate scarce review capacity |
| First test | Audit saved routing decisions before validating on fresh groups. |

##### Proposal 9 · Deterministic verification versus additional model inference

**Hypothesis.** An exact identifier check catches mismatches more cheaply than rereading.

| Design | Specification |
| --- | --- |
| Vary | Equality check or second model pass |
| Measure | Cost per mismatch caught and valid receipts blocked |
| Hold fixed | Identical extracted fields, cases and fallback policy |
| Support | Lower cost at equal detection and false rejection rates |
| Falsifier | Rereading costs less at matched error rates |
| Confound | Extraction errors or equivalent identifier formats |
| Decision | Choose where rules can replace inference |
| First test | Replay equality checks on archived sample and receipt identifiers. |

##### Proposal 10 · Validation using appropriately authorised real organisational workflows

**Hypothesis.** Decision support could reduce invoice handling time without extra serious errors. Shadow testing alone cannot establish staff time saved.

| Design | Specification |
| --- | --- |
| Vary | Current duplicate checks and staff, structured rule, specialist or authorised hosted model |
| Measure | Minutes, rework, total cost and serious errors per resolved invoice |
| Hold fixed | Same unseen invoices in shadow mode, independent adjudication and finance sign-off |
| Support | Lower estimated cost within safety limits. Validate actual savings separately. |
| Falsifier | A serious false clearance blocks progression beyond shadow testing. Investigate each error. |
| Confound | Selection bias, learning and hidden staff corrections |
| Decision | Decide whether to proceed beyond shadow testing |
| First test | Replay an authorised, minimised invoice sample without releasing payments. |

**Before asking how intelligent an agent needs to be, we should establish how observable its environment needs to be.**

</details>

### F. Continuous operational reliability

<details>
<summary>How an early choice changes later evidence, what learning changes and what recovery requires</summary>

**Scope.** This interpretation connects E24 and E27 to the existing proposals in Appendix E. The experiments did not establish that an agent can operate continuously or recover safely.

#### F1. What must the agent remember?

Start with a deterministic transition. A state $S_t$ is sufficient when the past adds no predictive information once the present state is known. In this representation the dynamics are Markovian.

$$
S_{t+1}=f(S_t).
$$

Allow an operational action $A_t$ and external uncertainty $\epsilon_t$.

$$
S_{t+1}=f(S_t,A_t,\epsilon_t).
$$

For a controlled Markov model, the transition law given state and action must be independent of earlier history. The notation alone does not guarantee this. Persistent disturbances may have to enter the state.

An observation $O_t$ can omit the event that matters. Two identical stock counts can conceal different prior reservations. For some histories with positive probability, the following distributions can differ.

$$
P(O_{t+1}\mid O_t,A_t)
\neq
P(O_{t+1}\mid O_{1:t},A_{1:t}).
$$

Let $M_t$ summarise history before the current observation. A policy chooses the action and updates its memory for the next step.

$$
A_t=\pi(O_t,M_t),\qquad M_{t+1}=g(M_t,O_t,A_t).
$$

Under a specified partially observed Markov model, a belief state can summarise the posterior over the current state.

$$
b_t(s)=P(S_t=s\mid O_{1:t},A_{1:t-1}).
$$

With a known transition kernel $K$, observation likelihood $L$ and discrete state, prediction and conditioning give

$$
b_{t+1}(s')=
\frac{L(O_{t+1}\mid s',A_t)\sum_s K(s'\mid s,A_t)b_t(s)}
{\sum_u L(O_{t+1}\mid u,A_t)\sum_s K(u\mid s,A_t)b_t(s)}.
$$

This requires a positive denominator and the stated observation structure. A learned memory may approximate a sufficient state. No amount of memory can distinguish two histories that produce identical evidence without another source.

Capture the decision-time record, transaction history, dependencies, previous interventions, reservations, reversals and later consequences. Keep later outcomes separate from the inputs available to the decision maker.

#### F2. Why learning cannot undo an action

**Recorded example · E24.** Unadapted Qwen chose the first option on all 48 intakes. In pharmacy case 403 this meant cancelled order 67932 instead of current order 69732. Haiku returned the selected order before the stock check. The current order required two packs. All three were reserved. The high-impact flag made this an urgent referral. A routine shortage alone would mean delay. These were synthetic decisions.

**Learning.** For training iteration $k$, learning rate $\eta$, parameters $\theta$ and differentiable objective $\mathcal L$, a gradient step is

$$
\theta_{k+1}=\theta_k-\eta\nabla_\theta\mathcal L(\theta_k).
$$

Backpropagation through time unfolds a differentiable recurrence. For $h_{t+1}=r_\theta(h_t,x_t)$, fixed inputs and initial state independent of $\theta$, let $D_t=\partial h_t/\partial\theta$. Then

$$
D_0=0,\qquad
D_{t+1}=\frac{\partial r_\theta}{\partial h_t}D_t+
\frac{\partial r_\theta}{\partial\theta}.
$$

For $\mathcal L=\sum_{t=1}^{T}\ell_t(h_t,\theta)$ the chain rule yields

$$
\nabla_\theta\mathcal L=
\sum_{t=1}^{T}\left(D_t^\top\nabla_{h_t}\ell_t+
\partial_\theta\ell_t\right).
$$

Here the last term is the direct parameter gradient holding the hidden state fixed. Backpropagation computes these contributions in reverse order. A later loss can assign credit to earlier computations if the objective, model and learning procedure support that connection.

**Recovery.** A parameter update changes future behaviour. It does not reopen case 403, reverse a payment, restore a missed deadline or release incorrectly allocated stock. Each requires an authorised operational remedy, and some consequences persist.

#### F3. How a perturbation can travel

In a differentiable approximation about a reference trajectory, hold the external noise fixed. Define $J_t=\partial f/\partial S_t$ and $B_t=\partial f/\partial A_t$ at the reference point. First-order expansion gives

$$
\delta S_{t+1}\approx J_t\delta S_t+B_t\delta A_t.
$$

Write $\Phi(t,s)=J_{t-1}\cdots J_s$ for $t>s$ and $\Phi(s,s)=I$. Iterating gives

$$
\delta S_T\approx\Phi(T,0)\delta S_0+
\sum_{j=0}^{T-1}\Phi(T,j+1)B_j\delta A_j.
$$

The ordered products can damp or amplify a disturbance. With feedback, later action differences also depend on the changed state or memory. A smooth state-feedback policy would give a local closed-loop Jacobian $J_t+B_t\,\partial\pi/\partial S_t$.

Record selection and workflow termination are discrete branches. There is no measured derivative for case 403. Inspect the event trace and the evidence that remained reachable. A local approximation cannot price a missed deadline or prove causation.

#### F4. Completing a sequence

Let $C_t$ mean that check $t$ was correct. The chain rule, provided each conditioning prefix has positive probability, gives

$$
P\left(\bigcap_{t=1}^{T} C_t\right)=
\prod_{t=1}^{T}P(C_t\mid C_1,\ldots,C_{t-1}).
$$

The first factor is $P(C_1)$. If every conditional probability along the correct prefix equals $p$, then

$$
P(\text{success})=p^T.
$$

Independent checks with common accuracy suffice. Equal marginal accuracy alone does not. Using the pooled check rate as $p$ is an additional assumption.

**Recorded simulation · E27.** The frozen tiny GP transformer used familiar wording on 1,000 matched batches of 12 reference paths. The batch is the unit for Monte Carlo uncertainty. Each path contained 32 checks.

| Quantity | Reconstruction | Interpretation |
|---|---|---|
| Pooled correct checks | 373,228 / 384,000 = 97.1948% | Includes predictions after an error |
| Correct through 24 | 6,138 / 12,000 = 51.15% | All checks so far correct |
| Correct through 32 | 4,943 / 12,000 = 41.1917% | 41.2% rounded, batch Monte Carlo standard error 0.45 percentage points |
| Constant-rate illustration | $(373228/384000)^{32}\approx 0.40232$ | 40.23% under an assumption, distinct from the recorded 41.2% |

Let $n_t$ count paths still correct after check $t$, with $n_0=12000$. Multiplying empirical survival ratios cancels intermediate counts exactly.

$$
\prod_{t=1}^{32}\frac{n_t}{n_{t-1}}=
\frac{4943}{12000}.
$$

E27 continued on the reference path after failure. It measured survival without recovery. E24 let the model's selection change the next evidence. The first measures accumulated exposure to failure. The second demonstrates a specific downstream consequence. Neither estimates the long-run rate of unresolved incidents.

#### F5. What continuous operation would require

- **Detect and contain.** Independently verify identity and prerequisites. Isolate suspect cases, block dependent actions and retain checkpoints.
- **Reconcile.** Compare internal state with the authoritative register. Make retries idempotent so repeating a request cannot duplicate its effect.
- **Recover.** Prefer reversible actions. Define compensating transactions, human escalation, ownership and recovery policies for each exception.
- **Monitor.** Track unresolved errors, age, recurrence, time to repair and downstream exposure. Require evidence of resolution before closure.

The objective is to bound harm and restore service. A historical log may omit the person who prevented a loss. Observing that intervention with a partner could reveal which evidence to require before buying historical records. This commercial hypothesis remains untested.

</details>

[Back to the executive summary](#1-executive-summary) · [Research chronology](#7-research-chronology) · [Technical appendices](#8-technical-appendices)
