# Executive brief | What does reliable automation cost?

**For founders and senior decision-makers · 29 December 2026**

**Decision requested.** Seek a paying university finance partner for a limited invoice pilot. Keep all payment decisions with staff. Fund further work only if it improves on existing duplicate checks after counting staff time, errors and rework.

**Why invoices?** Finance can check decisions against later payments, reversals and supplier statements. On 144 reworded synthetic invoices, the Qwen specialist wrongly cleared 4 of 108 ineligible invoices, including 3 already paid. It withheld approval on 16 of 36 valid invoices.

**What should it beat?** On 24 separate invoices, Qwen got 10 right and referred 16 to staff when only six required it. A rule with clean fields got 24 right. Anthropic’s Haiku got 24 in four batches of six and 21 in one batch. None had to retrieve a real payment record. The cost of obtaining reliable evidence could change the ranking.

## What I tested and learned

I built synthetic tests for NHS follow-up, university invoices and scientific replication. I trained three specialist adapters on Alibaba’s 0.5-billion-parameter Qwen2.5 and three small transformers from scratch. I added discharge pharmacy to test how errors spread.

1. **Count the work transferred.** Rewording 240 handovers cut unaided completions from 180 to 40. A simulated colleague resolved 60 cases before the rewrite and 180 after it. Only 40 of the final 220 completions were autonomous.
2. **Test unfamiliar language.** With the facts held constant, the GP specialist fell from 192 to 64 correct out of 192, then from 127 to 106 out of 144 in a separate test. After masking digits, 116 familiar inputs in the first test matched training text.
3. **Check identifiers directly.** Removing a line such as “Courier collected the parcel.” cut false approvals from 121 to 82 of 288 ineligible lab records. Wrong-ID approvals remained high at 40 then 43 of 48. Four appeared and one disappeared.
4. **Follow the first error.** Unadapted Qwen always picked the first option. In pharmacy case 403 it chose a cancelled prescription. Haiku stopped before checking stock. The high-impact order needed two packs and all three were reserved, requiring urgent review.
5. **Price the whole workflow.** Of 16 systems, four solo models and three teams scored 48/48. OpenAI’s Terra 6.1 had the lowest estimated token cost among those seven at USD 0.02399 for all 48. Nine referrals were model choices and software forced eight more. Final resolution was unmeasured.

Astra corrected one decision with Fable’s input. A separate solo attempt also succeeded. This leaves the value of collaboration and any production savings open.

## How to allocate a hypothetical USD 100,000

**Planning judgement.** Start with B to test willingness to pay and observe exceptions. Consider C for specific gaps. A could include records from discontinued firms. The studies did not compare live and historical data.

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

**Illustrative limits in USD** — 15,000 discovery, 25,000 pilot, 20,000 conditional sample validation and 40,000 reserve. Keep 60,000 uncommitted.

## Who acts next

- **Commercial lead** — Agree a fee and access. Stop if no buyer will pay.
- **Finance owner** — Compare existing controls, a rule, Qwen and an authorised hosted model on the same unseen invoices. Review each error. Any serious false clearance blocks progression beyond shadow testing.
- **Engineering lead** — Reconstruct what staff knew at decision time. Measure cost per correctly resolved invoice through settlement.

[Findings](https://retinapeg.github.io/workflow-lab-demo/#timeline-1) · [Trace case 403](https://retinapeg.github.io/workflow-lab-demo/#timeline-9) · [Compare recorded results](https://retinapeg.github.io/workflow-lab-demo/#compare)
