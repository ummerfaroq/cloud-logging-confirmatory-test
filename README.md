# Minimum logging to prove a cloud attack: code, fixed test plans and results

Code and results for the paper *Minimum Logging to Prove a Cloud Attack: Provable Evidence Versus Storage Cost*. The question: how much of a cloud audit log can be left out while the seven facts of an attack (what, who, where from, when, target, outcome, sign-in) can still be proven?

The notebooks download the public data from its authors. No logs are stored here as data files. The saved notebook output shows small extracts.

## Main study

| File | Content | In the paper |
|---|---|---|
| `main-study/main-experiment.ipynb` | Evidence, filters, deletion, cheapest policies, unseen attacks, robustness. With output | Tables 5, 6, 8 to 11 and 18; Figures 1 and 4 to 8 |
| `main-study/extra-experiments.ipynb` | Language models as readers and labelers, an attacker who knows the policy, cost, simpler rules. With output | Tables 12, 14, 15 and 17; Figure 9; cost in Section 5.14 |
| `main-study/cases.csv` | The 171 attack cases | Section 4.1 |

The rows of Table 17 that involve the second human labeler come from a separate labeling sheet, which is not in this repository.

## First fixed test (plan public on 27 December 2026, before the run)

The reads-only drop-list on two new AWS datasets. Target: keep 95% of the provable facts.

| Data | Facts kept | Target met |
|---|---|---|
| Ariel (10 laboratory attacks) | 100% | yes |
| ThreatDefence (1 real intrusion, 22 episodes) | 88% | **no** |

**Decision: partly confirmed.** On ThreatDefence, dropping the same number of records at random did no worse than the policy.

Files: `confirmatory-test-plan.pdf` (plan), `confirmatory-test.ipynb` (code as published before the run), `results/first-test-results.ipynb` (the same code with output). Paper: Table 13.

## Second fixed test (plan public on 28 December 2026, before the run)

A repaired drop-list, frozen before the attack and storing the first record of each kind, on flaws.cloud, BOTS v3, OTRF and flaws2.cloud.

| Hypothesis | Result | Decision |
|---|---|---|
| H1 Safe | 99.67% of the facts kept in 4,928 cases (95% interval 99.61 to 99.73) | passed |
| H2 Better than chance | random dropping kept 99.64% | undecided |
| H3 Useful | stores 78.8% of ordinary records on average (flaws.cloud 98.7%, BOTS v3 58.9%; limit 80%) | passed |

**Decision: not supported**, because the plan requires all three to pass.

Files: `second-test-plan.pdf` (plan), `data-check.ipynb` (counts made before the plan was fixed), `second-test.ipynb` (code as published before the run), `results/second-test-results.ipynb` (the same code with output). Paper: Table 16.

## How to run

All notebooks were run on Kaggle with Python 3.13, pandas 2.3 and SciPy 1.16, with Internet on. Only the language models in `extra-experiments.ipynb` need a GPU; set `USE_GPU_PARTS = False` to skip them. The storage check on flaws.cloud in the main notebook uses the [Kaggle copy of the log](https://www.kaggle.com/datasets/nobukim/aws-cloudtrails-dataset-from-flaws-cloud), which must be added as input. The versions of the other data sources are fixed in the code.
