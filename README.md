# 🛡️ Lab 4 — Active Footprinting & Reconnaissance

**Name:** [Your Name]
**Class:** [Your Class/Group]
**Course:** IKB21403 Vulnerability Analysis
**Submission Date:** 6 December 2026

---

## 🎯 Target (Victim) Setup

| Item | Detail |
|---|---|
| Application | OWASP Juice Shop |
| Version | v20.5.0 (node22, win32_x64 release build) |
| Deployment | Run locally on the attacker's own machine via the official pre-built Windows release — not a shared/public instance |
| URL | `http://localhost:3000` |
| Nature of target | Intentionally vulnerable e-commerce web application, built and maintained by OWASP specifically for legal security-testing and training |

> ⚠️ This is an official OWASP training project. No real users, data, or production systems were involved. All reconnaissance was performed against a locally hosted, self-controlled instance.

The release was downloaded and extracted entirely from Windows Command Prompt (no browser), using a PowerShell one-liner to pull the latest Windows build directly from the GitHub Releases API, then `Expand-Archive` to unzip it:

![Downloading Juice Shop via cmd/PowerShell](evidence/00-download-via-cmd.png)

The application was then started with `npm start` from inside the extracted folder, confirming it initialized correctly and began listening on port 3000:

![Juice Shop server startup log](evidence/02-server-startup.png)

Finally, the application was confirmed reachable and functioning in the browser:

![Juice Shop homepage running at localhost:3000](evidence/03-target-running.png)

---

## 💻 Attacker (Own Host) Setup

| Item | Detail |
|---|---|
| OS | Windows (laptop) |
| Interface | Command Prompt (`cmd`) |
| Tools used | `ping`, `Nmap 7.992`, `curl` (built into Windows), Google Chrome (manual endpoint checks) |
| Network | Local only — all traffic stayed on `localhost` (127.0.0.1); no external network exposure |

---

## 🔍 Active Footprinting Activities

### Activity 1 — Host/Target Verification (`ping`)

**Command:**
```
ping localhost
```

**Purpose:** Before any scanning, confirm the target machine is live and reachable on the network. This is the first step of any footprinting exercise — there is no point scanning a target that isn't actually up.

**Result:** 4 of 4 packets received, 0% packet loss, sub-millisecond response time — confirming the target is live.

![Ping localhost result](evidence/01-ping.png)

---

### Activity 2 — Port Scanning (`nmap -p-`)

**Command:**
```
nmap -p- localhost
```

**Purpose:** A full TCP port scan (all 65,535 ports) identifies every open door into the target machine, not just the ones we already expect. This is the core of active footprinting — mapping the attack surface before deciding where to dig further.

**Result:** Port **3000/tcp** was found **open**, along with several other locally-running services (135, 445, 5040, etc. — standard Windows services unrelated to the target application). Nmap tentatively labeled port 3000 as `ppp`, which is simply its best guess from a generic port-to-service table — not yet confirmed.

![Nmap full port scan result](evidence/05-portscan.png)

---

### Activity 3 — Service & Version Detection (`nmap -sV`)

**Command:**
```
nmap -sV -p 3000 localhost
```

**Purpose:** Once a port is known to be open, version detection attempts to fingerprint exactly *what* is running on it (web server, framework, version) by analyzing how it responds to specific probes.

**Result:** Nmap returned `ppp?` — the question mark indicates **low confidence**; its built-in signature database could not confidently match Juice Shop's custom HTTP responses to a known service fingerprint. This is a realistic outcome in footprinting: automated tools do not always succeed, which is exactly why manual follow-up (Activity 4) is necessary.

![Nmap service/version detection result](evidence/06-service-version.png)

Tool version used for this scan, for reproducibility:

![Nmap version](evidence/04-nmap-version.png)

---

### Activity 4 — Banner Grabbing & HTTP Header Analysis (`curl -I`)

**Command:**
```
curl -I http://localhost:3000
```

**Purpose:** Where automated version detection is inconclusive, directly inspecting HTTP response headers often reveals backend technology, security posture, and sometimes even hidden application routes — all without sending a single exploit payload.

**Result:** The response included a non-standard custom header:
```
X-Recruiting: /#/jobs
```
This single header leaks the existence of a hidden page (`/#/jobs`) that is not linked anywhere in the visible UI — a direct information-disclosure finding purely from passive header inspection. The response also confirmed caching, CORS, and security headers in use (`Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`).

![HTTP response headers from curl -I](evidence/07-headers.png)

---

### Activity 5 — Directory & Endpoint Enumeration

**Commands / URLs checked:**
```
http://localhost:3000/robots.txt
http://localhost:3000/.well-known/security.txt
http://localhost:3000/ftp/
```

**Purpose:** Many applications expose metadata files and directories intended for search engines, security researchers, or internal tooling — but these same files are a direct roadmap for an attacker doing reconnaissance.

**Finding A — `robots.txt` discloses a hidden path:**
```
User-agent: *
Disallow: /ftp
```
Ironically, telling search engine crawlers *not* to index `/ftp` is itself a disclosure — it tells any human or tool reading the file exactly where something is being hidden.

![robots.txt contents](evidence/09-robots-txt.png)

**Finding B — `security.txt` discloses further hidden paths:**
```
Acknowledgements: /#/score-board
Hiring: /#/jobs
```
This confirms the `/#/jobs` path already found via the `X-Recruiting` header (Activity 4), and additionally reveals a hidden internal `/#/score-board` page not linked from the normal site navigation.

![security.txt contents](evidence/10-security-txt.png)

**Finding C — `/ftp/` is an exposed, browsable directory listing containing sensitive-looking files**, including:
- `incident-support.kdbx` — a KeePass password database file
- `coupons_2013.md.bak`, `package.json.bak`, `package-lock.json.bak` — backup files that can leak source/config data
- `announcement_encrypted.md`, `acquisitions.md`, `legal.md` — internal-looking documents
- `encrypt.pyc`, `suspicious_errors.yml`, `eastere.gg`

Directory listing being enabled at all is a misconfiguration — it lets an attacker browse the entire folder structure instead of having to guess filenames one at a time.

![Exposed /ftp/ directory listing](evidence/08-ftp-directory-listing.png)

---

## 📊 Analysis & Interpretation

None of the five activities above involved exploiting a vulnerability — no payloads, no injected code, no authentication bypass. Every finding came from the application simply **responding normally** to ordinary reconnaissance requests. That is the point of active footprinting: before any attack is attempted, a well-run exercise like this already hands an attacker a working map of the target — open ports, the technology stack, hidden routes, and a folder of exposed internal files.

Chained together, these findings tell a coherent story: the `robots.txt` and `security.txt` files both independently pointed to the same `/ftp/` and `/jobs` paths that header inspection also revealed, and following that lead led directly to a fully browsable directory of sensitive files. In a real engagement, this reconnaissance phase alone — with zero exploitation — would already justify flagging the target for urgent remediation before even starting the exploitation phase.

| Finding | Category | Risk | Suggested Fix |
|---|---|---|---|
| Open port 3000 identified via full scan | Attack Surface Mapping | Informational | Restrict access via firewall rules to only required hosts/ports |
| Inconclusive service fingerprint | N/A (tooling limitation) | — | N/A — noted for completeness |
| `X-Recruiting` custom header leaks hidden route | Information Disclosure | Low–Medium | Remove non-essential custom headers from production responses |
| `robots.txt` / `security.txt` disclose hidden paths | Information Disclosure | Medium | Avoid referencing sensitive paths in files meant to be publicly readable |
| `/ftp/` directory listing exposed with sensitive files | Sensitive Data Exposure / Security Misconfiguration | High | Disable directory listing on the web server; remove sensitive files from any web-accessible path |

---

## 🚧 Limitations

- Reconnaissance was performed against a local instance only; results reflect this specific version (v20.5.0) and may differ on other deployments.
- Nmap's service/version detection (Activity 3) returned a low-confidence, unconfirmed result (`ppp?`) rather than a definitive match — a known limitation of signature-based fingerprinting against applications with non-standard HTTP responses.
- Testing was limited to passive/non-intrusive reconnaissance techniques (scanning, header inspection, public file/endpoint checks); no automated directory brute-forcing tool (e.g. gobuster, dirb) was run due to time constraints, though manual checks of likely paths were sufficient to surface high-value findings.
- No actual exploitation of discovered files (e.g. attempting to open `incident-support.kdbx`) was performed, as this falls outside the scope of a footprinting exercise.

---

## 📁 Repository Structure

```
.
├── README.md
└── evidence/
    ├── 00-download-via-cmd.png
    ├── 01-ping.png
    ├── 02-server-startup.png
    ├── 03-target-running.png
    ├── 04-nmap-version.png
    ├── 05-portscan.png
    ├── 06-service-version.png
    ├── 07-headers.png
    ├── 08-ftp-directory-listing.png
    ├── 09-robots-txt.png
    └── 10-security-txt.png
```

---

## ⚖️ Ethical Note

All reconnaissance in this report was conducted against OWASP Juice Shop, an application explicitly designed and distributed by OWASP for security training purposes, running locally on the tester's own machine. No unauthorized systems, real user data, or production environments were accessed at any point.
