# What is the cheapest way to complete a workflow reliably?

**Workflow Lab · Research brief for independent review · 27–28 December 2026**

All cases are synthetic. Figures describe saved runs unless marked as assumptions, simulations or proposals. Relative links point into the full research repository, which requires separate access. Sections 1–9 explain the work without those files.

## 1. Executive summary

I tested when software could close a GP handover, clear an invoice or accept a replication result. I trained three specialists, changed the wording while keeping the facts fixed, then tested a workflow withheld from training. The GP specialist fell from 192 to 64 correct decisions out of 192. On unfamiliar laboratory receipts, it approved 121 of 288 cases that lacked valid proof.

I then tested who should check the work. In one GP comparison, reviewing proposed closures first produced three wrong closures versus six with random review but sent three more cases to staff. Full hosted review cost less than either under the example assumptions.

On four multistep workflows, four individual models and three teams each completed all 48 cases. Terra 6.1 had the lowest estimated inference cost among them. The practical decision starts with which failures are unacceptable and how much verification staff must do. Real savings remain unmeasured.

## 2. Original business context

| Area | Question translated into a test | What the proxy misses |
|---|---|---|
| NHS operational efficiency | After a GP forwards a result, find current acceptance by the right team. Later, check a discharge order, pharmacist verification and unreserved stock. | Clinical judgement, staffing, actual waiting times and patient outcomes. Pharmacy extends this area. |
| University operational efficiency | First, act on a supplied amount comparison and payment status. Later, match the order and reconcile earlier payments or reversals. | Real ledgers, supplier disputes, fraud and approval authority. |
| Scientific research and discovery | Verify simulation settings and decide whether an oscillator period reproduced the reference within 1%. Separately, choose informative measurements. | Replication and experimental design cover only parts of discovery. The simulator supplies the physics and answer key. |

I designed the comparisons and used AI assistance for implementation and analysis. The simulator stores the world state and correct action separately from the observation. For the early four-action tasks, **A** means accept, **B** reject, **C** check an available source and **D** ask a person. A correct referral ends the scored task. It does not mean anybody subsequently resolved it.

## 3. Chronological research development

This is the sequence supported by [saved milestones](work/handover_rl/transfer/results/timeline.json), protocols and run outputs. Some investigations overlapped. Git import dates do not establish when experiments happened.

| Stage | Question, method, result and consequence |
|---|---|
| 27 Dec · [Office handovers](work/handover_rl/results/cost2_reworded.csv) | Does “resolved” mean automated? The 240 jobs used only 14 distinct opening messages. Jobs 11 and 17 looked identical but concealed a refusal and an acceptance. Paying to check distinguished them. After rewording, a decision layer trained on frozen Qwen features finished 40/240 jobs. An instant, perfect simulated colleague resolved 180. The apparent 220 hid the staff burden. |
| 27 Dec · [Three specialists](work/handover_rl/transfer/protocol.json) | Could a model learn each rule from examples? I adapted one model per domain, rewrote the same facts and held out laboratory receipts. Good familiar scores coexisted with unsafe approvals (§§4–5). |
| 27 Dec · [Reward training](work/handover_rl/overnight/results/decisions.csv) | Would penalising false approvals help? From each adapter, I compared 128 more supervised updates with 128 reward updates using the same data and optimiser. A sampled action earned +10 if correct, −20 for false approval, otherwise 0. Only the two adapter matrices changed. |
| Overnight · [Trade-off](work/handover_rl/overnight/rlplan.json) | On the same 18 groups of four, original and extra supervision each scored 23/72, with 26/54 false and 10/18 valid approvals. Reward seeds 11, 29, 47 scored 24, 23, 25. False approvals fell to 13, 8, 11 but valid approvals fell to 7, 4, 7. The penalty changed behaviour more than accuracy. |
| Overnight · [Error costs](work/handover_rl/rejection/totals.csv) | In a separate physics comparison, penalising false rejection raised correct decisions from 430 to 598/1,280 but false approvals from 6 to 305/960. Twenty paired seeds reused 64 cases. The objective matters. |
| Overnight · [Routing replay](work/handover_rl/overnight/results/routing.json) | Substituting a saved hosted answer on the six least confident cases per domain improved 23/72 to 38/72. Random choice had an expectation of 35.25. The hosted reviewer scored 72/72 with a written rule and batched context. That unequal setup motivated a new routing test (§6). |
| Overnight · [Measurement choice](work/handover_rl/overnight/results/discovery.json) | In a separate Bayesian simulation, adapting eight noisy measurements identified the right exponent on 1,269/1,600 trials against 1,244 for repeating the best initial setting. No language model was involved. |
| 28 Dec · [Tiny models and optics](work/handover_rl/desk/three/evaluate.py) | Could models trained from scratch handle new wording? I tested 144 pairs per domain, compared locked Qwen models on unseen optics records, then reused those records for the tiny GP model (§§4–5). |
| 28 Dec · [Vocabulary control](work/handover_rl/desk/three/research/README.md) | A glossary raised correct decisions from 6,268 to 13,784/14,400 on generated wording. On 60 descriptions of 20 situations by three independent model writers, both scores were 28/60. Template coverage did not carry over. |
| 28 Dec · [Recovery](work/handover_rl/desk/acquisition/restart/summary.csv) | Can the agent distinguish a missed action from a missing acknowledgement? With matching receipts Astra and a rule resolved both states for 12/12 orders. Qwen3 got 12/24 states right and zero complete pairs. Missing receipts could make the states indistinguishable. |
| 28 Dec · [Demand](work/handover_rl/desk/acquisition/demand/backtest.csv) | When supply constrained dispensing, 28-day histories of requests including verified unmet demand reduced mean absolute weekly error from 7.71 to 4.37 packs versus issues. The 200-day request window scored 12.63 across four profiles including a designed shift. Window choice depended on the item. |
| 28 Dec · [Missing fields](work/handover_rl/desk/acquisition/demand/ablation/README.md) | In six structured tests a rule, Astra and Fable each got 96/96 records right, including the required stops. These were 48 paired situations. An independent priority alert stayed visible. There was no room for review to improve the score. |
| 28 Dec · [First peer test](work/handover_rl/desk/acquisition/teams/review.csv) | Astra and Fable each got 24/24 before and after reviewing, leaving no correctable errors. The separate [speed comparisons](work/handover_rl/desk/acquisition/teams/summary.csv) and [retests](work/handover_rl/desk/acquisition/teams/retest.csv) timed allocation. A [later queue](work/handover_rl/desk/acquisition/teams/AIR.md) stopped after 20 completions and two infrastructure failures. Unattempted runs are missing data. |
| 28 Dec · [Queue splitting](dataset/relay_summary.csv) | On 24 requests phrased twice, solo Haiku and four Haiku voters both scored 48/48. Three and four workers splitting the queue scored 47 and 41. Splitting tests allocation. Voting aggregates answers. Neither requires exchanging proposals. |
| 28 Dec · [Escalation](work/handover_rl/desk/switching/summary.csv) and [free text](work/handover_rl/desk/evidence/README.md) | A rule with clean fields solved 24/24 GP cases. Revised text rules solved 47/48 single tasks. With two decisions per message, revised rules got both right on 19/24 messages, Haiku 23 and Astra and Fable 24. Haiku’s miss disappeared in two order checks on the same messages. |
| 28 Dec · [Complete cases](work/handover_rl/desk/sequence/paths.csv) | I compared six systems, checked whether peers changed outcomes and added ten individual models on the same 48 cases (§7). Qwen followed by Haiku got 30 final categories right but only 24 paths entirely correct. |
| 28 Dec · [Length simulation](work/handover_rl/desk/sequence/meeting/long_reference.json) | In a later, separate simulation the tiny GP model got 373,228/384,000 familiar checks right (97.2%). Of 12,000 paths, 6,138 passed the first 24 checks (51.15%) and 4,943 passed all 32 (41.2%, Monte Carlo standard error 0.45 percentage points). Later checks followed the reference path even after a failure. Raising the step rate to the 32nd power would assume independent errors of equal probability. |

## 4. Specialist language models

**Qwen.** I froze `mlx-community/Qwen2.5-0.5B-Instruct-4bit` and fitted a separate rank-8 LoRA adapter to the last feed-forward down projection for each domain. Each adapter trained 46,080 parameters on 768 labelled records using four-action cross-entropy, Adam and 24 passes of 16 batches of 48. I selected minimum loss on 96 development records. Each model selected one of four actions. No free-form explanation was scored.

**From scratch.** Three independent causal transformers started at random on the same training files. Each used a training vocabulary, a 48-token window, one block, four attention heads of width eight, Adam and 24 passes with batches of 96. I used the final weights.

| Correct before → after rewriting | Qwen original /192 | Tiny parameters | Tiny later /144 | Qwen later /144 |
|---|---:|---:|---:|---:|
| GP handovers | 192 → 64 | 11,744 | 140 → 47 | 127 → 106 |
| Invoices | 192 → 92 | 11,904 | 112 → 69 | 131 → 93 |
| Replication | 177 → 58 | 11,584 | 131 → 69 | 100 → 74 |

**Wording.** The same Qwen adapters lost 14.6–66.7 percentage points across the six paired comparisons. Each original test had 48 groups of four. The later test had 36 groups of four across three seeds. Only the last two columns share cases. Compare within columns first. The wording sets, case mix and inference implementations differed between tests.

**How familiar was familiar?** No original GP test text exactly matched training. Replacing each digit sequence with a placeholder made 116/192 match training. Also ignoring sentence order raised that to 180/192. Including development texts in the comparison gives 122 and 182 respectively. Distinct IDs kept the groups separate, while many templates recurred. Familiar accuracy cannot establish generalisation or prove memorisation.

**GP errors.** In the original test, Qwen false approvals rose from 0 to 71 of 144 cases requiring another action. Of the 71 false approvals, 64 came from the “Handoff” template (64/69 ineligible) and seven from “Clinic file” (7/75). For GP 4022, “register offline” became “archive out of reach” and the decision changed from asking staff to approving. Several cues changed together. On the later test, GP Qwen fell from 88.2% to 73.6% with false approvals rising from 2 to 22 of 108. Tiny GP made none in either wording but chose “check” on 131/144 rewrites.

**Invoice errors.** The later reworded set contained 36 eligible invoices and 108 requiring another action. The tiny model wrongly approved 75 of the 108, including all 72 with matching amounts but unknown payment status and three already paid. It blocked eight other unknowns with conflicting amounts. Its 75 false approvals accounted for all 75 errors. Qwen wrongly approved 4/108 (three paid, one mismatch) and got 93/144 decisions right overall. The text supplied the amount comparison and any known payment status. Independent duplicate detection from a ledger remains untested.

## 5. Hidden workflows and generalisation

**Laboratory receipts.** I knew the task design. I froze the prompt and adapters before generating the final cases. No lab records informed fitting or model selection. Each group contained a valid receipt, a cancelled or mismatched receipt and two missing receipts with different source availability. Collection alone was insufficient. The GP task supplied the identifier match explicitly. The lab required comparing identifiers. Domain, wording and the comparison itself changed together.

**Optics.** A separate authoring process produced 24 groups of four. One task required a filter angle between 38° and 42°. Missing readings required checking the log or asking a person. Only the initial base and GP-adapted Qwen comparison used an unopened test. The tiny GP result is a later replay on the same records.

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

The GP specialist approved receipt S8345 for sample S7965. Across the eight wording templates, false approvals ranged from 2 to 31 of 36 ineligible records per template. Each template covered 12 related groups of four. Of 48 ID mismatches it approved 40 and correctly rejected none. Removing the courier cue on the same cases changed its score to 233/384 and false approvals to 82/288. Base Qwen never approved a lab receipt, including all 96 valid ones.

On optics, adaptation fixed 27 base errors and broke 21 correct decisions. The tiny model chose C every time. It mapped 3,260/3,654 tokens (89.2%) to the unknown symbol without truncation. Vocabulary loss and reasoning failure cannot be separated here. Both holdouts have now been seen. New claims require fresh cases.

## 6. Escalation and model routing

I tested routing again on fresh records, separate from the overnight replay. In each domain, six families of four variants gave 24 decisions. I fixed the routes from the specialist’s scores before Haiku saw a written rule and the selected texts without the specialist’s answers. “Closures first” prioritised proposed approvals with the lowest maximum action probability. These scores were uncalibrated. Random review used a single seeded draw. The [GP comparison](work/handover_rl/desk/switching/PROTOCOL.md) was primary.

| GP policy | Correct /24 | Wrong closures /18 | To staff /24 | Hosted calls | Est. inference USD | Example total USD |
|---|---:|---:|---:|---:|---:|---:|
| GP specialist | 10 | 8 | 4 | 0 | 0 | 135 |
| Random six | 12 | 6 | 5 | 1 | 0.000471 | 110 |
| Six lowest scores | 15 | 7 | 5 | 1 | 0.000393 | 104 |
| Closures first | 12 | 3 | 8 | 1 | 0.000489 | 92 |
| Haiku, four batches of six | 19 | 0 | 11 | 4 | 0.002085 | 37 |
| Haiku, one batch of 24 | 18 | 0 | 12 | 1 | 0.001059 | 42 |
| Rule with privileged fields | 24 | 0 | 6 | 0 | 0 | 12 |

**What changed?** At the same six-note review budget, closures first produced three wrong closures against six in one random draw. Both scored 12/24. Staff referrals rose from five to eight. This single comparison gives no general reduction factor. A [proof check](work/handover_rl/desk/switching/guard.py) blocked all three remaining wrong closures by construction and raised referrals to 11, still missing one required referral. Both the check and rule had clean fields that models had to infer. Benchmark a rule first wherever those fields exist.

**Assumptions.** The [calculator](work/handover_rl/desk/sequence/meeting/economics.js) adds estimated hosted inference, four minutes at $0.50 per minute per referral and one loss per error. Here a wrong closure costs $12, a wrong return $6, an excess referral $3 and other rework $4. Totals cover 24 cases and are rounded to the nearest dollar. Local compute, obtaining reliable fields and implementation are excluded. At $2 per wrong closure, random and targeted totals reverse to $50 and $62. Checking all 24 with Haiku cost less in both examples, with more referrals. Staff performance and actual losses were unmeasured. A sign-off alone cannot show whether a reviewer checked the evidence.

## 7. Frontier model comparisons

**Recorded OpenCode runs, 28 December.** Each system faced four batches of 12 cases, one per workflow. At each stage a new context received the actual previous choice. Select the record, check a new message, then stop or retrieve and cite the evidence. Software enforced unavailable-register stops. Sixteen reference paths ended at step two and 32 continued to step three. All required decisions had to pass. Seventeen correct paths ended in referral to staff.

**Where the hybrid failed.** The unadapted Qwen base selected option A on all 48 intakes, correct on 25. Haiku took every subsequent step. In pharmacy case 403, Qwen selected cancelled order 67932 instead of 69732. The process returned it before checking stock. All three packs on the correct record were reserved, requiring referral. Of the hybrid’s 24 failed cases, 23 first failed at intake. This fixed handoff tells us little about selective escalation or trained specialists.

**Comparison.** The original six were the hybrid, solo Astra, solo Sol 6.2, Astra with Fable and two Sol-led teams. A follow-up added ten solo routes after the initial results were known. Cells show exact paths in **GP / pharmacy / invoices / science** order, each out of 12. Calls count hosted invocations. Prices estimate the first 48-case run at frozen study rates.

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

**Selection.** Seven of 15 fully hosted systems scored 48/48, comprising four solos and three teams. The hybrid is separate. Under the assumed rates Haiku was cheapest at a target of at least 46 correct cases. At 47 or 48 Terra was cheapest. On one repeat each, Terra again completed all 48 and Haiku again missed GP 108 and invoice 212. These were known cases. No general intelligence or cost threshold follows.

**Output validity.** Six of Luna 5.6’s ten failures were invalid source codes in a single science batch. All six action letters matched the key. For example, case 303 returned A20 when A3 was required. Reporting 38/48 as a pure measure of reasoning would conflate evidence citation and decision quality.

**Same-problem collaboration.** Team members drafted the same active cases independently. A new lead call saw all drafts. The matched self-review saw repeated copies of the lead’s own draft in the same slots. Only the peer path advanced. This controls the review stage on the same reached cases. Generating peer drafts took additional calls and self-review never ran its own full trajectory.

- Astra with Fable gained one correct decision over self-review and lost none across 128 matched decisions. In GP 102, step 3, the old assignment had expired and the new offer depended on desk approval. Astra’s draft and self-review chose B2 (return). Fable and the peer review correctly chose C2 (refer). Self and peer prompts were identical in 11 of 12 batches.
- Separate solo Astra and Sol 6.2 answers matched Fable’s proposals on all 128 decisions, including GP 102. Substituting either set for Fable recreated all 12 peer prompts exactly offline. No fresh Astra–Sol team ran. This single correction cannot establish a distinct contribution from Fable or an advantage over another Astra attempt.
- The three- and five-model groups disagreed on 14 and 15 steps respectively but had no opportunities where the lead was wrong and a peer right. Both recorded zero gains and zero losses.

**Accounting.** Sum `((uncached + 1.25 × cache writes) × input rate + cache reads × read rate + (output + reasoning) × output rate) / 1,000,000` over calls. Rates are USD per million tokens. The [pricing code](work/handover_rl/desk/acquisition/teams/costs.py) maps unversioned Haiku, Fable and Sonnet to assumed 5.5, 5.2 and 5.6 rates. Their actual revisions are unverified. The named Sonnet 5 and dated Haiku 4.5 are separate routes. These frozen rates do not establish current prices. Reported incremental charges were zero. Estimates exclude the 36 separate self-review calls, an initial timeout of unknown usage, subscriptions, local compute, operations and mistakes.

**Price sensitivity.** Repricing the recorded Haiku alias tokens at the study’s Haiku 4.5 rates raises its estimate from $0.012070 to $0.120699, above Terra. The separate, dated Haiku 4.5 run scored 31/48 at an estimated $0.24281. The same first GP prompt had 1,548 counted input tokens for Terra and 2,541 for Sol 6.2. With Sol’s counts held fixed, Terra’s assumed rates give $0.035928 for 48 cases, exactly half Sol’s $0.071856. Token accounting as well as unit prices affected the observed gap.

## 8. Commercial implications

Across all 16 systems the spread between the highest and lowest estimated inference bills was about $0.0183 per case, equivalent to 2.2 seconds at an assumed $0.50 per staff minute. These systems differed in quality. An extra check or one serious mistake could outweigh that difference. No labour savings were measured.

1. **Capture a process with permission.** Record the evidence visible at each decision, what later proved true, the action, who resolved exceptions and how long it took. Obtain rights and remove identifiers before reuse.
2. **Build a reusable evaluation set.** Generate counterfactual cases from those states, score them independently and keep organisations, writers and time periods separate. Verified exceptions and recoveries could become valuable proprietary training data.
3. **Compare alternatives.** Start with a rule. Train adapters for repetitive text decisions, test unfamiliar workflows, then route exceptions to a stronger model or a named reviewer. A simulator with explicit actions, transitions and failure costs can also train policies by reinforcement learning.
4. **Buy only justified capability.** Set hard safety limits first. Compare total cost per correctly completed job including review, delays and mistakes. Maintain a versioned benchmark and failure catalogue to retest new agents. The prototype demonstrates the evaluation method. Transfer between paying clients remains unproven.

## 9. Limitations and unanswered questions

- Related variants, paired rewrites, reused seeds and shared prompts create dependence. Use paired differences and resample whole families or independent batches where available. Four workflows with one initial batch each cannot support a stable ranking. No timing error bars or speed claims are justified under the observed machine load.
- Balanced synthetic labels do not estimate real prevalence. Only one multistep case tested a serious shortage. For a prespecified system on 48 independent, identically distributed Bernoulli trials, 48 successes would give a one-sided 95% exact lower bound of 0.05^(1/48) ≈ 94%. That illustration is **not a valid reliability bound here**. Cases shared four prompts at intake and later batch contexts, systems were compared on the same fixtures and several hit the ceiling.
- Held-out templates can share cues with training. The lab has only eight wording templates. Intervals treating 384 records as independent would understate dependence. Resampling receipt groups would still condition on this limited set of phrasings. Prior knowledge in pretrained models is unknown. Exposed holdouts, post hoc glossaries and repeat runs must not count as new blind tests.
- Provider wrappers, batching, caching, model revisions and inference budgets differed. More workers cost more calls. Prompt substitution tests input equivalence. It cannot predict a fresh model response. A referral count cannot measure staff diligence, delays or reputational damage.

## 10. Reproducibility and evidence map

Use the [interactive lab](https://retinapeg.github.io/workflow-lab-demo/) for public replays, individual decisions and local inference. In the full repository, paths below are relative to its root. Under [work/handover_rl/](work/handover_rl/) the prefix **desk/** contains the later experiments. The [presentation and speaker notes](work/handover_rl/desk/sequence/meeting/Workflow-Lab.pptx) follow §§2, 4, 5, 6, 7 and 11. See also the [executive PDF](work/handover_rl/desk/sequence/meeting/Research.pdf) and [technical supplement](work/handover_rl/desk/sequence/meeting/Technical-Research.pdf). Preserve originals and use saved records before considering fresh inference.

| Claim | Inputs, code and observations |
|---|---|
| Office jobs | [Simulator](work/handover_rl/environment.py), [learning](work/handover_rl/lab.py), [familiar](work/handover_rl/results/cost2_same.csv) and reworded file in §3. |
| Qwen and receipts | [Generator](work/handover_rl/transfer/data.py), [splits](work/handover_rl/transfer/data/), [fitting](work/handover_rl/transfer/train.py), [receipt generator](work/handover_rl/transfer/bonus.py), [freeze](work/handover_rl/transfer/results/frozen.json), [decisions](work/handover_rl/transfer/results/decisions.csv). Filter task and split, cross-tab truth against each model. Group shifts by [GP templates](work/handover_rl/transfer/gp.py) and lab bonus cases by the eight pickup phrases. For overlap compare gp_test against gp_train, then add gp_dev. Replace every digit run by #, then sort clauses split on full stops for the order-insensitive comparison. |
| Reward and overnight | [Optimisation](work/handover_rl/phase2/rl.py), [extension](work/handover_rl/overnight/extend.py), [metrics](work/handover_rl/overnight/results/metrics.csv), [routing](work/handover_rl/overnight/routing.py), [discovery](work/handover_rl/overnight/discovery.py). |
| Tiny and matched models | [Training](work/handover_rl/desk/three/core/train.py), [weights](work/handover_rl/desk/three/core/weights.json), [test cases](work/handover_rl/desk/three/evaluation-sets.json), [tiny](work/handover_rl/desk/three/small.json), [Qwen](work/handover_rl/desk/three/qwen-run.json). Join predictions to the test cases by array position before pairing fresh and rewritten rows by domain, seed and ID. Inspect [invoice logic](work/handover_rl/desk/three/sets/sets.js) for mismatches with unknown payment status. |
| Optics | [Protocol](work/handover_rl/heldout/protocol.json), [observations](work/handover_rl/heldout/observations.json), [key](work/handover_rl/heldout/key.json), [locked predictions](work/handover_rl/heldout/first_predictions.json), [later comparison](work/handover_rl/desk/three/gp-optics.json). Join by observation ID. |
| Pharmacy, split work and free text | [Forecast](work/handover_rl/desk/acquisition/demand/README.md), [missing-field traces](work/handover_rl/desk/acquisition/demand/ablation/traces.csv), [relay rows](dataset/relay_actions.csv), [single tasks](work/handover_rl/desk/evidence/decisions.csv), [paired tasks](work/handover_rl/desk/evidence/bundle_decisions.csv). |
| Escalation | [Frozen routes](work/handover_rl/desk/switching/routes.json), [decisions](work/handover_rl/desk/switching/decisions.csv), [summary](work/handover_rl/desk/switching/summary.csv). Use GP action columns before the proof check. |
| Full paths and prices | [Protocol](work/handover_rl/desk/sequence/protocol.md), [scorer](work/handover_rl/desk/sequence/workflow_seq.py), [raw replies](work/handover_rl/desk/sequence/observed/), [trials](work/handover_rl/desk/sequence/trials.csv), [usage](work/handover_rl/desk/sequence/usage.csv), [cost study](work/handover_rl/desk/sequence/cost_study/Plan.md), [paths](work/handover_rl/desk/sequence/cost_study/paths.csv), [calls](work/handover_rl/desk/sequence/cost_study/calls.csv), [totals](work/handover_rl/desk/sequence/cost_study/totals.csv). Deduplicate the two reused solo controls. See [summary](work/handover_rl/desk/sequence/stats.csv), [GP 102](work/handover_rl/desk/sequence/practice.json), [pharmacy](work/handover_rl/desk/sequence/pharmacy.py) and [invalid codes](work/handover_rl/desk/sequence/cost_study/sweep/science-luna56-3-draft.json). |
| Peer effect | [Stage decisions](work/handover_rl/desk/sequence/stage-decisions.csv), [matched controls](work/handover_rl/desk/sequence/controls.csv), [prompt hashes](work/handover_rl/desk/sequence/review-prompts.csv), [reconstruction](work/handover_rl/desk/sequence/frontier.py). Count peer-only wins minus self-only wins, matched by workflow, ticket and step. |
| Long simulation | [Worker](work/handover_rl/desk/sequence/meeting/local_worker.js) and §3 reference. GP, familiar wording, seed 1454760028, 50% missing at opening, no review, 1,000 batches × 12 paths × 32 decisions. Use batch means for Monte Carlo uncertainty. |

**Offline check.** From the repository root, `make sequence-check` checks the core study and website. `make test` checks the wider project and rebuilds derived assets. Use a clean working copy with Python and Node as described in the [setup notes](README.md) and [model inventory](audit/README.md). Neither command requires paid calls. Replay uses saved answers. Browser reproduction runs frozen tiny weights locally. Fresh provider calls or retraining can differ, require separate access and are unnecessary to inspect the results.

## 11. Suggested next research steps (proposals)

- **First commercial pilot.** Start with one authorised university invoice queue where ledger entries can independently confirm outcomes. Agree unacceptable outcomes with finance. Compare the current process, a rule and a specialist in parallel on unseen records. Keep payment authority with staff and log which evidence reviewers actually check. Count duplicate releases, missed invoices, minutes on both sides, delays and total cost per correct case. Stop on a serious false clearance.
- **Transfer and collaboration.** Hold out a second organisation. Vary vocabulary and identifier matching separately. Use fresh difficult cases, freeze initial drafts and compare a solo retry, self-review and peer review with matched budgets and independent full trajectories.
- **Sovereign AI.** In an NHS-controlled environment, compare a local model with current GP and pharmacy confirmation procedures. Test reviewers with and without suggestions, log evidence checks and stop on one serious false closure. No approval, funding or deployment is claimed.

