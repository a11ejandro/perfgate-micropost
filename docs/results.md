# Measured calibration results

These are existing measurements, not estimates produced while adding this
documentation. They come from the immutable local archive
`perfgate-micropost-calibration-v1.tar.gz` with SHA-256
`9fe7b797ba95075a740e71691b7e0dcd26b0f4bfcef867cd11fa468f4101c1f4`.
The archive records plan digest
`sha256:1947cef44863cf1b32da5112df00ca0552ac1754061ab19d113e15a12998ccb9`.

## Scope

- Study stage: descriptive calibration
- Reference design: historical stored baseline
- Reference application revision: `538221f853c5f0b2ae36be14bcaf576947b457f9`
- Perfgate revision: `405dfb42265d96890302d7a719f384c050983ec5`
- Completed comparisons: 126/126
- Captured arms: 252
- Execution dates: 3 UTC dates
- Distinct hosted-worker identities: 252
- Median complete-comparison time: 42.68 seconds
- Total captured comparison time: 5,350.27 seconds

## Negative control

Thirty A/A comparisons used the identical application revision in both arms.
Across 600 workload-metric decisions there were 598 PASS, 2 INCONCLUSIVE, 0
WARN, and 0 FAIL decisions. At the overall comparison level, compatibility
reservations yielded 28 WARN and isolated duration results yielded 2
INCONCLUSIVE; there were 0 evidence-level FAIL outcomes. The observed false-FAIL
proportion was 0/30, with a two-sided 95% Wilson upper bound of approximately
11.4%.

The `control/performance-neutral-refactor` branch was added after this frozen
calibration and is not represented in the repeated results above.

## Fixed injections

Each fixed regression was repeated 12 times. All 96 comparisons produced
evidence-level FAIL:

| Condition | Primary signal | Evidence FAIL |
|---|---|---:|
| `microposts-index-n-plus-one` | SQL count | 12/12 |
| `micropost-show-comment-authors-n-plus-one` | SQL count | 12/12 |
| `microposts-index-comment-count-query` | SQL count | 12/12 |
| `micropost-search-unindexed-pattern` | Allocations | 12/12 |
| `comment-create-recount` | SQL count/write cost | 12/12 |
| `digest-job-n-plus-one` | SQL count | 12/12 |
| `digest-job-allocation-growth` | Allocations | 12/12 |
| `micropost-show-unbounded-comments` | Allocations | 12/12 |

For every 12/12 condition, the two-sided 95% Wilson interval was approximately
0.758 to 1.000. These are detection proportions for eight fixed source changes
with unknown, non-randomized true effects. They are not formal power estimates.

Two of 63 preassigned rerun pairs reversed between WARN and INCONCLUSIVE.

## Limits

This is one application, corpus, environment class, Perfgate revision, and
historical-baseline design. It does not establish causal attribution,
application-level interval coverage, same-worker or paired behavior,
cross-application generality, operational benefit, or fitness for direct merge
blocking. The completed evidence supports continued advisory evaluation.

## Local implementation verification

On 2026-12-05, one local comparison per representative condition was run with
Ruby 3.3.4, the pinned Perfgate revision, and the project's PostgreSQL 17 Docker
service. All arms used eight observations per workload. These checks verify the
implementation; they are not added to the frozen calibration and do not support
rate estimates.

| Candidate | Intended metric | Baseline | Candidate | Evidence | Policy |
|---|---|---:|---:|---|---|
| `regression/microposts-index-n-plus-one` | `microposts.index` SQL count | 3 | 11 | FAIL | WARN (advisory) |
| `regression/digest-job-allocation-growth` | digest allocations | 2,142 | 3,092 (+44.4%) | FAIL | WARN (advisory) |
| `control/identical-code` | all 20 workload-metric decisions | all PASS | all PASS | WARN (compatibility reservation) | WARN |
| `control/performance-neutral-refactor` | all 20 workload-metric decisions | all PASS | all PASS | WARN (compatibility reservation) | WARN |

For the allocation regression, digest SQL count remained 2 in both arms. For
both controls, every metric decision was PASS; the overall WARN came only from
missing informational `cpu_model` and `memory_bytes` fingerprint values. The
reference run ID was `df859849-5d53-49c2-90ae-21153c1b415a`.
