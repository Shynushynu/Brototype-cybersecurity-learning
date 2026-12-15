# 🏗️ Day 2 – Architecture & Project Setup

## 📌 Overview

Day 2 focuses on designing the architecture of the Python-Based Web Application Pentesting Toolkit and preparing the initial project structure.

The main objective is to understand how different components communicate, how scanning modules are organized, and how the application will be developed and maintained.

---

## 📑 Table of Contents

1. [Existing Security Tool Research](#1-existing-security-tool-research)
2. [Technology Stack](#2-technology-stack)
3. [System Architecture](#3-system-architecture)
4. [Scanning Engine Design](#4-scanning-engine-design)
5. [Application Architecture](#5-application-architecture)
6. [Project Folder Structure](#6-project-folder-structure)
7. [GitHub Repository Setup](#7-github-repository-setup)
8. [Key Concepts Learned](#8-key-concepts-learned)
9. [Day 2 Completion](#9-day-2-completion)

---

## 1. Existing Security Tool Research

Before developing our own security toolkit, we researched existing security tools to understand their features and architecture.

### 🔹 OWASP ZAP

- Open-source web application security scanner.
- Automated security scanning.
- HTTP request and response analysis.
- Vulnerability detection.
- API integration.

Website: https://www.zaproxy.org/

### 🔹 Burp Suite

- Web application security testing platform.
- HTTP request interception.
- Request and response analysis.
- Security testing tools.

Website: https://portswigger.net/burp

### 🔹 Nikto

- Web server assessment tool.
- Server configuration checks.
- Detection of potentially dangerous files.
- Server misconfiguration checks.

GitHub: https://github.com/sullo/nikto

### 🎯 Purpose of Research

The objective is not to recreate these tools but to understand:

- How security scanners work.
- How scanning modules are organized.
- How security findings are collected.
- How reports are generated.
- How different components communicate.

---

## 2. Technology Stack

A technology stack is a collection of programming languages, frameworks, libraries, databases, and tools used to develop an application.

### Technologies Selected

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Requests | HTTP communication |
| Flask | Web interface |
| SQLite | Store scan history |
| JSON | Store and export scan results |
| Git | Version control |
| GitHub | Repository hosting |
| OWASP ZAP API | Automated scanning integration |
| hashlib | Cryptographic hashing |

### Framework vs Library

**Library:**
- Provides reusable functions.
- Developers call library functions when needed.
- Example: Requests.

**Framework:**
- Provides a predefined application structure.
- Controls important parts of the application workflow.
- Example: Flask.

### Requests Library

The Requests library allows Python applications to communicate with web servers using HTTP.

Example:

```python
import requests

response = requests.get("https://example.com")

print(response.status_code)

for name, value in response.headers.items():
    print(name, value)
```

**Explanation:**

- `requests.get()` sends an HTTP GET request.
- `response.status_code` retrieves the HTTP status code.
- `response.headers` contains HTTP response headers.
- `.items()` allows us to iterate through header names and values.

---

## 3. System Architecture

### What is System Architecture?

System architecture is the overall design of an application.

It describes:

- Application components.
- Responsibilities of each component.
- Communication between components.
- Information flow throughout the application.

### Our Toolkit Architecture

```text
                  USER
                    |
                    v
             INTERFACE LAYER
              /          \
             CLI        Flask
              \          /
                    |
                    v
                CONTROLLER
                    |
                    v
              SCANNING ENGINE
                    |
          +---------+----------+
          |         |          |
          v         v          v
       Headers    SSL       Path Discovery
       Scanner   Checker      Module
          |
          v
       Cookie Analyzer
                    |
                    v
             RESULTS COLLECTION
                    |
                    v
             REPORTING MODULE
                    |
                    v
             STORAGE (SQLite)
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| Interface | Interacts with the user |
| Controller | Receives requests and validates input |
| Scanning Engine | Coordinates scanning modules |
| Scanning Modules | Perform individual security checks |
| Reporting | Organizes and generates reports |
| Storage | Stores scan history |

### Controller vs Scanning Engine

**Controller:**

- Receives requests from the interface.
- Validates user input.
- Initiates scanning operations.
- Returns results to the interface.

**Scanning Engine:**

- Coordinates scanning modules.
- Executes selected modules.
- Collects scanning results.
- Passes results to the reporting system.

---

## 4. Scanning Engine Design

### What is a Scanning Engine?

A scanning engine is the central component responsible for coordinating different scanning modules.

It does not need to perform every security check itself. Instead, it manages the modules responsible for individual checks.

### Scanning Engine Workflow

1. Receives a scan request from the Controller.
2. Identifies the selected scanning modules.
3. Executes the modules.
4. Collects their findings.
5. Passes the results to the Reporting Module.

### Communication Between Python Modules

Python modules can communicate through functions and return values.

Example:

**ssl_checker.py**

```python
def check_ssl():
    findings = []

    # Perform SSL/TLS checks

    return findings
```

**engine.py**

```python
from ssl_checker import check_ssl

results = check_ssl()

print(results)
```

The scanning module performs its checks and returns the findings to the engine.

### Return vs Print

| return | print() |
|---|---|
| Sends data back to the caller | Displays information |
| Can be stored in variables | Does not return the displayed data |
| Can be processed further | Mainly used for output |

### Standardized Results

All scanning modules should follow a common result structure.

Example:

```python
finding = {
    "module": "SSL Checker",
    "issue": "Certificate verification failed",
    "severity": "High",
    "description": "Certificate validation was unsuccessful"
}
```

Using a common structure makes it easier for the engine to collect findings and generate reports.

---

## 5. Application Architecture

Our toolkit will support two different interfaces.

### 5.1 CLI – Command-Line Interface

Users interact with the application through terminal commands.

Example:

```bash
python main.py
```

Advantages:

- Terminal-based interaction.
- Useful for automation.
- Suitable for command-line workflows.

### 5.2 Flask Web Interface

Users interact with the application through a browser.

Planned features:

- URL input field.
- Scan button.
- Results dashboard.
- Report viewing.

### Shared Scanning Engine

Both interfaces will use the same scanning engine.

```text
          CLI              Flask
           |                 |
           +--------+--------+
                    |
                    v
             SHARED CONTROLLER
                    |
                    v
             SCANNING ENGINE
                    |
                    v
             SCANNING MODULES
                    |
                    v
              REPORTING
```

### Why Use a Shared Engine?

If we maintain separate scanning engines for CLI and Flask, we may need to implement the same changes twice.

Using one shared engine provides:

- Less duplicated code.
- Easier maintenance.
- Consistent scanning results.
- Easier debugging.

### Separation of Concerns

Separation of concerns means giving different components different responsibilities.

| Component | Responsibility |
|---|---|
| CLI | Terminal interaction |
| Flask | Browser interaction |
| Controller | Request handling and validation |
| Engine | Scan coordination |
| Scanners | Security checks |
| Reporter | Report generation |

---

## 6. Project Folder Structure

A well-organized directory structure makes an application easier to understand, maintain, test, and extend.

### Proposed Structure

```text
Python-Web-Pentesting-Toolkit/
│
├── config/
│
├── reports/
│
├── src/
│   ├── core/
│   │   ├── controller.py
│   │   └── engine.py
│   │
│   ├── interfaces/
│   │   ├── cli.py
│   │   └── web.py
│   │
│   ├── reporting/
│   │   └── report_generator.py
│   │
│   ├── scanners/
│   │   ├── headers.py
│   │   ├── ssl_checker.py
│   │   ├── path_discovery.py
│   │   └── cookie_analyzer.py
│   │
│   └── utils/
│       └── hashing.py
│
├── tests/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

### Folder Responsibilities

| Folder/File | Responsibility |
|---|---|
| `core/` | Controller and scanning engine |
| `interfaces/` | CLI and Flask interfaces |
| `reporting/` | Report generation |
| `scanners/` | Individual scanning modules |
| `utils/` | Reusable helper functions |
| `tests/` | Automated tests |
| `reports/` | Generated reports |
| `config/` | Application configuration |
| `main.py` | Application entry point |
| `requirements.txt` | Python dependencies |
| `README.md` | Project documentation |
| `.gitignore` | Files Git should ignore |

### Individual Scanning Modules

| Module | Responsibility |
|---|---|
| `headers.py` | HTTP security header checks |
| `ssl_checker.py` | SSL/TLS configuration checks |
| `path_discovery.py` | Authorized endpoint discovery |
| `cookie_analyzer.py` | Cookie security checks |

### Hashing Utility

We also included `hashing.py` inside `utils/`.

It will use Python's built-in `hashlib` library.

Planned purposes:

- Generate SHA-256 hashes.
- Verify report integrity.
- Detect unexpected modifications to stored files.

Hashing is a supporting utility rather than a separate vulnerability scanner.

### Important Software Engineering Concept: Single Responsibility Principle (SRP)

The Single Responsibility Principle means that a module or class should have one clear responsibility.

For example:

- `headers.py` handles HTTP header checks.
- `ssl_checker.py` handles SSL/TLS checks.
- `cookie_analyzer.py` handles cookie checks.

This prevents unrelated functionality from being mixed together.

---

## 7. GitHub Repository Setup

We created a GitHub repository and cloned it into Visual Studio Code.

### Repository Details

| Property | Value |
|---|---|
| Repository Name | Python-Web-Pentesting-Toolkit |
| Language | Python |
| Repository Visibility | Public |
| Development Environment | VS Code |

### Git Commands Used

**1. Check repository status**

```bash
git status
```

**2. Stage project files**

```bash
git add .
```

**3. Commit changes**

```bash
git commit -m "Create initial project architecture"
```

**4. Push changes to GitHub**

```bash
git push origin main
```

### Purpose of Git Commands

| Command | Purpose |
|---|---|
| `git status` | Check repository changes |
| `git add .` | Stage changes |
| `git commit` | Save a local snapshot |
| `git push` | Upload commits to GitHub |

---

## 8. Key Concepts Learned

| Concept | Meaning |
|---|---|
| System Architecture | Overall application design |
| Modularity | Dividing an application into smaller modules |
| Maintainability | Making code easier to update and debug |
| Loose Coupling | Reducing unnecessary dependencies between components |
| Controller | Handles incoming requests and coordinates application operations |
| Scanning Engine | Manages scanning modules |
| Return Values | Send information back from functions |
| Standardized Results | Common format for module findings |
| Separation of Concerns | Different components have different responsibilities |
| Code Reusability | Reusing existing code |
| Single Responsibility Principle | One clear responsibility per module or class |
| Entry Point | Starting point of application execution |
| Technology Stack | Collection of technologies used to build an application |

---

## 9. Day 2 Completion

### ✅ Completed Tasks

- [x] Researched existing security tools.
- [x] Selected the technology stack.
- [x] Designed the system architecture.
- [x] Designed the scanning engine workflow.
- [x] Planned CLI and Flask interfaces.
- [x] Designed the project folder structure.
- [x] Created the GitHub repository.
- [x] Cloned the repository into VS Code.
- [x] Created the initial project folders and Python files.
- [x] Added the initial project structure to GitHub.

### 🎯 Final Outcome

The initial architecture and project structure of the Python-Based Web Application Pentesting Toolkit have been established.

The project is now ready for the core development phase.

---

**Next: Day 3 – Core Development**

We will begin implementing the Controller, Scanning Engine, and their communication with individual scanning modules.

🚀 *Plan first. Design properly. Develop securely.*
