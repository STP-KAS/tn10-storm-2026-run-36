> **Experimental. We are just trying this.** [Disclaimer](../DISCLAIMER.md) · This page does not start a machine. Pre-run 36. Not Wednesday. Not Tuesday. Not pre-run 1 to 35.

# Targets

Pre-run 35 scored the fee-200 payment ladder. The next single knob is the ready cap. This run is ready cap 8. Ready cap 16, then 32, then the 2,000 cap guard, are later runs, one knob each.

**Question.** On our desk node, with thirty of our heavy chains available and the rate held, what does a ready cap of 8 do to the template and the fee estimate, against a no-lane baseline in the same run?

**Target.** The lane runs only in the middle step and is at zero at the end. A table, written after the tail from this run's own files, shows template storage mass, template transaction count, ready mass, and the fee estimate, for the baseline minutes, the ready-cap-8 minutes, and the return minutes. **Met means the table exists and the lane is at zero, not that a particular theory won.**

## Why the twelve families are not in this run

At 2026-11-14T15:49:57Z the funding key's usable balance (coins over 3 tKAS, above that line) was 17,905 tKAS. The family keys were at 20 tKAS each, so there was no excess to move back. A family window aborts under 18,000 tKAS. This run does not start the families, the mint line, or the guest. That is our funding, not a reading of those lines. The two keys this series leaves unused stay unused. The lane spends the payment pile, on the desk node only.

## The one change, written before the arm

**Ready cap 8.** Our heavy lane (the same shape as pre-run 23: one input, two outputs, storage mass about 266,666, submitted only to the desk's private node). Thirty chains are available. At most 8 of them hold a transaction in the mempool. The rate is 460 sompi per gram, held. No second lane. No climb toward 1,405 or 2,000. The fee cap for this run is 3,000 tKAS.

**While it runs it slows other users' low-fee transactions on our node. We say so here, in public.**

| Order | Step | Lane | Length |
|---:|---|---|---:|
| 1 | BASE | off (N=0, ready cap 0) | 3 whole minutes |
| 2 | HOLD | N=30, ready cap 8, rate 460 | 6 whole minutes |
| 3 | RETURN | off | 3 whole minutes |

The desk node is not restarted. One counter: the desk. The Mini is not reachable. No payment flood. No heavy submit to a public node.

Disk line: abort if the desk is under 150 GB free.
