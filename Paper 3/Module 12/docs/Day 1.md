# 🛡️ Python-Based Web Application Pentesting Toolkit

## 1. Project Introduction

Web application security is an important part of cybersecurity. Web applications may contain vulnerabilities and security misconfigurations that expose sensitive information or allow unauthorized access.

Manually identifying these weaknesses can be time-consuming and may require multiple security tools.

This project aims to develop a Python-based Web Application Pentesting Toolkit that automates selected security assessments and presents understandable security findings through a Command-Line Interface (CLI) and a Flask-based web dashboard.

The toolkit will provide a centralized scanning engine, multiple scanning modules, and structured security reports.

## 2. Problem Statement

Identifying security vulnerabilities in web applications manually can require significant time and technical knowledge. Using multiple independent security tools can also make it difficult to organize and understand assessment results.

Therefore, a Python-based toolkit is proposed to automate selected security checks, organize detected findings, classify their severity, and generate detailed security assessment reports.

## 3. Project Objectives

1. Develop a centralized Python scanning engine to perform selected automated security assessments on authorized web applications.
2. Develop a Flask dashboard that allows users to enter a target URL, select scanning modules, and view scan results.
3. Provide a CLI interface for users who prefer terminal-based interaction.
4. Identify potential vulnerabilities and security misconfigurations.
5. Generate detailed security reports containing descriptions, evidence, severity classifications, and CVSS scores where applicable.
6. Integrate OWASP ZAP to obtain additional passive security assessment findings.

## 4. Proposed Solution

The proposed toolkit will use a modular architecture in which each scanning module performs a specific security assessment.

The scanning engine will coordinate the modules and collect their findings in a standardized format.

Users will interact with the toolkit through two interfaces:

- **CLI:** Allows users to initiate scans and generate reports through the terminal.
- **Flask Dashboard:** Provides a graphical interface to configure scans, view findings, explore discovered paths, and download reports.

Both interfaces will use the same centralized scanning engine to avoid duplicated detection logic.

## 5. Project Scope

The first version will focus on selected security assessment capabilities.

### Included Features

1. Website reconnaissance.
2. HTTP security header analysis.
3. SSL/TLS certificate checks.
4. Security misconfiguration detection.
5. Cookie security attribute checks.
6. Path discovery.
7. Selected OWASP-related security checks.
8. OWASP ZAP passive scanning integration.
9. JSON and HTML report generation.
10. CLI and Flask dashboard interfaces.

### Scanning Modes

**Automatic Scan**

- User enters an authorized target URL.
- All supported scanning modules are executed.
- Path Discovery is enabled by default.
- Optional wordlist-based discovery remains disabled by default.

**Manual Scan**

- User enters an authorized target URL.
- User selects the required scanning modules.
- Path Discovery can be enabled or disabled.
- The selected modules are executed.

Both modes will follow the same security and request restrictions.

### Path Discovery

Path Discovery will be implemented as a separate scanning module.

It will use two methods:

1. **Link Crawling:** Extracts links from accessible HTML pages using Requests and BeautifulSoup.
2. **Wordlist-Based Discovery:** Checks a small, controlled predefined list of paths when explicitly enabled.

The dashboard will have a dedicated Path Discovery tab.

It will display:

- Discovered paths.
- HTTP response status.
- Accessibility classification.
- Response details such as headers and content type.

Possible classifications include:

- Accessible
- Access Denied
- Redirected
- Not Found
- Error

Confirmed nonexistent paths will be excluded from the normal discovery results. Responses that may represent soft 404 pages will be treated cautiously.

## 6. Functional Requirements

The toolkit should provide the following functionalities:

| ID | Functional Requirement |
|---|---|
| FR-01 | Accept a target web application URL. |
| FR-02 | Validate the submitted target URL. |
| FR-03 | Provide automatic and manual scanning modes. |
| FR-04 | Allow users to select individual scanning modules. |
| FR-05 | Perform automated security assessments. |
| FR-06 | Identify potential vulnerabilities and misconfigurations. |
| FR-07 | Display finding descriptions, evidence, and severity classifications. |
| FR-08 | Provide CVSS scores where applicable and supported by reliable data. |
| FR-09 | Generate JSON and HTML reports. |
| FR-10 | Provide CLI and Flask dashboard interfaces. |
| FR-11 | Discover accessible website paths. |
| FR-12 | Provide a separate Path Discovery dashboard tab. |
| FR-13 | Allow optional wordlist-based path discovery. |
| FR-14 | Display detailed information about discovered paths. |
| FR-15 | Integrate OWASP ZAP passive scan findings. |

## 7. Non-Functional Requirements

Non-functional requirements define how safely, reliably, and efficiently the toolkit should operate.

### 7.1 Security

- Only scan authorized targets.
- Validate target URLs before scanning.
- Restrict scanning to the approved scope.
- Validate redirects before following them.
- Prevent user-supplied URLs from accessing local or internal resources.
- Apply request limits and rate limiting.
- Avoid destructive security testing.

### 7.2 Performance

- Use reasonable request timeouts.
- Limit the number of requests.
- Avoid unnecessary repeated requests.
- Keep scanning operations within configured limits.

### 7.3 Reliability

- Handle connection errors and request timeouts.
- Retry failed requests once where appropriate.
- Continue independent scanning modules after individual failures.
- Display meaningful error messages.

### 7.4 Usability

- Provide a simple dashboard.
- Display findings in an understandable format.
- Organize findings by severity.
- Provide downloadable reports.
- Allow users to correct invalid target URLs.

## 8. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Requests | HTTP communication |
| BeautifulSoup | HTML parsing and link extraction |
| Flask | Web dashboard |
| HTML | Dashboard structure |
| CSS | Dashboard styling |
| JavaScript | Dashboard interactions |
| SSL and Socket | TLS and certificate-related checks |
| OWASP ZAP | Passive web application security scanning |
| Docker | Running OWASP ZAP |
| JSON | Structured findings and reports |
| Git | Version control |
| GitHub | Source code hosting |

## 9. System Architecture

The toolkit will follow a centralized scanning engine architecture.

### Main Components

**1. CLI Interface**

- Accepts target URLs and scan options.
- Starts scans through the controller.
- Displays results in the terminal.

**2. Flask Dashboard**

- Accepts user input.
- Provides automatic and manual scan modes.
- Displays scan results.
- Provides separate Path Discovery, Vulnerabilities, and Reports tabs.

**3. Controller**

- Validates target URLs and scan configurations.
- Enforces approved scanning scope.
- Passes valid scan requests to the engine.

**4. Scanning Engine**

- Coordinates scanning modules.
- Executes selected modules.
- Collects standardized findings.
- Handles module execution and errors.

**5. Scanning Modules**

Each module performs a specific security assessment.

**6. Reporting Module**

- Organizes findings.
- Generates JSON reports.
- Generates HTML reports.

### Proposed Folder Structure

```text
Web-Pentesting-Toolkit/
│
├── scanner/
│   ├── __init__.py
│   ├── engine.py
│   ├── controller.py
│   ├── scope.py
│   │
│   ├── modules/
│   │   ├── __init__.py
│   │   ├── reconnaissance.py
│   │   ├── headers.py
│   │   ├── tls.py
│   │   ├── misconfiguration.py
│   │   ├── path_discovery.py
│   │   └── owasp_checks.py
│   │
│   ├── integrations/
│   │   ├── __init__.py
│   │   └── zap.py
│   │
│   └── reporting/
│       ├── findings.py
│       ├── json_report.py
│       └── html_report.py
│
├── cli/
│   ├── __init__.py
│   └── main.py
│
├── dashboard/
│   ├── __init__.py
│   ├── app.py
│   ├── routes.py
│   │
│   ├── templates/
│   │   ├── index.html
│   │   ├── results.html
│   │   ├── paths.html
│   │   └── vulnerabilities.html
│   │
│   └── static/
│       ├── css/
│       │   └── style.css
│       └── js/
│           └── dashboard.js
│
├── config/
│   └── settings.py
│
├── tests/
│   ├── test_headers.py
│   ├── test_recon.py
│   ├── test_tls.py
│   ├── test_paths.py
│   └── test_reporting.py
│
├── reports/
├── docs/
│   └── planning_report.md
│
├── requirements.txt
├── .gitignore
├── README.md
└── main.py
```

*This is the proposed initial structure. It may be adjusted during implementation.*

## 10. Working Methodology

The project will follow a modular and incremental development approach.

The development process will include:

1. Requirements analysis.
2. Research and architecture design.
3. Individual scanning module development.
4. Integration of scanning modules.
5. CLI and Flask dashboard development.
6. Testing and debugging.
7. Documentation and deployment preparation.

Each module will be developed and tested independently before being integrated into the central scanning engine.

## 11. Security Assessment Modules

### 11.1 Website Reconnaissance

Collect basic information about the target application:

- HTTP status code.
- Page title.
- Server information.
- Technology-related response information.
- Response headers.
- Accessible in-scope links.

### 11.2 HTTP Security Headers

Analyze selected HTTP security headers:

- Content-Security-Policy.
- Strict-Transport-Security.
- X-Content-Type-Options.
- X-Frame-Options.
- Referrer-Policy.

### 11.3 SSL/TLS Assessment

Perform selected certificate and TLS checks:

- Certificate validity.
- Certificate expiration.
- Hostname verification.
- Certificate issuer.
- Negotiated TLS protocol observations.

### 11.4 Security Misconfiguration

Check selected indicators such as:

- Information disclosure.
- Server information exposure.
- Cookie security attributes.
- Directory listing indicators.
- Selected configuration weaknesses.

### 11.5 Selected OWASP-Related Checks

Focus on observable indicators and supported passive findings from selected OWASP categories:

- A01: Broken Access Control.
- A02: Security Misconfiguration.
- A04: Cryptographic Failures.
- A05: Injection.
- A07: Authentication Failures.
- A09: Security Logging and Monitoring Failures.

These checks will not claim to prove vulnerabilities that require authenticated, role-aware, or manual testing.

## 12. OWASP ZAP Integration Plan

OWASP ZAP will be integrated to provide additional passive security assessment capabilities.

The initial implementation will use:

- Docker.
- OWASP ZAP Baseline Scan.
- Passive scanning.
- Time-limited crawling.
- JSON output.

The toolkit will import ZAP findings and normalize them into its common finding format.

ZAP risk classifications and CVSS scores will be treated separately. CVSS scores will only be included when supported by reliable vulnerability data.

## 13. Expected Outputs

The toolkit is expected to provide:

1. Security assessment results through the CLI.
2. A Flask dashboard for scan management.
3. A separate Path Discovery results tab.
4. Vulnerability findings with severity classifications.
5. JSON security reports.
6. HTML security reports.
7. Evidence and remediation suggestions for identified findings.

### Severity Classification

| Severity | CVSS v3.1 Score |
|---|---:|
| Critical | 9.0–10.0 |
| High | 7.0–8.9 |
| Medium | 4.0–6.9 |
| Low | 0.1–3.9 |
| None | 0.0 |

Scores will not be assigned arbitrarily. Findings without sufficient CVSS data will retain their source risk classification or be marked as not scored.

## 14. Project Limitations

The first version will not guarantee detection of every possible web application vulnerability.

The following areas may require more advanced or manual testing:

- Complex SQL Injection vulnerabilities.
- Broken Access Control requiring multiple user roles.
- Authentication and session weaknesses.
- Business logic vulnerabilities.
- Advanced JavaScript-based application crawling.
- Complex authenticated application testing.

The toolkit will focus on selected security checks and clearly communicate its limitations.

All assessments must be conducted against owned applications, explicitly authorized targets, or controlled security testing environments.

## 15. Day 1 – Planning Progress

The following planning activities have been discussed and defined:

- Project introduction.
- Problem statement.
- Project objectives.
- Functional requirements.
- Non-functional requirements.
- Project scope and limitations.
- Proposed technology stack.
- Initial system architecture.
- Scanning module responsibilities.
- CLI and Flask interface design.
- Initial project folder structure.
- Seven-day development roadmap.

## 16. Seven-Day Development Roadmap

| Day | Activities |
|---|---|
| Day 1 | Requirements and Planning |
| Day 2 | Research and Architecture |
| Day 3 | Reconnaissance and HTTP Headers |
| Day 4 | SSL/TLS and Security Misconfiguration |
| Day 5 | OWASP and ZAP Integration |
| Day 6 | CLI and Flask Dashboard |
| Day 7 | Testing, Documentation and Completion |

### Day 2 – Research and Architecture

Planned activities:

1. Research existing security tools.
2. Finalize the technology stack.
3. Study required Python libraries.
4. Finalize system architecture.
5. Understand scanning engine design.
6. Finalize CLI and Flask architecture.
7. Review the project folder structure.
8. Create the GitHub repository.
9. Initialize the local project and connect it to GitHub.

---

**End of Day 1 Planning Report**

**Project:** Python-Based Web Application Pentesting Toolkit  
**Primary Language:** Python  
**Interfaces:** CLI and Flask Dashboard  
**Development Approach:** Modular Architecture
