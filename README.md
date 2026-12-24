<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/profile-header-dark.svg">
    <img src="assets/profile-header-light.svg" alt="Juan Cardesa. Backend and application security. Seville, Spain." width="100%">
  </picture>
</p>

I build backends, APIs and defensive security tools, most of them in Python. I'm finishing my Software Engineering degree in Seville and looking for a **junior backend role**.

I built my first PC at 13 and still like taking things apart to see how they fail.

[Portfolio](https://juancardesa.dev) · [LinkedIn](https://www.linkedin.com/in/juan-cardesa-sosa-a39623258/)

## Projects

### [Secret Scanner CLI](https://github.com/JuanCardesa/secret-scanner-cli)

Deleting an API key from your code leaves it in the Git history. This Python CLI scans a repository or a whole GitHub organization through the API, so you can audit recent commits without cloning anything.

<p>
  <a href="https://github.com/JuanCardesa/secret-scanner-cli">
    <img src="assets/secret-scanner-demo.gif" alt="Terminal recording: a local scan finds four synthetic secrets and prints them redacted" width="100%">
  </a>
</p>

- Regex patterns for 24 providers, plus entropy analysis for tokens with no known format.
- Redacted output as a terminal table, JSON, HTML, or SARIF for GitHub code scanning.
- Runs as a pre-commit hook or a GitHub Action, and can fail a CI build when it finds something.

```bash
pip install cardesa-secret-scanner
```

[Code](https://github.com/JuanCardesa/secret-scanner-cli) · [PyPI](https://pypi.org/project/cardesa-secret-scanner/) · Python, asyncio, pytest

### [PhishLens](https://github.com/JuanCardesa/PhishLens)

A Chrome extension that scores how risky a page looks and lists the reasons. It works offline. An optional FastAPI backend adds PhishTank, TLS certificate and domain age checks, plus a small ML model.

<p>
  <a href="https://github.com/JuanCardesa/PhishLens">
    <img src="assets/phishlens-detection.png" alt="PhishLens rates a cloned PayPal login 95 out of 100 and lists the reasons, on a local demo page" width="100%">
  </a>
</p>

- The backend receives the URL and technical page signals. Passwords, form values and page HTML stay in the browser.
- While recording the demo I saw the ML model push the real PayPal login to "Suspicious". It had learned that any subdomain meant phishing. I rebuilt the dataset and precision fell from 99% to a more honest 78.5%. The [README](https://github.com/JuanCardesa/PhishLens#lessons-learned) has the details.

[Code](https://github.com/JuanCardesa/PhishLens) · [Project site](https://juancardesa.github.io/PhishLens/) · TypeScript, React, FastAPI, scikit-learn, Docker

### [Threat Intel Honeypot](https://github.com/JuanCardesa/Threat-Intel-Honeypot) (in progress)

A Python pipeline that turns logs from a Cowrie SSH/Telnet honeypot into an anonymized dataset and a dashboard of possible MITRE ATT&CK techniques.

<p>
  <a href="https://github.com/JuanCardesa/Threat-Intel-Honeypot">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/honeypot-pipeline-dark.svg">
      <img src="assets/honeypot-pipeline-light.svg" alt="Pipeline: Cowrie, parse and anonymize, SQLite, dashboard with ATT&CK mapping" width="100%">
    </picture>
  </a>
</p>

I have tested it with synthetic samples and a Cowrie capture I generated on my own machine. It has not faced the Internet yet; I want to finish the security checklist first.

[Code](https://github.com/JuanCardesa/Threat-Intel-Honeypot) · Python, pandas, SQLite, Docker

## Stack

- **Backend:** Python, FastAPI, Java, Spring Boot
- **Data:** MySQL, SQLite
- **Testing and delivery:** pytest, Docker, GitHub Actions
- **Frontend:** TypeScript, React

## Contact

If you're hiring for a junior backend role, or want to talk about any of these projects, message me on [LinkedIn](https://www.linkedin.com/in/juan-cardesa-sosa-a39623258/).
