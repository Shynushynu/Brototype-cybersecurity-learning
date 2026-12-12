# 🔁 Understand CI/CD Security

> **Module:** SDLC and DevSecOps

## 📚 Table of Contents

- [CI/CD basics](#-cicd-basics)
- [Secure pipelines](#-secure-pipelines)
- [Secrets management](#-secrets-management)
- [Dependency security](#-dependency-security)
- [Build security](#-build-security)
- [Deployment security](#-deployment-security)
- [Putting it all together](#-putting-it-all-together)
- [Hands-on practice](#-hands-on-practice)
- [Interview questions](#-interview-questions)
- [Quick revision](#-quick-revision)

---

## 🧱 CI/CD Basics

| Term | Simple meaning |
|---|---|
| **Repository** | The place where source code is stored (for example, on GitHub) |
| **CI (Continuous Integration)** | Every code change is automatically built and tested |
| **CD (Continuous Delivery)** | Every passing change is kept ready to release, often with a manual approval |
| **CD (Continuous Deployment)** | Every passing change goes to production automatically |
| **Pipeline** | The ordered list of automated steps from code to running application |
| **Runner / agent** | The machine that executes those steps |
| **Artifact** | The output of a build, such as a `.jar` file or a container image |
| **Production** | The live system that real users use |

```text
Developer → Commit → Build → Test → Security scans → Artifact → Deploy → Monitor
```

### ❓ Why does it need security?

A pipeline can read your code, use your passwords and change production. An attacker who controls it does not need to break into the server directly, because the pipeline will **deliver the malicious code for them**.

🌍 **Real case:** In the SolarWinds attack (discovered in 2020), attackers compromised the build system. A backdoor was inserted into a legitimate, signed software update and sent to customers.

---

## 🔐 Secure Pipelines

### 📖 Definition
A **secure pipeline** is one where only authorised people and code can change or run it, each step has only the access it needs, and every action is recorded.

### ⚙️ How to secure it

1. **Branch protection:** nobody pushes directly to `main`. Changes go through a pull request (a request to merge code).
2. **Code review:** at least one other person approves, including changes to pipeline files.
3. **MFA (multi-factor authentication):** protects developer accounts even if a password leaks.
4. **Least privilege:** each job gets only the permissions it needs.
5. **Isolated runners:** use a fresh machine for each job, so nothing is left behind for the next one.
6. **Security gates:** the pipeline **stops** when a serious issue is found.
7. **Logging:** record who changed what, who approved it and what ran.

### 💻 Example (GitHub Actions)

```yaml
name: ci
on:
  pull_request:          # run when a pull request is opened or updated

permissions:
  contents: read         # the job token can only read the code

jobs:
  test:
    runs-on: ubuntu-latest   # fresh temporary machine
    steps:
      - uses: actions/checkout@<full-commit-sha>   # replace with a real commit SHA
      - run: npm ci          # install exact versions from the lock file
      - run: npm test        # run the tests
```

A **commit SHA** is the unique ID of one exact version. A tag such as `v4` can be moved to different code later, but a full SHA cannot.

### ⚠️ Attacker's view: Poisoned Pipeline Execution (PPE)

The attacker changes something the pipeline executes (the workflow file, a build script, a test) so that **their commands run on your runner**.

A risky pattern in GitHub Actions is using `pull_request_target`, which has access to secrets, and then checking out and running code from an untrusted pull request.

---

## 🔑 Secrets Management

### 📖 Definition
A **secret** is any value that grants access: passwords, API keys, tokens, private keys (such as your AWS `.pem` file) and database connection strings. **Secrets management** means storing, sharing, rotating and revoking them safely.

### ❌ Bad and ✅ good

```python
# ❌ Bad: anyone who can read the code gets the password
DB_PASSWORD = "Admin@123"

# ✅ Good: the value is supplied at run time
import os
DB_PASSWORD = os.environ["DB_PASSWORD"]   # read from an environment variable
```

### ⚙️ Best practices

| Practice | Why |
|---|---|
| Use a secret store (GitHub Secrets, AWS Secrets Manager, HashiCorp Vault) | Keeps secrets out of code, with access control |
| Use short-lived credentials | A stolen token expires quickly |
| Rotate secrets (replace them regularly) | Limits how long a leak is useful |
| Separate secrets for dev, test and production | A test leak does not expose production |
| Never print secrets in logs | Logs are often widely readable |
| Scan for leaks (Gitleaks, TruffleHog) | Catches mistakes early |

### 🌟 OIDC: no stored cloud keys

**OIDC (OpenID Connect)** lets the pipeline prove its identity to a cloud provider and receive a **temporary** credential. No permanent AWS access key is saved in the repository settings. This connects directly to IAM roles and least privilege.

### 🚨 If a secret is committed

1. **Revoke or rotate it immediately.** This is the most important step.
2. Check logs to see whether it was used.
3. Remove it from the code and Git history.
4. Add scanning to prevent a repeat.

> ⚠️ Deleting the line in a new commit is **not enough**. The secret is still in Git history.

🌍 **Real case:** In the 2021 Codecov breach, attackers modified a script that many pipelines downloaded and ran. It sent environment variables, including secrets, to the attackers.

---

## 📦 Dependency Security

### 📖 Definition
A **dependency** is third-party code your application uses. A **transitive dependency** is a dependency of your dependency. Securing them protects the **software supply chain**.

### ⚠️ Main risks

| Risk | Meaning |
|---|---|
| **Known vulnerability** | A library has a published flaw (a **CVE** is its ID number) |
| **Typosquatting** | A fake package with a similar name, such as `reqeusts` for `requests` |
| **Dependency confusion** | A public package with the same name as your private one gets installed instead |
| **Compromised package** | A real package is taken over and malicious code is added |

### ⚙️ How to defend

- **SCA (Software Composition Analysis):** tools that find vulnerable libraries (Dependabot, Snyk, OWASP Dependency-Check, Trivy).
- **Lock files** (`package-lock.json`, `poetry.lock`): record exact versions so builds are repeatable.
- **SBOM (Software Bill of Materials):** a list of every component in your software. Syft can generate one.
- **Trusted sources:** use an approved or private package registry.
- **Review before adding:** check the name, maintainer and activity, and remove unused packages.

```bash
pip install pip-audit     # install the scanner
pip-audit -r requirements.txt   # check listed packages for known vulnerabilities
```

🌍 **Real case:** **Log4Shell** (CVE-2021-44228) was a flaw in the Java logging library Log4j that allowed remote code execution. Many teams did not know they used it, which is why an SBOM helps.

---

## 🔨 Build Security

### 📖 Definition
**Build security** ensures the artifact is produced from the correct source, in a clean environment, and is not tampered with afterwards.

### ⚙️ Controls

| Control | What it does |
|---|---|
| **SAST** (Static Application Security Testing) | Checks source code without running it (Semgrep, SonarQube) |
| **Container image scanning** | Finds vulnerable packages inside images (Trivy) |
| **Temporary build environment** | A new machine each time, destroyed afterwards |
| **Artifact signing** | A digital signature shows who produced it and that it is unchanged (Cosign) |
| **Provenance** | A record of how, where and from what source it was built |
| **SLSA** | A framework of levels for supply chain integrity |

### 💻 Safer Dockerfile

```dockerfile
FROM python:3.12-slim          # small base image means less to attack
WORKDIR /app                   # folder used inside the container
COPY requirements.txt .        # copy the dependency list
RUN pip install --no-cache-dir -r requirements.txt   # install dependencies
COPY app.py .                  # copy only what is needed
RUN useradd --create-home appuser   # create a normal user
USER appuser                   # do not run as root
CMD ["python", "app.py"]       # start the application
```

Never put secrets in a Dockerfile, because they can remain inside the image layers.

### 🔗 Link to cryptography

- **Hashing** answers: *has this file changed?*
- **Digital signature** answers: *did it come from the holder of the trusted key, unchanged?*

---

## 🚀 Deployment Security

### 📖 Definition
**Deployment security** ensures that only verified artifacts reach a correctly configured environment, and that problems are detected and reversed quickly.

### ⚙️ Controls

- **Verify the signature** before deploying.
- **Build once, deploy many:** the same tested artifact moves from test to production.
- **Approvals:** require a reviewer for production.
- **IaC (Infrastructure as Code) scanning:** IaC means defining servers and networks in files. Scan them with Checkov or Trivy for mistakes such as a public S3 bucket or SSH open to everyone.
- **DAST** (Dynamic Application Security Testing): tests the **running** application (OWASP ZAP), usually in staging, a copy of production used for testing.
- **Monitoring and logging:** detect unusual behaviour after release.
- **Rollback:** return quickly to the last good version.

### 🔄 Deployment strategies

| Strategy | How it works | Benefit |
|---|---|---|
| **Rolling** | Replace servers a few at a time | Little or no downtime |
| **Blue-green** | Run two environments and switch traffic | Fast rollback |
| **Canary** | Release to a small group of users first | Limits the damage of a bad release |

---

## 🧩 Putting It All Together

| Stage | Threat | Defence |
|---|---|---|
| Commit | Leaked password, stolen account | Secret scanning, MFA, code review |
| Dependencies | Vulnerable or fake package | SCA, lock files, SBOM |
| Build | Tampered runner or artifact | SAST, temporary runners, signing |
| Deploy | Unapproved or misconfigured release | Signature checks, approvals, IaC scanning |
| Run | Active attack | DAST beforehand, monitoring, rollback |

📌 **Further reading:** the *OWASP Top 10 CI/CD Security Risks* list.

---

## 🧪 Hands-on Practice

Use only your own repository or an authorised lab.

1. Create a small test repository with a simple Python app.
2. Turn on branch protection for `main`.
3. Add a workflow with read-only permissions.
4. Add a **fake** secret (never a real one) and check whether Gitleaks detects it.
5. List an old package version in `requirements.txt` and scan it with `pip-audit`. Do not deploy it.
6. Build a container image and scan it with Trivy.
7. Write down each finding, its risk and the fix.

---

## 🎯 Interview Questions

**1. What is the difference between continuous delivery and continuous deployment?**
Delivery keeps changes ready to release, usually with manual approval. Deployment releases them automatically.

**2. Why is a CI/CD pipeline a valuable target?**
It holds powerful credentials and can push code to production.

**3. A developer pushed an AWS key to GitHub. What do you do first?**
Disable or rotate the key, then investigate its use and clean up.

**4. SAST, DAST and SCA: what is the difference?**
SAST checks your source code, DAST tests the running application, and SCA checks third-party components.

**5. Why pin an action to a commit SHA?**
Tags can be moved to malicious code. In March 2025 this happened to `tj-actions/changed-files`.

**6. What is an SBOM?**
An inventory of the components in a piece of software.

**7. Does a signed artifact guarantee safe code?**
No. It shows origin and integrity. If the build was already compromised, malicious code can be signed too.

---

## ⚡ Quick Revision

- 🔐 **Secure pipelines:** control who can change and run them.
- 🔑 **Secrets:** never hardcode; rotate at once if leaked.
- 📦 **Dependencies:** know what you use and scan it.
- 🔨 **Build:** clean environment, scan, sign.
- 🚀 **Deployment:** verify, approve, monitor, be ready to roll back.
