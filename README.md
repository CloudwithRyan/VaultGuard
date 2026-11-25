# VaultGuard – Cloud Security Project

A cloud security reference project demonstrating techniques for preventing credential exposure in source code, Git repositories and deployment pipelines.

## Project Overview

VaultGuard is based around a simulated application environment where sensitive credentials must be protected throughout the software development lifecycle.

The project explores multiple layers of security:

1. Local secret detection using Gitleaks and pre-commit.
2. GitHub Secret Scanning and Push Protection.
3. Automated repository scanning using TruffleHog and GitHub Actions.
4. Secure AWS authentication using OIDC and least-privilege IAM permissions.

## Current Implementation – Local Secret Protection

The first phase integrates Gitleaks with the pre-commit framework to detect potential credentials before Git creates a commit.

### Technologies

- Git and GitHub
- Gitleaks 8.30.1
- pre-commit 4.7.0
- Node.js
- VS Code and Git Bash

### Implementation

- Established a Git repository and Node.js project structure.
- Installed and verified Gitleaks.
- Performed an initial repository history scan.
- Configured Gitleaks through `.pre-commit-config.yaml`.
- Tested detection using synthetic GitHub and AWS credentials.
- Integrated Gitleaks with pre-commit.
- Verified that pre-commit blocks a Git commit when detected credentials are present.

### Verification Results

| Test | Result |
|---|---|
| Initial repository scan | Passed – 11 commits scanned, no leaks found |
| Synthetic GitHub token detection | Passed |
| Synthetic AWS access key detection | Passed |
| Pre-commit configuration | Validated |
| Multiple secret detection | Passed |
| Actual Git commit prevention | Passed |

## Security Approach

The project demonstrates defence in depth by applying security controls at different stages of the development lifecycle.

Local detection provides an early opportunity to identify accidental credential exposure before changes enter the repository history.

Further phases will extend these controls into GitHub and AWS deployment workflows.

## Repository Structure

```text
VaultGuard/
├── Evidence/
├── Personal-Notes/
├── .gitignore
├── .pre-commit-config.yaml
├── index.js
└── README.md
```

## Project Status

| Component | Status |
|---|---|
| Project setup | Complete |
| Gitleaks installation | Complete |
| Initial repository scan | Complete |
| Gitleaks detection testing | Complete |
| Pre-commit integration | Complete |
| Git commit prevention testing | Complete |
| Git history and test-file cleanup | Outstanding |
| GitHub Secret Scanning and Push Protection | Planned |
| TruffleHog CI integration | Planned |
| AWS OIDC authentication | Planned |
| Least-privilege AWS deployment | Planned |

## Evidence

Implementation and testing screenshots are maintained in the `Evidence/` directory.

## Learning Objectives

- Identify and prevent accidental credential exposure.
- Integrate security scanning into developer workflows.
- Understand Git hooks and automated security enforcement.
- Extend security checks into CI/CD pipelines.
- Apply secure identity federation and least-privilege cloud access.