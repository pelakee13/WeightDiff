# WeightDiff

**2026 Bittensor Global Hackathon · Checkpoint 1 · Developer Tools & Infrastructure**

WeightDiff shows subnet developers how a proposed scoring rule would have changed historical miner scores, down to the jobs responsible for the difference.

## Proposed solution

Before deploying a validator rule change, a maintainer can replay the same report under both policies. The comparison shows each miner's change in cumulative weight, the resulting validator vector, and the jobs that explain the change. This gives a reviewer concrete evidence to discuss in the pull request where the scoring rule changes.

## Technical architecture

The Python prototype reads a public hourly report and checks its SHA-256 against the expected digest. CADmind's reference tool verifies the baseline against the published values. WeightDiff then uses the upstream scoring module to evaluate both rules on the same jobs and time window. Its JSON output separates per-job scores, dated contributions to seven-day weights, and the final vector. The replay runs locally after setup and makes no changes to network weights.

## Bittensor integration and feasibility

Our first adapter targets CADmind Einstein on Bittensor mainnet, subnet 42. The reference implementation is pinned to [CADmind commit 51212aa](https://github.com/cadmindai/cadmind-einstein/tree/51212aa3c4d18f2ad86995ea56ba9393cde2ea3d). The experiment uses the [public report for hour 498922](https://validator.cadmind.ai/v1/reports/hour-498922.json), dated December 1, 2026 at 10:00 UTC. Its SHA-256 is `68db49e73629d707e75e2d3bf8c2dfc2a364e94d414e8702eed1d082e0a3799d`.

We changed the score for delivery without a client reaction from 0.5 to 0.25. Across 395 job rows, 358 final task scores changed. Across six miners, total seven-day weight declined from 200.25 to 111.25. All six retained their ranking.

Why did the total fall by 89 instead of 89.5? Two jobs were delivered before the window and downloaded inside it. Under the proposed rule, each in-window download contributes +0.75 instead of +0.5. Those two additional quarter-points explain the entire difference. A regression test covers both jobs. The replay also exposes normalization effects: UID 290's cumulative weight stayed at 0.25 while its final vector entry rose from 62 to 110. These quantities describe the validator's scoring and weighting, not realized miner earnings.

## Initial roadmap

1. **Completed:** replay one real CADmind report, reproduce the baseline, compare one proposed rule, and test the late-download case.
2. **Next milestone:** accept a report range and a configurable rule change through one command. Export a per-miner comparison that links every difference to its source jobs.
3. **Developer trial:** ask subnet maintainers to use the tool on an actual scoring change. Measure whether they can reproduce and explain a weight difference from a fresh checkout.
4. **Expansion:** support a second scoring change, add a click-through comparison view, and evaluate a second subnet adapter once comparable historical inputs are available.
