# Reproducing the regression lab

This lab uses Perfgate's implemented historical stored-baseline design. The
reference and candidate are captured separately and compared as independent
samples. This procedure does not establish causality or remove host and time
confounding.

## Pinned implementation

- Ruby: 3.3.4
- Rails: the version resolved by `Gemfile.lock`
- PostgreSQL: 17 in GitHub Actions
- Perfgate: 0.1.0 at `405dfb42265d96890302d7a719f384c050983ec5`
- Calibration reference application: `538221f853c5f0b2ae36be14bcaf576947b457f9`
- Perfgate configuration: `perfgate.yml`

The Gemfile and lockfile resolve the audited Perfgate revision. A local Bundler
override is acceptable for development only when the checkout is at that exact
revision.

## Deterministic workload contract

Every observation resets PostgreSQL and recreates 10 users, 500 microposts, and
2,500 comments with seed `12345` and fixed timestamps. The first micropost has
200 comments. Fixture setup and assertions are outside `Perfgate.measure`; only
the request or job body is measured. Database and operating-system caches are
not explicitly flushed.

## Functional verification

Run this on `main` and on every candidate branch before collecting evidence:

```bash
DB_HOST=127.0.0.1 PGGSSENCMODE=disable bundle exec rails db:prepare
DB_HOST=127.0.0.1 PGGSSENCMODE=disable bundle exec rspec
```

The response-semantics checks live in the request, model, and job specs. The
performance workload examples also keep their assertions outside the measured
boundary.

## Capture and compare

Use separate output directories and retain the complete evidence bundles:

```bash
git checkout main
DB_HOST=127.0.0.1 PGGSSENCMODE=disable \
  bundle exec perfgate run --output .perfgate/reference

git checkout regression/microposts-index-n-plus-one
DB_HOST=127.0.0.1 PGGSSENCMODE=disable \
  bundle exec perfgate run \
    --output .perfgate/candidate \
    --compare .perfgate/reference \
    --format markdown
```

Repeat the candidate command with
`regression/digest-job-allocation-growth` for the representative allocation
regression. The same procedure applies to the other six fixed injections and
the two controls. Do not reuse a reference after changing the dataset,
dependencies, schema, workload definitions, metric configuration, or strict
fingerprint fields.

The CI workflow performs the same sequence across default-branch and pull-request
runs. It downloads the latest successful `main` artifact, compares the candidate,
publishes `summary.md`, validates the bundle, and uploads a fresh reference on
`main`. A missing or incompatible baseline is reported explicitly rather than
treated as a successful comparison.

## Interpretation

Perfgate defaults to advisory policy. Keep it advisory until repeated A/A,
fixed-injection, environment-perturbation, and held-out validation support the
specific workload, runner, thresholds, and reference design. Evidence FAIL and
the CI policy result are distinct; report both.

Record exact revisions, artifact checksums, sample counts, exclusions, worker
identities, and execution dates. Never replace raw bundles with only a summary.
