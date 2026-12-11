# Day 24 – Container and Filesystem Security Scanning with Trivy

## Objective

Learn how to identify vulnerabilities in container images and understand how Trivy helps integrate security scanning into the DevOps workflow.

## Tools Used

- Trivy
- Docker
- GitHub Actions
- CycloneDX (SBOM format)

## Topics Covered

1. Introduction to vulnerability scanning.
2. Scanning Docker images using Trivy.
3. Understanding vulnerability severity levels.
4. Filtering HIGH and CRITICAL vulnerabilities.
5. Ignoring vulnerabilities without available fixes.
6. Understanding vulnerability databases.
7. Understanding exit codes and CI pipeline failure conditions.
8. Software Bill of Materials (SBOM).

## Practical Commands

### 1. Check Trivy version

```bash
trivy --version
```

### 2. Scan a Docker image

```bash
trivy image alpine:3.12
```

### 3. Filter HIGH and CRITICAL vulnerabilities

```bash
trivy image --severity HIGH,CRITICAL alpine:3.12
```

### 4. Ignore vulnerabilities without available fixes

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed alpine:3.12
```

### 5. Scan a newer Alpine image

```bash
trivy image alpine:3.20
```

### 6. Generate a CycloneDX SBOM

```bash
trivy image --format cyclonedx --output sbom.json alpine:3.20
```

## Important Concepts

| Concept | Explanation |
|---|---|
| Vulnerability | A weakness that attackers may exploit |
| CVE | Common Vulnerabilities and Exposures identifier |
| Severity | Risk classification such as LOW, MEDIUM, HIGH and CRITICAL |
| SBOM | Software Bill of Materials |
| CycloneDX | A standard format for representing software components |
| Exit Code | Numeric value indicating command success or failure |
| `--ignore-unfixed` | Excludes vulnerabilities without an available fix |
| Vulnerability Database | Database containing known vulnerability information |

## Real-World Application

In a production DevOps environment, Trivy can scan container images before deployment.

For example:

1. A developer pushes application code.
2. CI builds a Docker image.
3. Trivy scans the image.
4. The pipeline evaluates vulnerability severity.
5. Images with unacceptable security findings can be prevented from progressing to deployment.

## Learning Outcome

- Understand container image vulnerability scanning.
- Interpret vulnerability reports.
- Filter vulnerabilities based on severity.
- Understand how security scanning fits into CI/CD.
- Understand SBOM generation and its importance.
