# Day 25 – Secrets Detection and Infrastructure Security Scanning

## Objective

Learn how to detect accidentally committed secrets and identify security misconfigurations in Infrastructure as Code (IaC).

## Tools Used

- Gitleaks
- Checkov
- Git
- Terraform
- GitHub Actions
- SARIF

## Part 1 – Gitleaks

### What is Gitleaks?

Gitleaks is an open-source tool that detects hardcoded secrets in files and Git repositories.

It can identify accidentally committed credentials such as:

- AWS access keys
- API tokens
- Passwords
- Private keys
- Database credentials

### Important Commands

#### 1. Check version

```bash
gitleaks version
```

#### 2. Scan a directory

```bash
gitleaks dir .
```

#### 3. Scan Git repository history

```bash
gitleaks git .
```

#### 4. Generate a report

```bash
gitleaks dir . --report-format json --report-path gitleaks-report.json
```

### Important Concepts

| Concept | Explanation |
|---|---|
| Secret | Sensitive information such as an API key |
| Git History | Previous commits and changes in a repository |
| False Positive | A detection that is not actually a secret |
| Allowlist | Rules used to exclude known acceptable findings |
| Baseline | Existing findings used as a comparison point |
| Pre-commit Hook | A script that runs before a Git commit is created |

### Why scan Git history?

Deleting a secret from the latest version of a file does not necessarily remove it from earlier Git commits.

Gitleaks can inspect repository history to identify previously committed secrets.

## Part 2 – Checkov

### What is Checkov?

Checkov is a security scanning tool that analyses Infrastructure as Code files and identifies misconfigurations.

It supports Terraform and other infrastructure configuration formats.

### Important Commands

#### 1. Check version

```bash
checkov --version
```

#### 2. Scan Terraform files

```bash
checkov -d .
```

#### 3. Scan a specific Terraform directory

```bash
checkov -d ./terraform
```

#### 4. Generate JSON report

```bash
checkov -d . -o json --output-file-path checkov-report
```

#### 5. Generate SARIF report

```bash
checkov -d . -o sarif --output-file-path checkov-sarif
```

### Important Concepts

| Concept | Explanation |
|---|---|
| IaC | Infrastructure as Code |
| Misconfiguration | Incorrect or insecure infrastructure settings |
| Policy | A security rule that infrastructure must follow |
| Check ID | Unique identifier for a security check |
| SARIF | Static Analysis Results Interchange Format |
| JSON | Structured data format |
| Remediation | Steps required to resolve a finding |

### Example Finding

```text
Check ID: CKV_AWS_20
Resource: AWS S3 Bucket
Severity: HIGH
Issue: Public access configuration
```

This indicates that the S3 bucket configuration needs to be reviewed for public access.

## Part 3 – Understanding SARIF

SARIF stands for Static Analysis Results Interchange Format.

It provides a standard structure for representing static analysis and security scanning findings.

It can contain:

- Tool information
- Rule identifiers
- Finding descriptions
- Severity levels
- File locations
- Line numbers
- Remediation information

SARIF reports can be integrated with security reporting platforms and GitHub Code Scanning.

## Part 4 – DevSecOps Application

These tools help introduce security checks into the software development lifecycle.

| Stage | Tool | Purpose |
|---|---|---|
| Source code | Gitleaks | Detect hardcoded secrets |
| Infrastructure code | Checkov | Detect IaC misconfigurations |
| Security reporting | SARIF | Standardise security findings |
| CI/CD | GitHub Actions | Automate security checks |

## Learning Outcome

- Understand secret detection.
- Scan directories and Git repository history.
- Understand false positives and allowlists.
- Understand pre-commit hooks and baselines.
- Scan Terraform configurations using Checkov.
- Generate and understand JSON and SARIF reports.
- Understand how Gitleaks and Checkov contribute to DevSecOps.

## Important Security Practice

Never commit actual credentials, API keys, passwords or private keys into a Git repository.

If a real secret is exposed, revoke or rotate it immediately. Deleting it from the latest commit alone is not sufficient.
