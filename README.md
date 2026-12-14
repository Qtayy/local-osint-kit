# Local OSINT & Passive Recon Playbook

A terminal-first reference for conducting Open Source Intelligence (OSINT) and passive reconnaissance directly from **Linux / Kali Linux**. Running these open-source CLI tools locally prevents target data (corporate emails, domains, usernames, and IPs) from being logged by third-party web-based OSINT platforms—preserving client confidentiality and operational security (OPSEC).

> **Legal Disclaimer:** All tools and workflows documented in this repository are strictly intended for authorized penetration testing engagements, personal digital footprint audits, and defensive threat intelligence. Do not run reconnaissance against systems or individuals without explicit authorization.

---

## Quick Overview

| Tool | Category | Purpose | Installation (Kali / Linux) |
| :--- | :--- | :--- | :--- |
| **`holehe`** | Email OSINT | Checks if an email is registered across 120+ sites without alerting the target. | `pipx install holehe` |
| **`theHarvester`** | Corporate Recon | Gathers corporate emails, subdomains, and public host info from open sources. | Pre-installed on Kali (`apt install theharvester`) |
| **`sherlock`** | Username OSINT | Rapidly hunts down a single username across 400+ social networks and forums. | `sudo apt install sherlock` |
| **`maigret`** | Username OSINT | Deep username enumeration across 2,000+ platforms with HTML/PDF reporting. | `pipx install maigret` |
| **`whois`** | Domain & IP | Queries domain registration, registrar, nameservers, and IP/ASN ownership. | Pre-installed on Kali (`apt install whois`) |
| **`dig`** | DNS Analysis | Inspects A, MX, TXT (SPF/DMARC/SaaS), NS, and reverse DNS (PTR) records. | Pre-installed on Kali (`apt install dnsutils`) |
| **`subfinder`** | Subdomain Enum | Passively discovers subdomains using certificate transparency and public datasets. | `sudo apt install subfinder` |
| **`exiftool`** | Metadata | Extracts author names, software versions, paths, and GPS data from public files. | `sudo apt install libimage-exiftool-perl` |
| **`trufflehog`** | Secret Scanning | Detects and verifies leaked API keys, tokens, and credentials in public Git repos. | Binary release or Docker |

---

## 1. Email & Corporate Footprint

### `holehe`
* **What it does:** Checks whether an email address is registered on platforms such as GitHub, Docker Hub, Adobe, Atlassian, and Instagram by analyzing responses from registration and password-recovery endpoints—without triggering password-reset emails.
* **Usage examples:**
  ```bash
  # Basic email lookup
  holehe target@example.com

  # Show only confirmed hits and export results to CSV
  holehe target@example.com --only-used --csv
  ```

### `theHarvester`
* **What it does:** Collects publicly exposed employee emails, subdomains, and IP ranges associated with a target domain using search engines, certificate logs (`crt.sh`), and passive data sources.
* **Usage examples:**
  ```bash
  # Fast scan using free, no-API-key data sources
  theHarvester -d example.com -b bing,crtsh,duckduckgo,hackertarget

  # Save findings to JSON and XML report files
  theHarvester -d example.com -b crtsh,rapiddns -f report_example
  ```

---

## 2. Username Enumeration

### `sherlock`
* **What it does:** Identifies username reuse across developer portals, forums, and social media sites (e.g., GitHub, GitLab, Reddit, Stack Overflow) to map public accounts tied to a specific handle.
* **Usage examples:**
  ```bash
  # Print only positive matches and write output to a file
  sherlock sample_user --print-found --timeout 5 -o sherlock_results.txt

  # Check multiple handles in a single command
  sherlock handle1 handle2 --print-found
  ```

### `maigret`
* **What it does:** A more comprehensive alternative to Sherlock that checks 2,000+ sites, extracts profile metadata/links, and chains newly discovered handles into structured reports.
* **Usage examples:**
  ```bash
  # Scan the top 500 platforms and generate a visual HTML report
  maigret sample_user --top-sites 500 --html

  # Restrict the search to developer and tech-focused platforms
  maigret sample_user --tags coding,tech
  ```

---

## 3. Domain, DNS & Infrastructure Recon

### `whois`
* **What it does:** Retrieves domain ownership details, registration/expiration dates, nameservers, and IP/ASN hosting allocations.
* **Usage examples:**
  ```bash
  # Query domain registration details
  whois example.com

  # Identify IP block, ISP, and ASN ownership
  whois 192.0.2.1
  ```

### `dig`
* **What it does:** Directly queries DNS records. `TXT` records are particularly valuable during passive recon because they reveal third-party SaaS verification tokens (Google Workspace, Microsoft 365, Slack, Atlassian) along with SPF/DMARC mail policies.
* **Usage examples:**
  ```bash
  # Resolve IPv4 (A) records
  dig example.com A +short

  # Inspect mail servers (MX) and service verification / SPF records (TXT)
  dig example.com MX +short
  dig example.com TXT +short

  # Reverse DNS (PTR) lookup to map an IP back to a hostname
  dig -x 192.0.2.1 +short
  ```

### `subfinder`
* **What it does:** Passively enumerates subdomains (such as `staging.`, `dev.`, `api.`, and `admin.`) from certificate transparency logs and external passive feeds without sending direct traffic to the target host.
* **Usage examples:**
  ```bash
  # Silent passive subdomain enumeration saved to a file
  subfinder -d example.com -silent -o subdomains.txt

  # Broaden coverage across all configured passive sources
  subfinder -d example.com -all -o subdomains_full.txt
  ```

---

## 4. Document Metadata & Secret Leak Discovery

### `exiftool`
* **What it does:** Inspects metadata embedded inside publicly hosted PDFs, invoices, brochures, and images to uncover internal usernames, local directory paths, OS versions, and document-authoring software.
* **Usage examples:**
  ```bash
  # Extract all metadata from a single public document
  exiftool brochure.pdf

  # Batch-scan an entire directory of downloaded assets
  exiftool ./public_docs/
  ```

### `trufflehog`
* **What it does:** Scans public GitHub/GitLab organizations and full commit histories for accidentally committed secrets (AWS, Firebase, Stripe, JWT signing keys) and actively verifies whether discovered credentials are still live.
* **Usage examples:**
  ```bash
  # Scan a public GitHub organization for verified (active) credentials only
  trufflehog github --org=example-org --only-verified

  # Scan the full commit history of a locally cloned repository
  trufflehog git file://./target-repo --only-verified
  ```

---

## Passive Reconnaissance Workflow

Rather than running tools in isolation, chain their outputs in sequence during an authorized engagement:

1. **Map Infrastructure Boundaries:** Use `whois` and `dig TXT/MX` to identify hosting providers, ASN ranges, and external SaaS platforms.
2. **Expand the Attack Surface:** Run `subfinder` to uncover exposed staging, development, and API subdomains.
3. **Harvest Identities:** Gather corporate email patterns and internal usernames via `theHarvester` and public document metadata (`exiftool`).
4. **Trace External Accounts:** Pivot on discovered emails with `holehe` and handles with `sherlock` / `maigret` to locate public GitHub, Postman, or Docker Hub profiles.
5. **Audit Public Code for Leaks:** Run `trufflehog` against discovered public repositories to detect hardcoded credentials or misconfigured environment files.

---

## OPSEC & Safe Usage Notes

* **Avoid third-party web OSINT portals:** Entering client emails, domains, or IPs into "free online OSINT" websites exposes investigation scope to external query logs and can violate NDAs.
* **Isolate execution and outputs:** Run reconnaissance inside a dedicated Kali Linux VM and exclude output artifacts (`*.txt`, `*.csv`, `*.json`, `*.html`, `report_*`) via `.gitignore` so sensitive findings are never pushed to public repositories.
* **Respect rate limits:** Running high-concurrency checks with `holehe` or `maigret` repeatedly from a single IP can trigger temporary rate limits; scope every run strictly to authorized targets.
