> **Experimental only. Not a product.**
>
> Do not use wallet integrations on this GitHub. STP remains a clown. [DISCLAIMER.md](DISCLAIMER.md)

> **Experimental. We are just trying this.** [Disclaimer](DISCLAIMER.md) · Kaspa Testnet-10 only; tKAS has no value.
>
> **This is a pre-run. Pre-run 36.** It is not the Wednesday run. It is not the Tuesday run. It is not pre-run 1 to 35, and it does not edit their repos. A read does not start a runner.

# tn10-storm-2026-11-11-prerun-36

**Pre-run 36: one heavy lane of ours, ready cap 8, on the desk node, with the lane off at both ends.** The neuron stays [tn10-storm-2026-11-11](https://github.com/STP-KAS/tn10-storm-2026-11-11). This repo does not edit that repo.

> **Our own testing.** This is our own Kaspa Testnet-10 testing, run on our own machines and nodes. What these pages report is what we observed in this run; it is not a claim of how TN10 or Kaspa behave in general.

| Field | Value |
|---|---|
| Target | A table of the desk template and the desk fee estimate with our lane off, then at ready cap 8, then off again. The lane returns to zero |
| The change | One knob: the ready cap, set at 8. Thirty chains are available. The rate stays 460 sompi per gram. No payment ladder. No second lane. No fee climb |
| Met or not met | **met** on the table and on the lane returning to zero. BASE 15:57–15:59Z was an empty template and a fee estimate of 100 / 100 / 100. HOLD 16:00–16:05Z: the lane log shows 8 pending and 233–240 submit-OK a minute, node rate 460. The probe's 17 samples in those minutes have template storage mass from 0 to 407,003; 16 are under 400,000, and the medians are about 266,700–269,700 (one heavy transaction). RETURN 16:06–16:08Z is empty again, and the lane's pending is 0 from 16:06. Fees 1,744.87 tKAS, 0 rejects |
| Retry count | 0. The next attempt is a new repo. This one is not resumed |
| Core tags | — |
| Status | done. Closed from the lane log and the probe |

Plan, lock, and the prediction are in [plan/PLAN.md](plan/PLAN.md), [locks/LOCKED.md](locks/LOCKED.md), and [plan/PREDICTIONS.md](plan/PREDICTIONS.md). Written before any submit.

While the lane is on, it slows other users' low-fee transactions on our node. We say so here.

---

> **Standard disclaimer.** This GitHub, not the topic above.
>
> Intentions are good; thought process is questionable. STP remains delusional. Si vis pacem, para bellum.
>
> Intern at https://sixpack.wtf/  
> X: https://x.com/StppStp · GitHub: https://github.com/STP-KAS
