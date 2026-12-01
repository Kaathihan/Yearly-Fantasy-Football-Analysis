# Security Policy: Fantasy Football Analysis

## Reporting a vulnerability

Please **don't open a public issue** for security problems. Use GitHub's private reporting instead:
[**Report a vulnerability**](https://github.com/Kaathihan/Yearly-Fantasy-Football-Analysis/security/advisories/new).
I'll acknowledge within 5 business days and keep you updated until it's fixed. Credit is given unless you prefer otherwise.

## What this repository contains

A Jupyter notebook analysing public NFL statistics. It handles no personal data, credentials or user input, and runs nothing as a service.

## Supply-chain integrity

Notebooks run arbitrary code with your permissions, and this one downloads data, so those are the two inputs that are locked down:

- **Data is pinned to an upstream commit** (`fantasydatapros/data@72e548a`), not the moving `master` branch, so the inputs can't change or be tampered with silently.
- **Python dependencies are hash-locked.** `pip install --require-hashes -r requirements.txt` refuses any package whose SHA-256 doesn't match, even if the version number does. `requirements.in` lists the top-level packages; regenerate the lock with the `uv` command at the top of that file.
- Only open notebooks from sources you trust. Jupyter executes code, and outputs can contain HTML.

## Automated checks on this repository

- Secret scanning with push protection, plus private vulnerability reporting
- Dependabot alerts, malware alerts and security update PRs for pip and GitHub Actions
- CodeQL scanning of the workflow files; the notebook itself runs end to end in CI monthly
