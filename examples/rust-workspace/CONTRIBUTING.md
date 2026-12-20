# Contributing to the Rust workspace

Run `cargo test --workspace --locked` before opening a pull request. For CI performance changes, include the two run links, the checks they ran and the measurement that improved.

## Which crate slowed down the build?

A long test step includes compilation and test execution. Check the time Cargo prints when it finishes the test profile. If compilation grew, compare [Cargo timings](https://doc.rust-lang.org/cargo/reference/timings.html) from a known fast revision and the candidate.

1. Use the same runner type, Rust version, profile, features and cache state. For a cold target on a trusted checkout, use a fresh directory per run.
   ```sh
   out=$(mktemp -d) &&
     CARGO_TARGET_DIR="$out" cargo test --workspace --locked --timings &&
     echo "$out/cargo-timings/cargo-timing.html"
   ```
2. In both reports, inspect long crates that hold up downstream compilation. Adding crate durations double counts overlapping work.
3. Report compile time separately from full job time. For a noisy result, compare the median of three matched runs per revision.

## Are agents running CI twice?

From the checkout, use a signed-in GitHub CLI to find recent runs.

```sh
gh run list --limit 20 --json workflowName,event,headSha,url
```

For an optional local breakdown by workflow and original GitHub account, install [Walltime](https://github.com/walltime-dev/gh-walltime) once and run the audit with Actions read access.

```sh
gh extension install walltime-dev/gh-walltime
gh walltime start
```

This samples up to 20 completed runs and 100 jobs per latest attempt. Agents using your login appear under your account. The report stays local.

For matching push and PR runs, compare tested revisions, matrix jobs and required checks. The PR may test a merge commit. Preserve distinct coverage and [merge queue checks](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#merge_group). To verify savings, compare total runner minutes per merged PR across similar periods, including cancellations and retries. Use billing records for dollar amounts.
