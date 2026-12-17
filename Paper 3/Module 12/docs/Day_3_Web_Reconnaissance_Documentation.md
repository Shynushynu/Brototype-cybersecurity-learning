# Day 3 – Web Reconnaissance and Security Header Analysis

## Overview

On Day 3, we developed and tested a Python-based web reconnaissance module. The module sends an HTTP request to a supplied URL, collects basic information from the response, extracts hyperlinks from the returned HTML, and checks for the presence and basic configuration of selected HTTP security headers.

This is a passive reconnaissance and basic header-analysis component. It does not prove that a website is secure or vulnerable.

## Work Completed

### 1. HTTP Request Handling

- Used the `requests` library to send an HTTP GET request.
- Set a request timeout of 10 seconds.
- Added exception handling with `requests.exceptions.RequestException`.
- Returned `None` when a request could not be completed, allowing the program to report a connection failure.

### 2. URL Validation

- Used `urlparse` from `urllib.parse` to inspect the supplied URL.
- Accepted URLs using the `http` or `https` scheme.
- Checked that a hostname was present.
- Added a basic hostname check and port-range check.
- Handled `ValueError` exceptions raised while parsing malformed port values.

**Note:** This is basic input validation, not comprehensive URL or hostname validation. For example, the current check requiring a dot in the hostname can reject valid local hostnames such as `localhost`.

### 3. HTML Page Title Extraction

- Used `BeautifulSoup` with Python's `html.parser`.
- Located the page's `<title>` element.
- Extracted and stripped the title text.
- Returned `None` when the page did not contain a title element.

### 4. Hyperlink Extraction

- Located anchor (`<a>`) elements in the HTML.
- Read each anchor's `href` attribute.
- Used `urljoin` to convert relative links into absolute URLs.
- Kept links using HTTP or HTTPS.
- Used a `set` to remove duplicate links.
- Sorted the final links before returning them.

### 5. HTTP Response Information

The reconnaissance result includes:

- Final response URL (`response.url`)
- HTTP status code
- HTML page title
- `Content-Type` response header
- Extracted hyperlinks
- Security-header analysis results

### 6. Security Header Analysis

Implemented checks for five response headers:

| Header | What the check looks for |
|---|---|
| `Strict-Transport-Security` | Checks for a positive `max-age` directive. |
| `Content-Security-Policy` | Performs basic parsing and checks selected directives. |
| `X-Frame-Options` | Accepts `DENY` and `SAMEORIGIN`. |
| `X-Content-Type-Options` | Checks for the value `nosniff`. |
| `Referrer-Policy` | Checks whether the value matches one of the recognized policy tokens in the code. |

The checks return simple labels such as `PASS`, `FAIL`, `WARNING`, or `MISSING`, depending on the check.

**Important limitations of these checks:**

- A `PASS` means only that the implemented rule passed; it is not a complete security assessment.
- The Content Security Policy check is heuristic and does not evaluate every CSP directive or policy interaction.
- The Referrer-Policy check recognizes `unsafe-url` as a valid token, although it is a less privacy-protective policy.
- A missing header should be investigated in context and does not, by itself, prove a vulnerability.

### 7. Reconnaissance Report

Combined the collected information into a result dictionary and displayed it in a formatted terminal report.

The report is divided into:

1. Target URL and HTTP response information
2. Extracted links
3. Security-header results

## Testing Performed

### Valid website test

Tested the module with:

```text
https://example.com
```

Observed results:

- The request completed successfully.
- The final URL was displayed as `https://example.com/`.
- The response status code was `200`.
- The page title was extracted as `Example Domain`.
- The content type was reported as `text/html; charset=utf-8`.
- No qualifying hyperlinks were listed.
- The five checked security headers were reported as missing in that response.

### Additional tests performed during development

- Invalid URL input was rejected with an appropriate message.
- An unreachable or non-existent domain produced a connection-failure message.
- `https://www.brototype.com/` returned a successful response during testing, and the module extracted page information and links.
- The header checks produced results based on the response headers received during that test.

Test results can change over time because websites and their response configurations can change.

## Libraries and Python Modules Used

- `requests` – sending HTTP requests and reading responses.
- `bs4` (`BeautifulSoup`) – parsing HTML.
- `urllib.parse.urlparse` – parsing and validating URL components.
- `urllib.parse.urljoin` – resolving relative links.
- Python `set` and `sorted` – removing duplicate links and sorting the results.

## Day 3 Outcome

By the end of Day 3, the reconnaissance module could:

- Accept and perform basic validation of an HTTP or HTTPS URL.
- Request a web page and handle common request failures.
- Extract the page title and response metadata.
- Collect and normalize HTTP/HTTPS hyperlinks.
- Check five selected HTTP security headers using basic rules.
- Display the collected information in a structured terminal report.

## Scope and Safety

This module performs a normal HTTP GET request and analyzes the response it receives. It is not a full vulnerability scanner, does not exploit vulnerabilities, and does not establish that a target is secure.

Only test websites and systems that you own or have explicit permission to assess.
