~~~
Web-Pentesting-Toolkit/
│
├── scanner/                       # Main scanning engine
│   ├── __init__.py
│   ├── engine.py                  # Coordinates scanning modules
│   ├── controller.py              # Controls scan execution
│   ├── scope.py                   # Target and scope validation
│   │
│   ├── modules/                   # Individual security scanners
│   │   ├── __init__.py
│   │   ├── reconnaissance.py      # Website information
│   │   ├── headers.py             # HTTP security headers
│   │   ├── tls.py                 # SSL/TLS checks
│   │   ├── misconfiguration.py    # Configuration weaknesses
│   │   ├── path_discovery.py      # Website path discovery
│   │   └── owasp_checks.py        # Selected OWASP checks
│   │
│   ├── integrations/              # External security tools
│   │   ├── __init__.py
│   │   └── zap.py                 # OWASP ZAP integration
│   │
│   └── reporting/                 # Finding and report management
│       ├── __init__.py
│       ├── findings.py            # Common finding format
│       ├── json_report.py         # JSON report generation
│       └── html_report.py         # HTML report generation
│
├── cli/                           # Command-line interface
│   ├── __init__.py
│   └── main.py
│
├── dashboard/                     # Flask web dashboard
│   ├── __init__.py
│   ├── app.py
│   ├── routes.py
│   │
│   ├── templates/                 # HTML pages
│   │   ├── index.html
│   │   ├── results.html
│   │   ├── paths.html
│   │   └── vulnerabilities.html
│   │
│   └── static/                    # CSS and JavaScript
│       ├── css/
│       │   └── style.css
│       └── js/
│           └── dashboard.js
│
├── config/
│   └── settings.py                # Scanner configuration
│
├── tests/                         # Testing
│   ├── test_headers.py
│   ├── test_recon.py
│   ├── test_tls.py
│   ├── test_paths.py
│   └── test_reporting.py
│
├── reports/                       # Generated reports
│
├── docs/                          # Project documentation
│   ├── planning_report.md
│   ├── architecture.md
│   └── final_report.md
│
├── requirements.txt               # Python dependencies
├── .gitignore
├── README.md
└── main.py                        # Main application entry point
~~~
