# How to Contribute

We welcome contributions of all kinds, from bug reports to new features! [cite: 74]

## Code of Conduct

This project adheres to the Rust Code of Conduct. We are committed to providing a friendly, safe, and welcoming environment for all.

## Reporting Bugs

If you find a bug, please [open an issue](https://github.com/louisphilipmarcoux/rill-json/issues) and provide[cite: 75]:
* A clear description of the bug.
* The smallest possible JSON input that reproduces it[cite: 76].
* The error message you received (if any).
* The expected behavior[cite: 77].

## Submitting Pull Requests

If you'd like to contribute code, please follow these steps:

1.  **Fork** the repository.
2.  **Clone** your fork locally: `git clone https://github.com/YOUR_USERNAME/rill-json.git` [cite: 78]
3.  **Create a new branch** for your feature: `git checkout -b my-new-feature`
4.  **Make your changes.**
5.  **Run the full check suite** before committing[cite: 79]. This is what the CI pipeline runs:
    * **Format:** `cargo fmt --all` [cite: 79]
    * **Lint:** `cargo clippy --all-targets -- -D warnings` (This treats warnings as errors) [cite: 79]
    * **Test:** `cargo test` [cite: 79]
6.  **Commit** your changes: `git commit -am 'feat: Add my new feature'`
7.  **Push** to your branch: `git push origin my-new-feature`
8.  **Open a Pull Request** on the main `louisphilipmarcoux/rill-json` repository.