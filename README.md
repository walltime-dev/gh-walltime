# Which GitHub Actions workflows and accounts use the most runner minutes?

If coding agents are pushing more often, check where the runner time goes before changing CI. [Walltime](https://walltime.dev) uses your existing GitHub CLI login to show recent workflow totals, original GitHub accounts, slow Rust steps and possible double runs. You need Actions read access. The local report requires no admin access, GitHub App, signup or workflow change.

## Run the free audit

For a public repository, [paste its GitHub URL](https://walltime.dev/analyze) or open [live Cargo results](https://walltime.dev/github.com/rust-lang/cargo). This checks up to 12 completed runs in the browser without signing in. The [50 public snapshots](https://walltime.dev/reports) use 20 runs each and include links to the measured jobs.

From your GitHub checkout, with [GitHub CLI](https://cli.github.com/) signed in, run

```sh
gh extension install walltime-dev/gh-walltime
gh walltime start
```

Try a public Rust repository without cloning it.

```sh
gh walltime start --repo rust-lang/cargo
```

[Copy one prompt for your agent](https://walltime.dev/setup) or use the [standalone binary](https://walltime.dev/docs/quick#download-the-cli) as `walltime start`. Both use the same Rust client. The audit reads Actions metadata and prints a summary without downloading source, starting builds or sending a report to Walltime.

To keep an HTML copy, use a new private directory outside your checkout.

```sh
report_dir=$(mktemp -d) && gh walltime start --output "$report_dir/report.html"
```

Keep the file private. It contains repository names, account names and GitHub links.

[Releases](https://github.com/walltime-dev/gh-walltime/releases/latest) support Linux and macOS on x86-64 and ARM64. Verify downloaded assets against `SHA256SUMS` before installation. On Apple silicon, [GitHub CLI re-signs the installed file](https://github.com/cli/cli/blob/v2.103.0/pkg/cmd/extension/manager.go#L359-L363), changing its checksum. Use `gh extension upgrade walltime` to update.

## Use a coding agent

[Copy this instruction](https://walltime.dev/agents) into `AGENTS.md` for Codex or `CLAUDE.md` for Claude Code.

```md
- When investigating CI spend or slow Rust builds, run `gh walltime start` once if installed. Link the top workflow by runner time and compare equivalent builds before reporting a regression. Before a PR retry, verify the commit and run `gh pr checks`. Wait for pending checks, keep passing results and ask before retrying a failed job.
```

Start a new session in your checkout. Ask “Which workflow used the most runner time? Does this PR need a retry? Link the checks and leave CI unchanged.” The audit covers completed runs. For pending checks, compare the checkout with the PR head and inspect the [current checks](https://cli.github.com/manual/gh_pr_checks). Your required checks still apply.

The optional [GitHub Actions cost audit skill](skills/github-actions-cost-audit/SKILL.md) explains what to inspect, how to check a suspected duplicate and when to fall back to GitHub’s API. Review it before adding it to a project.

```sh
npx skills add walltime-dev/gh-walltime --skill github-actions-cost-audit
```

For a Rust project, adapt the [workspace CI example](examples/rust-workspace/) and [contributor guide](examples/rust-workspace/CONTRIBUTING.md) to collect timings and compare builds.

To see the numbers on each pull request, review the [optional CI receipt](https://walltime.dev/receipt). For a feature flag decision, start with the [Rust dependency timings and locked fixtures](https://walltime.dev/crates).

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

For ongoing [account and workflow tracking](https://walltime.dev/docs/spend), an admin can [connect a selected repository](https://walltime.dev/setup#hosted). Hosted Walltime is free for all teams right now. Open source stays free. Your CI provider's charges still apply.
