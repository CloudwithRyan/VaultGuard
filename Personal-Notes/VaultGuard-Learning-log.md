# VaultGuard – Personal Learning Log

## Project Overview

VaultGuard is a cloud security reference project focused on preventing application credentials from being accidentally exposed through source code, Git repositories and deployment pipelines.

The planned security controls are:

1. Local secret detection using Gitleaks and pre-commit.
2. GitHub Secret Scanning and Push Protection.
3. TruffleHog integrated into GitHub Actions.
4. AWS authentication through OpenID Connect (OIDC), using temporary credentials and least-privilege IAM permissions.

The objective is to understand how these controls work together throughout the development and deployment lifecycle.

---

# Phase 1 – Local Secret Detection

## 1. Objective

Developers can accidentally include sensitive information in source code.

Examples include:
- AWS access keys.
- GitHub personal access tokens.
- Database passwords.
- API keys.

If credentials are committed to Git and pushed to a remote repository, they could become exposed.

VaultGuard uses Gitleaks to identify potential secrets and pre-commit to run the detection check before Git creates a commit.

The aim is to catch mistakes as early as possible.

## 2. Tools and their roles

**Git**

A version control system that tracks changes to files, records project history and allows developers to collaborate.

**Gitleaks**

A secret detection tool that scans files and Git repositories for patterns matching potentially sensitive credentials.

It uses detection rules to identify different types of secrets. It does not establish whether a detected credential is genuine or currently valid.

**pre-commit**

A framework for managing automated checks that run before Git creates a commit.

It connects tools such as Gitleaks to the Git workflow. If a configured check fails, the commit is stopped.

## 3. Project setup and environment

The project was established as a Git repository with a basic Node.js entry point.

Important project files:

| File or directory | Purpose |
|---|---|
| `.git/` | Git version-control information and history |
| `.gitignore` | Specifies files Git should ignore |
| `index.js` | Basic Node.js entry point |
| `.pre-commit-config.yaml` | Configuration for automated security checks |
| `Evidence/` | Screenshots of implementation and testing |
| `Personal-Notes/` | Personal technical documentation |
| `README.md` | Employer-facing project overview |

The project uses VS Code and its integrated Git Bash terminal.

### Commands used

- `pwd` — displays the current working directory.
- `ls -la` — lists files and directories, including hidden files.
- `node index.js` — executes the Node.js entry point.

The entry point successfully printed:

`VaultGuard - Secret Protection Reference Implementation`

This is a basic project entry point, not a deployed application.

### Tool versions

| Tool | Verified version |
|---|---|
| Git | Installed |
| Gitleaks | 8.30.1 |
| pre-commit | 4.7.0 |

Gitleaks version was checked using:

`gitleaks version`

Pre-commit version was checked using:

`pre-commit --version`

## 4. Gitleaks – Initial repository scan

The initial repository scan was performed using:

`gitleaks detect --source . --verbose`

The scan examined the repository's Git history.

Result:
- 11 commits scanned.
- Approximately 3.08 KB scanned.
- No leaks found.

This established a clean baseline for the initial repository scan.

A clean scan does not prove that the detection tool is working correctly. Deliberate test credentials were therefore introduced separately to verify detection.

## 5. Gitleaks – Detection testing

A test file named `test-secret.txt` was used to introduce fabricated credentials.

The tests included:
- A synthetic GitHub personal access token.
- A synthetic AWS access key ID.

The direct file scan was performed using:

`gitleaks dir test-secret.txt --verbose`

Gitleaks identified two findings:

| Test credential | Detection rule |
|---|---|
| GitHub personal access token | `github-pat` |
| AWS access key ID | `aws-access-token` |

This demonstrated that Gitleaks could recognise both credential patterns.

Password-format testing was also performed separately during the earlier testing work.

Important: These were fabricated test values. Real credentials must never be used for testing or committed to the repository.

## 6. Pre-commit configuration

Configuration file: `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1
    hooks:
      - id: gitleaks
```

Explanation:

- `repos:` identifies the external repositories containing the tools.
- `repo:` specifies the Gitleaks repository.
- `rev:` specifies the version to use.
- `hooks:` defines the checks pre-commit should execute.
- `id:` identifies the Gitleaks hook.

This configuration connects Gitleaks to pre-commit.

The benefit is that developers do not need to remember to run a separate secret scan manually before every commit.

## 7. Testing the pre-commit integration

The command:

`pre-commit run gitleaks --all-files --verbose`

was used to execute the configured Gitleaks hook against all applicable files.

The hook failed after identifying both test credentials.

Result:
- AWS access key detected.
- GitHub personal access token detected.
- Exit code: 1.
- Two findings reported.

This verified that pre-commit successfully executed Gitleaks and received its failure result.

## 8. Testing actual Git commit prevention

The final test verified that the security check was triggered automatically during a real Git commit attempt.

Commands used:

`git add test-secret.txt`

`git commit -m "test: verify secret blocking"`

Git attempted to create the commit.

Pre-commit automatically executed Gitleaks, which identified both credentials and returned exit code 1.

Git rejected the commit.

This is the key result: the security control was not just detecting secrets during a manual scan; it was actively preventing a commit containing detected credentials.

### Understanding the difference

| Stage | What happens |
|---|---|
| `git add` | Stages changes ready for a commit |
| `git commit` | Attempts to create a new commit |
| Pre-commit | Runs configured checks before the commit |
| Gitleaks | Scans for potential secrets |
| Failed hook | Prevents the commit from being created |

## 9. Evidence captured

Screenshots are stored in the `Evidence/` directory.

| Evidence | What it demonstrates |
|---|---|
| Initial project setup | Node.js entry point executes |
| Gitleaks version | Installed version 8.30.1 |
| Initial repository scan | 11 commits scanned, no leaks found |
| Gitleaks detection test | AWS and GitHub credentials detected |
| Pre-commit version | Installed version 4.7.0 |
| Gitleaks configuration | Pre-commit YAML configuration |
| Multiple secrets blocked | Pre-commit detects both test credentials |
| Git commit blocked | Actual commit attempt rejected |

## 10. Key learning points

- Gitleaks identifies potential secrets; pre-commit integrates that detection into the development workflow.
- Git staging and committing are separate operations.
- Git hooks can automatically enforce security checks.
- A clean repository scan does not prove detection works; deliberate testing is necessary.
- `.gitignore` is not a substitute for secret scanning.
- Deleting a credential from a file does not automatically remove it from previous Git commits.
- Test credentials and repository history must be checked before publishing a project.

## 11. Interview revision questions

1. What is the difference between Git and GitHub?
2. What is the difference between staging and committing?
3. What is a Git hook?
4. What does pre-commit do?
5. How does Gitleaks identify potential secrets?
6. What is the difference between a clean scan and a successful detection test?
7. Why is `.gitignore` insufficient for protecting credentials?
8. Why can a deleted credential still exist in Git history?
9. What happens when a pre-commit hook fails?
10. Why is preventing a secret from being committed preferable to discovering it after it has been pushed?

---

# Future Phases

## Phase 2 – GitHub Secret Scanning and Push Protection

Planned implementation and testing.

## Phase 3 – TruffleHog and GitHub Actions

Planned implementation and testing.

## Phase 4 – AWS OIDC and Secure Deployment

Planned implementation and testing.

---

*This document is a technical learning reference. It records the implementation, explains the important concepts and provides material for future revision and interview preparation.*