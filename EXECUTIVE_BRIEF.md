# Theory One Labs | A live pilot for invoice exceptions

**Pilot priority · 29 December 2026**

Start with live operational data. Find one paying university finance partner and follow disputed invoices from receipt to settlement. Staff keep payment authority. Defer archive and hardware purchases.

**First action** — Ask for two invoices that looked the same but required different decisions. A matching amount can hide an earlier payment. Reconstruct the ledger as staff saw it. Check who intervened, what changed and when. If the decisive fact is missing, pause and assign an owner.

**Test of coverage** — Have an independent reviewer replay unseen cases from the captured evidence alone. Track conflicting decisions, missing sources and unrecorded corrections. A clean sample cannot prove completeness.

## What the work established

I built synthetic GP handover, invoice and replication tasks. I trained three Qwen adapters, then three small transformers.

1. **Define who finishes the job.** In the first 240-job exercise, unaided completions fell from 180 to 40 after rewriting. A simulated colleague finished another 180. In jobs 11 and 17, only a register check distinguished acceptance from refusal. Counting those as automated would hide the work transferred to staff.
2. **Challenge familiar results.** With facts fixed, the GP adapter fell from 192 to 64 correct decisions out of 192. After masking digits, 116 familiar inputs matched training text. Test unseen language.
3. **Verify identity independently.** On a separate, withheld laboratory task, the GP adapter approved 121 of 288 ineligible records. Removing a courier sentence reduced that to 82, yet approvals of mismatched IDs rose from 40 to 43 out of 48. Better averages concealed a serious failure.
4. **Trace consequences.** The later benchmark added discharge pharmacy. Each system selected a record, checked for a reason to stop and, where necessary, verified a source. In case 403, the first model picked a cancelled prescription. The next stopped before checking stock.
5. **Compare the whole route.** Four solo models and three teams out of 16 systems scored 48/48. Terra 6.1 was cheapest among them at an estimated USD 0.02399 for the batch. Seventeen correct outcomes were referrals. Staff resolution and production costs remain unknown.

One peer correction also appeared in a solo run. A team advantage remains unproven.

## What a live pilot would justify spending

**Start with B.** Keep C available if the pilot exposes a specific gap. Live versus historical data remains untested. A includes licensed assets from discontinued firms. Revenue probabilities and acquisition prices are unknown.

| Decision criterion | A · Buy history first | B · Find a paying partner | C · Partner, then targeted history |
|---|---|---|---|
| Time to useful evidence | After rights and cleaning | Once staff grant access | Pilot first, transfer later |
| Chance of revenue | No buyer test | Direct test of payment | Test payment before buying data |
| Cost of usable evidence | Unknown yield per record | Engineer and staff time | Pilot plus targeted sample |
| Hidden interventions | May be absent from logs | Observe staff corrections | Use observed gaps to screen data |
| Error propagation | Needs linked events | Follow cases to closure | Compare live and past failures |
| Generalisation | Breadth depends on sources | One organisation | Test a second source |
| Ownership and reuse | Negotiate licence scope | Agree partner permissions | Secure both sets of rights |
| Lasting advantage | Rare, reusable histories | Workflow expertise | Reusable tests if rights allow |
| Downside | Stranded purchase | Bespoke service costs | Two integration efforts |
| Reversibility | Low after purchase | Stop at pilot boundary | Release funds in stages |

**Illustrative USD 100,000 limit** — 15,000 discovery, 25,000 pilot, 20,000 conditional sample validation and 40,000 reserve. Keep the last 60,000 uncommitted.

## Who does what next

- **Commercial lead** — Agree a fee and permission to observe. Stop if no buyer will pay.
- **Finance owner** — Compare staff, rules and a specialist on the same unseen invoices. Specify unacceptable errors in advance. Halt on the first serious false clearance.
- **Engineering lead** — Link decision-time evidence, interventions and reversals to the final ledger. Measure minutes, delay, rework and total cost per correctly resolved invoice. Check review quality against independent evidence.
- **Investment lead** — Reconsider A only for a proven buyer need and a cheaper, reusable source. Check dates, missing failures and rights.

All measured examples are synthetic. Follow the [seven findings](https://retinapeg.github.io/workflow-lab-demo/#timeline-1), [choose “Trace pharmacy case 403” under Whole workflows](https://retinapeg.github.io/workflow-lab-demo/#timeline-9) or [compare saved results](https://retinapeg.github.io/workflow-lab-demo/#compare).
