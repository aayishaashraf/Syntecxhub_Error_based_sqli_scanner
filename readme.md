
#  Advanced SQL Injection & Form Scanner

A specialized security auditing tool developed in Python to identify **Error-Based SQL Injection (SQLi)** vulnerabilities. This scanner automates the process of probing web parameters and HTML forms for database logic flaws.

---

##  Project Architecture

This tool operates as a **Fuzzer**, systematically injecting malicious payloads into web inputs to trigger "Verbose Error Messages" from the back-end database. 

- **Heuristic Form Discovery:** Uses `BeautifulSoup4` to parse the Document Object Model (DOM) and map out all `<form>` elements, including hidden fields and submission methods (GET/POST).
- **Signature-Based Detection:** Cross-references server responses against a library of known database error strings (MySQL, PostgreSQL, Oracle, SQLite).
- **Automated Payload Injection:** Tests common SQL bypass and escape patterns, including single-quotes, double-quotes, and tautologies (e.g., `OR 1=1`).

---

##  Key Features

- **Dual-Mode Scanning:** Probes both URL parameters and complex HTML forms simultaneously.
- **Protocol Versatility:** Supports testing for both `GET` and `POST` request methods.
- **Intelligent Rate-Limiting:** Integrated 500ms delay between requests to ensure system stability and mimic human-like interaction.
- **Comprehensive Error Library:** Detects over 10 different database-specific error signatures.
- **Persistent Logging:** Automatically generates a `sqli_report.txt` file detailing every confirmed vulnerability found.

---

##  Installation & Usage

### 1. Requirements
Ensure you have Python 3.10+ and the following libraries installed:
```bash
pip install requests beautifulsoup4
```

### 2. Running the Scanner
Execute the script and provide the target URL when prompted:
```bash
python sqli_scanner.py
```

---

##  Validated Environment (Lab Setup)

For portfolio verification, this tool was tested against a local instance of **DVWA (Damn Vulnerable Web Application)**:
- **Target:** `http://localhost/dvwa/vulnerabilities/sqli/`
- **Security Level:** Set to `Low` to allow for verbose error reporting.
- **Result:** Successfully identified 100% of injected SQLi payloads by catching MySQL syntax error strings in the HTTP response.

---

##  Tech Stack
- **Language:** Python 3
- **Web Scraping:** `BeautifulSoup4`
- **Networking:** `Requests`
- **Logic:** Regular Expression matching and String Analysis

---

##  Ethical Disclosure
**Strictly for Educational Use.** This tool is designed for security research and authorized penetration testing only. Running this scanner against systems without explicit, written permission is illegal and unethical. The author assumes no liability for misuse of this software.
