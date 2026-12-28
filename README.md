# Minimum cloud logging: two tests with fixed plans

Fixed test plans and code for a cloud logging policy, the reads-only drop-list, on public AWS CloudTrail data. The notebooks download the data from its authors. No data is stored here.

## First test (plan fixed on 27 December 2026)

**Status: run. The target was met on one dataset and missed on the other.** The target was to keep 95% of the provable facts.

| Data | Provable facts kept | Target met |
|---|---|---|
| Ariel | 100% | yes |
| ThreatDefence | 88% | **no** |

On ThreatDefence, dropping the same number of records at random did no worse than the policy.

| File | Content |
|---|---|
| `confirmatory-test-plan.pdf` | The plan: policy, data, cases, measures, decision rules |
| `confirmatory-test.ipynb` | The code of the test, without results |

## Second test (plan fixed on 28 December 2026)

**Status: plan fixed. The test has not been run yet.** It tests a repaired policy on new logs: flaws.cloud, BOTS v3, OTRF and flaws2.cloud.

| File | Content |
|---|---|
| `second-test-plan.pdf` | The plan, version 1.0. Section 9 lists the changes made after the data check |
| `data-check.ipynb` | Counts records and cases in the new logs. It scores no policy. It was run before the plan was fixed; shown here without output |
| `second-test.ipynb` | The code of the test, without results |

Results will be added in a later commit, whatever they show.
