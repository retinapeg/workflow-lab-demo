# Theory One Labs | How to test the cost of reliable automation

**Executive brief · 29 December 2026**

**Recommendation.** Find a paying university finance partner and observe one invoice queue. Keep payment authority with staff. Measure what it costs to resolve an invoice, including checks, delays and corrections.

**Why start there?** On reworded synthetic invoices, the tiny model approved all 72 cases where the amount matched but payment history was unknown. The Qwen specialist approved none of those 72 but wrongly approved four other invoices in the same test. Neither had to find the payment in a real ledger. Ask finance to show how staff resolve that uncertainty.

## What I tested and learned

I built synthetic tests for NHS follow-up, university invoices and scientific replication. I trained three specialist adapters on Qwen, then three small transformers from scratch. Later I added discharge pharmacy to test how one decision affects the next.

1. **Check who finished the work.** Rewording 240 handovers reduced unaided completions from 180 to 40. A simulated colleague resolved another 180. Crediting all 220 to automation would hide the workload passed to staff.
2. **Test unfamiliar language.** With the facts unchanged, the GP specialist fell from 192 to 64 correct decisions out of 192. After masking digits, 116 familiar inputs matched training text.
3. **Verify identities separately.** On a withheld laboratory task, the GP specialist approved 121 of 288 ineligible records. Removing a courier sentence reduced this to 82. Yet approvals with mismatched sample IDs rose from 40 to 43 out of 48.
4. **Follow the consequences.** In pharmacy case 403, unadapted Qwen selected a cancelled prescription. Haiku returned it before checking stock. The current order needed two packs. All three were reserved, so the case needed urgent review.
5. **Compare complete workflows.** Of 16 systems tested, four solo models and three teams made every required decision correctly across 48 cases. Terra 6.1 had the lowest estimated token cost among those seven at USD 0.02399 for the batch. Of the 48 cases, 17 required a referral. We did not measure whether staff resolved them.

Astra corrected one decision after seeing Fable’s answer. A separate solo Astra run also got it right. A team advantage and production savings remain unproven.

## How to use a hypothetical USD 100,000

Start with a paying partner (B). Put an engineer alongside staff. Buy targeted history (C) only if the pilot reveals a gap. Buying history first (A) could include licensing records from discontinued firms. The study did not compare live and historical data or estimate revenue probabilities.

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

**Illustrative limits in USD** — 15,000 for discovery, 25,000 for the pilot, 20,000 for conditional sample validation and 40,000 in reserve. Keep 60,000 uncommitted unless evidence justifies spending it.

## Who does what next

- **Commercial lead** — Agree a fee and permission to observe. Stop if no buyer will pay.
- **Finance owner** — Compare staff, rules and a specialist on the same unseen invoices. Define serious errors in advance. Halt at the first serious incorrect clearance.
- **Engineering lead** — Have an independent reviewer reconstruct decisions from time-stamped evidence. Record missing sources, corrections and final outcomes. Measure cost per correctly resolved invoice.
- **Investment lead** — Reconsider buying history first only if a cheaper, reusable sample meets a confirmed buyer need. Check dates, missing failures and rights.

[Walk through the findings](https://retinapeg.github.io/workflow-lab-demo/#timeline-1) · [Select “Trace pharmacy case 403”](https://retinapeg.github.io/workflow-lab-demo/#timeline-9) · [Compare recorded results](https://retinapeg.github.io/workflow-lab-demo/#compare)
