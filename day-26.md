# Day 26 – SonarQube | Static Code Analysis & Quality Gates

## Overview

Day 26 focuses on implementing **SonarQube Community Build** for automated source-code quality analysis and security inspection.

SonarQube performs Static Application Security Testing (SAST) and identifies potential bugs, vulnerabilities, code smells and maintainability issues without executing the application.

The primary objective is to integrate code-quality checks into a DevSecOps workflow using Docker, SonarScanner and CI/CD pipelines.

### Objectives

- Deploy SonarQube Community Build using Docker.
- Configure the Linux kernel parameter `vm.max_map_count`.
- Create a SonarQube project and generate an authentication token.
- Scan Python, Node.js or Spring Boot applications.
- Understand static analysis and code-quality metrics.
- Configure a custom Quality Gate with an 80% coverage requirement.
- Identify and fix code-quality issues.
- Integrate SonarQube into GitHub Actions.
- Compare SonarQube findings with CodeRabbit reviews.

---

## 1. Architecture

```text
             Developer
                 |
                 v
           Source Code
                 |
                 v
             GitHub
                 |
                 v
          GitHub Actions
                 |
        +--------+--------+
        |        |        |
        v        v        v
     Gitleaks  Trivy   Checkov
                 |
                 v
             SonarScanner
                 |
                 v
             SonarQube
                 |
                 v
            Code Analysis
                 |
                 v
             Quality Gate
                 |
          +------+------+
          |             |
          v             v
        PASSED         FAILED
          |             |
          v             v
       Continue       Fix Issues
       Pipeline           |
                          v
                       Rescan
```

### Components

| Component | Purpose |
|---|---|
| Docker | Runs SonarQube in an isolated container |
| SonarQube | Analyzes source code |
| SonarScanner | Collects and submits source-code analysis |
| Quality Gate | Determines whether code meets defined quality conditions |
| GitHub Actions | Automates analysis in CI/CD |
| CodeRabbit | Provides AI-powered pull-request code reviews |

---

## 2. Important Terminology

| Term | Explanation |
|---|---|
| Static Analysis | Examining source code without executing the application |
| Bug | A programming mistake that can cause incorrect behaviour |
| Vulnerability | A weakness that could be exploited by attackers |
| Code Smell | Poor coding practice that makes maintenance difficult |
| Code Coverage | Percentage of executable code covered by tests |
| Code Duplication | Repeated blocks of source code |
| Quality Gate | Conditions that code must satisfy |
| Token | Authentication credential used by SonarScanner |
| SAST | Static Application Security Testing |
| False Positive | A reported issue that is not actually a problem |

---

## 3. Environment Setup

### Prerequisites

- Docker Community Edition
- Linux / WSL Ubuntu
- SonarQube Community Build
- Git
- Python / Node.js / Java Maven
- GitHub account

### Configure vm.max_map_count

SonarQube uses Elasticsearch internally, which requires a sufficiently high Linux memory-map limit.

```bash
sudo sysctl -w vm.max_map_count=524288
```

Make the setting persistent:

```bash
echo 'vm.max_map_count=524288' | sudo tee /etc/sysctl.d/99-sonarqube.conf
```

Apply:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl vm.max_map_count
```

Expected:

```text
vm.max_map_count = 524288
```

---

## 4. Deploy SonarQube Using Docker

### Create persistent volumes

```bash
docker volume create sonarqube_data

docker volume create sonarqube_logs

docker volume create sonarqube_extensions
```

These volumes preserve SonarQube data when the container is stopped or removed.

### Start SonarQube

```bash
docker run -d \
  --name sonarqube \
  --restart unless-stopped \
  -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_logs:/opt/sonarqube/logs \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  sonarqube:community
```

### Verify container

```bash
docker ps
```

### Monitor logs

```bash
docker logs -f sonarqube
```

Wait until SonarQube becomes operational.

### Access dashboard

```text
http://localhost:9000
```

Default credentials:

```text
Username: admin
Password: admin
```

Change the default password after the first login.

---

## 5. Create a SonarQube Project

Create a project manually from the SonarQube dashboard.

Example:

| Setting | Value |
|---|---|
| Project Name | Day 26 SonarQube Demo |
| Project Key | day26-sonarqube-demo |
| Main Branch | main |

### Generate Authentication Token

Navigate to:

```text
My Account → Security → Generate Token
```

Generate a project analysis token and store it securely.

Configure the token as an environment variable:

```bash
export SONAR_TOKEN="your_token"
```

Verify:

```bash
test -n "$SONAR_TOKEN" && echo "Token configured"
```

**Security Note:** Never hardcode or commit SonarQube authentication tokens into source code or GitHub repositories.

Use the current `sonar.token` property instead of the deprecated `sonar.login`.

---

## 6. Source Code Analysis

### Python / Node.js

Create `sonar-project.properties` in the project root.

```properties
sonar.projectKey=day26-sonarqube-demo
sonar.projectName=Day 26 SonarQube Demo
sonar.sources=.
sonar.sourceEncoding=UTF-8
```

Run SonarScanner using Docker Desktop networking:

```bash
docker run --rm \
  --add-host=host.docker.internal:host-gateway \
  -e SONAR_HOST_URL="http://host.docker.internal:9000" \
  -e SONAR_TOKEN \
  -v "$PWD:/usr/src" \
  sonarsource/sonar-scanner-cli:latest \
  -Dsonar.qualitygate.wait=true
```

### Docker Networking

| Networking Option | Explanation |
|---|---|
| host.docker.internal | Allows Docker containers to reach the Docker host |
| --network host | Shares the host network namespace on supported Linux environments |
| localhost | Refers to the current container when used inside a container |

For Docker Desktop on Windows, `host.docker.internal` is the recommended approach for reaching SonarQube running on the host.

### Spring Boot / Maven

Navigate to the directory containing `pom.xml`.

Configure environment variables:

```bash
export SONAR_HOST_URL="http://localhost:9000"
export SONAR_TOKEN="your_token"
```

Run:

```bash
mvn clean verify \
  org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
  -Dsonar.projectKey=day26-sonarqube-demo \
  -Dsonar.host.url="$SONAR_HOST_URL" \
  -Dsonar.token="$SONAR_TOKEN" \
  -Dsonar.qualitygate.wait=true
```

### Important Scanner Properties

| Property | Purpose |
|---|---|
| sonar.projectKey | Identifies the project |
| sonar.projectName | Defines the project display name |
| sonar.host.url | Specifies the SonarQube server address |
| sonar.token | Authenticates the scanner |
| sonar.sources | Specifies source-code directories |
| sonar.qualitygate.wait | Waits for Quality Gate evaluation |

---

## 7. Custom Quality Gate

A Quality Gate acts as a pass/fail mechanism for software quality.

### Create Custom Quality Gate

Navigate to:

```text
Quality Gates → Create
```

Create:

```text
Company-Standard-80
```

Configure the following condition:

| Metric | Operator | Threshold |
|---|---|---|
| Coverage on Overall Code | Is less than | 80% |

Assign the custom Quality Gate to:

```text
day26-sonarqube-demo
```

### Understanding Code Coverage

Suppose an application contains 100 executable lines.

If automated tests execute 70 lines:

```text
Coverage = (70 / 100) × 100

Coverage = 70%
```

Since the required coverage is 80%, the Quality Gate fails.

### Python Coverage Example

Install testing tools:

```bash
pip install pytest coverage
```

Run tests:

```bash
coverage run -m pytest
```

Generate the XML report:

```bash
coverage xml
```

Expected report:

```text
coverage.xml
```

Add this property:

```properties
sonar.python.coverage.reportPaths=coverage.xml
```

Run SonarScanner again.

SonarQube imports the coverage report and evaluates the configured condition.

**Note:** SonarQube does not generate coverage itself. The testing framework generates the coverage report.

---

## 8. Issue Identification and Remediation

### Example 1: SQL Injection Risk

Problematic code:

```python
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "'"
    return query
```

Problem:

Constructing SQL queries using untrusted input can introduce SQL injection vulnerabilities.

Improvement:

Use parameterized queries instead of directly concatenating user input.

### Example 2: Hardcoded Password

Problematic code:

```python
DATABASE_PASSWORD = "admin123"
```

Problem:

Credentials stored directly in source code can be exposed to unauthorized users.

Improvement:

Use environment variables or a dedicated secrets-management service.

### Example 3: Division by Zero

Problematic code:

```python
def divide(a, b):
    return a / b
```

Improvement:

```python
def divide(a, b):
    if b == 0:
        raise ValueError("Cannot divide by zero")
    return a / b
```

### Rescan

After fixing issues:

1. Run automated tests.
2. Generate the coverage report.
3. Execute SonarScanner.
4. Open the project dashboard.
5. Review the Quality Gate.
6. Verify whether the configured conditions pass.

---

## 9. CI/CD Integration

SonarQube can be integrated into GitHub Actions.

Example Maven workflow step:

```yaml
- name: SonarQube Analysis
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
    SONAR_HOST_URL: ${{ secrets.SONAR_HOST_URL }}
  run: |
    mvn clean verify \
      org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
      -Dsonar.projectKey=day26-sonarqube-demo \
      -Dsonar.host.url="$SONAR_HOST_URL" \
      -Dsonar.token="$SONAR_TOKEN" \
      -Dsonar.qualitygate.wait=true
```

Configure these GitHub repository secrets:

```text
SONAR_TOKEN
SONAR_HOST_URL
```

### Networking Consideration

GitHub-hosted runners cannot directly access SonarQube running on a developer's laptop through `localhost`.

Possible approaches:

- Use a self-hosted GitHub Actions runner.
- Use an appropriately hosted SonarQube service.
- Run SonarQube on an accessible private infrastructure environment.

**Community Build limitation:** Pull-request analysis and PR decoration are not supported. Main-branch analysis can still be integrated into CI/CD.

---

## 10. CodeRabbit vs SonarQube

The add-on exercise compares AI-powered code reviews with static code analysis.

### Deliberate Bug

```python
def get_user(username):
    query = "SELECT * FROM users WHERE name = '" + username + "'"
    password = "admin123"
    return query
```

Issues introduced:

1. SQL query string concatenation.
2. Hardcoded password.

### Create GitHub Branch

```bash
git checkout -b day26-deliberate-bug
```

Commit changes:

```bash
git add .
git commit -m "Add deliberate security issues for Day 26"
```

Push:

```bash
git push -u origin day26-deliberate-bug
```

Create a Pull Request on GitHub and allow CodeRabbit to review it.

Analyze the same bug-containing code locally with SonarQube.

### Comparison

| Finding | CodeRabbit | SonarQube |
|---|---|---|
| SQL injection risk | AI-based review | Static analysis rules |
| Hardcoded password | Contextual review | Supported credential detection rules |
| Missing input validation | May recommend improvements | Applicable static analysis rules |
| Code duplication | May identify repeated logic | Duplication detection |
| Missing test coverage | May recommend tests | Coverage report analysis |
| Complex functions | May recommend simplification | Complexity and maintainability rules |

**Note:** Actual findings depend on the language, enabled rules and code context. The table describes expected comparison areas, not guaranteed detections.

---

## 11. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| SonarQube container exits | Incorrect vm.max_map_count | Configure 524288 or higher |
| Container exits unexpectedly | Insufficient memory | Check Docker memory allocation |
| Scanner cannot connect | Incorrect server URL | Verify SONAR_HOST_URL |
| Scanner cannot connect | Docker networking issue | Use host.docker.internal |
| Not Authorized | Invalid or expired token | Generate a new token |
| Quality Gate fails | Coverage below threshold | Add unit tests |
| Coverage not displayed | Coverage report missing | Generate coverage.xml |
| Project not found | Incorrect project key | Verify sonar.projectKey |

### Diagnostic Commands

```bash
docker ps -a
```

```bash
docker logs sonarqube --tail 100
```

```bash
docker stats
```

```bash
sysctl vm.max_map_count
```

```bash
curl http://localhost:9000/api/system/status
```

---

## 12. Day 26 Completion Checklist

- [ ] Configured vm.max_map_count.
- [ ] Created SonarQube Docker volumes.
- [ ] Started SonarQube Community Build.
- [ ] Accessed the SonarQube dashboard.
- [ ] Changed default credentials.
- [ ] Created a project.
- [ ] Generated an authentication token.
- [ ] Configured SonarScanner.
- [ ] Successfully analyzed source code.
- [ ] Created a custom 80% Quality Gate.
- [ ] Captured a failed Quality Gate screenshot.
- [ ] Fixed at least two code issues.
- [ ] Generated coverage report.
- [ ] Captured a passed Quality Gate screenshot.
- [ ] Created a deliberate-bug GitHub branch.
- [ ] Compared CodeRabbit and SonarQube findings.
- [ ] Documented the results.

---

## 13. Important Commands

| Command | Purpose |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker logs -f sonarqube` | Follow SonarQube logs |
| `docker stats` | Monitor container resource usage |
| `docker stop sonarqube` | Stop SonarQube |
| `docker start sonarqube` | Start SonarQube |
| `docker volume ls` | List Docker volumes |
| `coverage run -m pytest` | Execute tests and collect coverage |
| `coverage xml` | Generate XML coverage report |

### Stop SonarQube

```bash
docker stop sonarqube
```

### Restart SonarQube

```bash
docker start sonarqube
```

**Note:** Stopping the container preserves persistent volume data.

---

## 14. Interview Preparation

**Q: What is SonarQube?**

SonarQube is a static code analysis platform used to identify bugs, vulnerabilities, code smells and maintainability issues.

**Q: What is a Quality Gate?**

A Quality Gate is a collection of conditions that determine whether software meets predefined quality standards.

**Q: What is SonarScanner?**

SonarScanner analyzes source code and submits analysis results to the SonarQube server.

**Q: Does SonarQube execute unit tests?**

No. Testing frameworks execute unit tests and generate coverage reports. SonarQube imports those reports for analysis.

**Q: What is the difference between SonarQube and Trivy?**

SonarQube primarily analyzes source-code quality and security issues, whereas Trivy scans container images, filesystems, dependencies and other supported artifacts for vulnerabilities and misconfigurations.

---

## 15. Learning Outcome

By completing Day 26, I gained practical experience with:

- Deploying SonarQube using Docker.
- Understanding static code analysis.
- Configuring scanner authentication.
- Analyzing application source code.
- Understanding code coverage and Quality Gates.
- Identifying and fixing code-quality issues.
- Integrating analysis into CI/CD workflows.
- Comparing AI-powered code reviews with static analysis.

**Day 26 Status:** SonarQube – Static Code Analysis & Quality Gates.
