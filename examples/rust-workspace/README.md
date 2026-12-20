# Rust CI for a workspace with frequent PR updates

Use the [contributor guide](CONTRIBUTING.md) on its own to investigate slow Rust builds and GitHub Actions usage. The [example workflow](.github/workflows/rust-ci.yml) runs tests on pull requests, merge groups and pushes to the default branch. Updating a PR cancels its previous test run. No Walltime account or credentials are required.

- **Existing CI** — Add `--timings` to the current Cargo test command. Preserve required checks, branch coverage, platforms and toolchains. Review superseded-run cancellation before applying it to jobs that publish or deploy.
- **New CI** — Copy `.github/workflows/rust-ci.yml` into a workspace with a committed `Cargo.lock`. Replace `main` if needed. The example uses GitHub-hosted Linux, its available Rust toolchain and Cargo's default target directory.
- **Optional history** — To retain Cargo HTML reports for seven days, set the GitHub Actions repository variable `SAVE_CARGO_TIMINGS` to `true`. Only default-branch pushes save a [GitHub artifact](https://github.com/actions/upload-artifact). Review crate names, paths and artifact visibility before enabling this on a public repository. The workflow sends nothing to Walltime.
