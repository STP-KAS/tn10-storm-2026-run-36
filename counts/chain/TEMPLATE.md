> **Experimental. We are just trying this.** [Disclaimer](../../DISCLAIMER.md) · Kaspa Testnet-10 only. tKAS has no value. Counts only.

# Template, pre-run 36

The desk probe, every 20 s, on our own desk node. A cell is the median of that minute's samples. Template storage mass is the mass the template's transactions carry. "Under 400k" is how many of those samples had template storage mass under 400,000. The lane log is a different clock: its pending count is the lane's own in-flight count at the minute line.

The lane was off in BASE (15:57–15:59Z) and RETURN (16:06–16:08Z), and on in HOLD (16:00–16:05Z) at ready cap 8, thirty chains available, rate 460.

| Minute (UTC) | Step | Samples | Mempool | Ready count | Ready mass, blocks of 500k | Template txs | Template storage mass | Samples under 400k | Fee estimate priority / normal / low | Our heavy in mempool | Lane pending | Lane submit-OK |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|---:|
| 2026-11-14T15:57 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T15:58 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T15:59 | BASE | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:00 | HOLD | 3 | 3 | 3 | 1.07 | 2 | 266,683 | 3 of 3 | 117.57 / 112.23 / 103.65 | 2 | 8 | 240 |
| 2026-11-14T16:01 | HOLD | 3 | 4 | 4 | 2.13 | 1 | 266,706 | 3 of 3 | 152.94 / 132.05 / 108.03 | 4 | 8 | 236 |
| 2026-11-14T16:02 | HOLD | 3 | 1 | 1 | 0.53 | 1 | 266,880 | 3 of 3 | 100 / 100 / 100 | 1 | 8 | 233 |
| 2026-11-14T16:03 | HOLD | 3 | 8 | 8 | 2.67 | 3 | 269,476 | 2 of 3 | 177.67 / 142.71 / 109.82 | 5 | 8 | 239 |
| 2026-11-14T16:04 | HOLD | 2 | 6 | 6 | 2.68 | 2 | 269,709 | 2 of 2 | 184.33 / 145.21 / 110.19 | 5 | 8 | 235 |
| 2026-11-14T16:05 | HOLD | 3 | 4 | 4 | 2.14 | 1 | 266,810 | 3 of 3 | 178.32 / 142.96 / 109.86 | 4 | 8 | 238 |
| 2026-11-14T16:06 | RETURN | 3 | 0 | 1 | 0.01 | 1 | 687 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:07 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |
| 2026-11-14T16:08 | RETURN | 3 | 0 | 0 | 0 | 0 | 0 | 3 of 3 | 100 / 100 / 100 | 0 | 0 | 0 |

Across the 17 HOLD samples, template storage mass runs from 0 to 407,003. Sixteen are under 400,000. The one at or above is 407,003, three transactions, at 16:03:17Z, with mempool size 8 and ready mass 3.21 blocks. Three HOLD samples read an empty mempool and an empty template: 16:01:14Z, 16:02:16Z and 16:05:20Z.

Ready mass in those 17 samples runs from 0 to 3.45 blocks. The lane's own minute lines say 8 pending through 16:05. Both numbers are in the logs.

The lane's end line at 16:09:00Z: 1,421 submit-OK, 0 rejects, 0 lost, fees 1,744.87 tKAS, parked 53.29 tKAS, pending 0. Node rate on the lane's own entries was 460, and 459.99–460 in the last HOLD minute. Storage mass did not drift. The second lane submitted 0.
