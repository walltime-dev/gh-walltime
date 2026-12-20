# Which GitHub Actions workflows and accounts use the most runner minutes?

If coding agents are pushing more often, check where the runner time goes before changing CI. [Walltime](https://walltime.dev) uses your existing GitHub CLI login to show recent workflow totals, original GitHub accounts, slow Rust steps and possible double runs. You need Actions read access. The local report requires no admin access, GitHub App, signup or workflow change.

## Try it on a public Rust repository

With [GitHub CLI](https://cli.github.com/) signed in and the [verified Walltime binary](https://walltime.dev/docs/quick#download-the-cli) on your path, run

```sh
walltime start --repo rust-lang/cargo
```

From your own GitHub checkout, use `walltime start`. The command reads Actions metadata and prints a summary without downloading source, starting builds or sending a report to Walltime. To keep an HTML copy outside your checkout, use a new private directory.

```sh
report_dir=$(mktemp -d) && walltime start --output "$report_dir/report.html"
```

Keep the file private. It contains repository names, account names and GitHub links.

## What the report caught on rust-lang/cargo

On December 20, 2026, eight runs of one workflow used **99.6% of the measured runner time** in a sample of 20 completed runs. Jobs ran in parallel. The runs started between 05:10 and 18:08 UTC.

| Workflow | Runs | Timed jobs | Runner time |
| --- | ---: | ---: | ---: |
| [CI](https://github.com/rust-lang/cargo/actions/runs/50661023604) | 8 | 232 | 26h 31m 10s |
| Security audit | 3 | 6 | 4m 46s |
| Crabwatch | 8 | 8 | 1m 27s |
| Contrib Deploy | 1 | 2 | 17s |
| **Total** | **20** | **248** | **26h 37m 40s** |

The first step worth opening was [a Windows nightly test step](https://github.com/rust-lang/cargo/actions/runs/50661023604/job/156323595267#step:21:1). It ran for **21m 28s**. Two other sampled Windows test steps took [21m 15s](https://github.com/rust-lang/cargo/actions/runs/50656228637/job/156308643305#step:21:1) and [20m 26s](https://github.com/rust-lang/cargo/actions/runs/50655843621/job/156307474004#step:21:1). Before changing the test matrix, separate compilation from test execution. Compare [Cargo timings](https://doc.rust-lang.org/cargo/reference/timings.html) under similar runner, toolchain, flags and cache conditions to identify a crate regression.

This is a dated snapshot of public Actions data. Rerunning the command samples newer runs. The project has no implied affiliation with Walltime.

## Did the coding agent run CI twice?

Check candidate pairs with the same workflow and head SHA, one triggered by `push` and one by `pull_request`. Follow both links and compare tested refs, jobs, matrix and required checks. A [PR can test a merge commit](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#pull_request). Keep checks that provide different coverage.

The report covers up to 20 completed runs and 100 jobs per latest attempt. It excludes skipped jobs and unusable timestamps. Earlier attempts need a separate [retry analysis](https://docs.github.com/en/rest/actions/workflow-jobs#list-jobs-for-a-workflow-run). A single sample cannot establish a trend.

## Did the coding agent raise my bill?

The original actor groups runs by GitHub account. In this sample the merge queue bot accounted for 122 seconds. A bot name alone cannot identify an AI agent. Agents using your login appear under your name. Compare equivalent periods before and after adoption, reconcile retries and rates, and check [GitHub billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) for charges.

For a guided local investigation, see the [GitHub Actions cost audit skill](skills/github-actions-cost-audit/SKILL.md). For ongoing [account and workflow tracking](https://walltime.dev/docs/spend), an admin can [connect a selected repository](https://walltime.dev/setup). Hosted Walltime is free for open source. Your CI provider's charges still apply.
