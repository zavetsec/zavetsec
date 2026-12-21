<div align="center">
  <img src="zavetsec_banner.png" alt="ZavetSec"/>
</div>

<div align="center">

**Anonymous purple-team toolsmith. Single-file tooling and references for air-gapped, incident-response and hardened environments: defense built on understanding offense.**

`No install. No dependencies. No agents. No telemetry.`

![](https://img.shields.io/badge/team-Purple%20%28Red%20%2B%20Blue%29-00ff88?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/discipline-SOC%20%2F%20DFIR%20%2F%20Hardening-00ff88?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/stack-PowerShell%20%7C%20Bash%20%7C%20Python%20%7C%20HTML-00ff88?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/reports-offline%20HTML%20%2B%20MITRE%20ATT%26CK-00ff88?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/every%20tool-CI%20linted-00ff88?style=flat-square&labelColor=0d1117)
![](https://img.shields.io/badge/license-MIT-00ff88?style=flat-square&labelColor=0d1117)

*Offensive techniques and the detections that catch them: two halves of one workflow.*

</div>

---

## `>_ start here`

| | Tool | What it does in one run |
|---|---|---|
| 🛡️ | [**ZavetSec-Harden**](https://github.com/zavetsec/ZavetSec-Harden) | Windows hardening: 130+ controls, audit → apply → rollback, backup before every change, EN/RU report |
| 🔎 | [**ZavetSec-EVTXHunter**](https://github.com/zavetsec/ZavetSec-EVTXHunter) | Event-log threat hunting: 61 rules, 10 attack chains, entity risk scoring, offline or live |
| ✉️ | [**ZavetSec-MailInspector**](https://github.com/zavetsec/ZavetSec-MailInspector) | Phishing triage for `.eml` / `.msg`: SPF/DKIM/DMARC, URLs, attachments, QR codes, archives |
| 🧰 | [**Invoke-ZavetSecTriage**](https://github.com/zavetsec/Invoke-ZavetSecTriage) | Live Windows forensics: 19 modules, connection risk scoring, MalwareBazaar + ThreatFox with live C2 match, one HTML report |

---

## `>_ why zavetsec`

- **Purple by design:** attack techniques paired with the telemetry and detections that expose them
- **Single file:** one script or one HTML page, run and done
- **Offline by default:** online lookups run only on an explicit switch (`-GeoIP`, `-HashLookup`, `-OnlineOui`, `--online`), or in a tool whose whole job is one (Invoke-MBHashCheck)
- **Self-contained reports:** one HTML file, no CDN, no web fonts, no external requests; CI fails if a report tries to load anything
- **Reversible where it matters:** hardening tools back up before they change and roll back on request
- **Checked on every push:** PowerShell 5.1 parser + PSScriptAnalyzer, ShellCheck, Ruff

---

## `◣ blue: defensive tooling`

### SOC / DFIR

| Tool | Platform | Capability |
|------|----------|------------|
| [**Invoke-ZavetSecTriage**](https://github.com/zavetsec/Invoke-ZavetSecTriage) | Windows / PS 5.1 | `DFIR triage • 19 modules • connection risk • opt-in hash intel • MITRE ATT&CK` |
| [**ZavetSec-EVTXHunter**](https://github.com/zavetsec/ZavetSec-EVTXHunter) | Windows / PS 5.1 | `EVTX threat hunting • file & live • 61 rules / 10 chains • entity risk scoring` |
| [**ZavetSec-MailInspector**](https://github.com/zavetsec/ZavetSec-MailInspector) | Any / Python 3.8+ | `.eml / .msg • SPF/DKIM/DMARC • URLs + attachments • quishing (QR) • recursive archives • RU/EN` |
| [**ZLT**](https://github.com/zavetsec/ZLT) | Linux / Bash | `Linux triage • 13 modules • 42 rules • single command` |
| [**Invoke-ADSecurityAudit**](https://github.com/zavetsec/Invoke-ADSecurityAudit) | Windows / PS 5.1 | `Active Directory audit • read-only • findings • remediation` |
| [**ZavetSec-BrowserHistory**](https://github.com/zavetsec/ZavetSec-BrowserHistory) | Windows / PS 5.1 | `Browser forensics • all users • 16 browsers • VSS • encrypted output` |
| [**ZavetSec-NetworkInventory**](https://github.com/zavetsec/ZavetSec-NetworkInventory) | Windows / PS 5.1 | `Network scanner • asset inventory • offline OUI lookup` |
| [**Invoke-MBHashCheck**](https://github.com/zavetsec/Invoke-MBHashCheck) | Windows / PS 5.1 | `Hash lists & folder scans • MalwareBazaar • ThreatFox` (host triage: Triage `-HashLookup`) |

### Hardening

| Tool | Platform | Capability |
|------|----------|------------|
| [**ZavetSec-Harden**](https://github.com/zavetsec/ZavetSec-Harden) | Windows / PS 5.1 | `CIS / DISA STIG / MS Baseline • 130+ controls • workstation, server, DC • audit / apply / rollback • EN/RU report` |
| [**harden-ubuntu**](https://github.com/zavetsec/harden-ubuntu) | Linux / Bash | `Ubuntu 20.04–24.04 • CIS/STIG-aligned • dry-run by default • compliance score • one-command rollback • role profiles` |

### Personal security

| Resource | Where | What |
|------|----------|------------|
| **OPSEC checklist** | [zavetsec.net/opsec-checklist](https://zavetsec.net/opsec-checklist/) | `67 measures • 12 sections • 3 threat profiles • progress stays in your browser • RU` |
| **Elite Privacy Architecture** | [zavetsec.net/privacy-course](https://zavetsec.net/privacy-course/) | `Free course • 12 modules • 11 labs • 8 real attack case studies • RU` |

---

## `◥ red: offensive reference`

### Pentest Codex

Self-contained HTML references, built to **understand the attacks worth defending against**. One file per document, fully offline.

📦 [**zavetsec/pentestcodex**](https://github.com/zavetsec/pentestcodex)

| Document | Contents |
|----------|----------|
| **Pentest Codex** | `Full kill chain • every tool explained • every command with flags • 16 sections` |
| **AD Attack Reference** | `ADCS ESC1–ESC16 • delegation • RBCD • Shadow Credentials • ACL abuse • GPO/SCCM • MSSQL lateral` |
| **Cloud & Identity** | `AWS IAM privesc • Entra ID • token attacks • hybrid AD↔Entra • Pacu / CloudFox / ROADtools / AzureHound` |
| **API Security** | `OWASP API Top 10 (2023) • BOLA/IDOR • JWT/OAuth • BFLA • SSRF • GraphQL` |
| **Container & Kubernetes** | `Docker breakout • privileged pods • RBAC abuse • secrets • etcd • EKS/AKS/GKE pivot` |
| **Pentest Path · Arsenal** | `Blue → Red roadmap • command-first cheat sheet` |

---

## `>_ in the lab`

Not public yet. Watch this profile.

- **Rosetta:** detection codex. Each ATT&CK technique as attack command → telemetry → Sigma, SPL, KQL and Elastic rules
- **SOC L2 IR checklists:** 13 incident cards for the first 15 minutes and beyond (RU)
- **CSFKit:** running a SOC on NIST CSF 2.0, with maturity self-assessment and a detection coverage map
- **SOCMetrics:** SOC KPI and SLA metrics from incident data

---

## `>_ design standard`

Everything ZavetSec ships shares one output format:

- `#0a0d10` dark background, readable in a SOC at 3 AM
- `#00ff88` green accent, high contrast
- JetBrains Mono and Rajdhani when installed, system fonts otherwise
- Severity badges and MITRE ATT&CK references inline
- One self-contained HTML file: no CDN, no external requests

---

## `>_ coverage`

```
BLUE: tooling
  Windows triage        Invoke-ZavetSecTriage
  Event log hunting     ZavetSec-EVTXHunter
  Email / phishing      ZavetSec-MailInspector
  Linux triage          ZLT
  Active Directory      Invoke-ADSecurityAudit
  Live connections      Invoke-ZavetSecTriage (network module)
  Browser forensics     ZavetSec-BrowserHistory
  Network discovery     ZavetSec-NetworkInventory
  Hash intel            Invoke-ZavetSecTriage -HashLookup, Invoke-MBHashCheck (lists)
  Hardening (Windows)   ZavetSec-Harden
  Hardening (Ubuntu)    harden-ubuntu

BLUE: personal security
  OPSEC self-check      zavetsec.net/opsec-checklist
  Privacy course        zavetsec.net/privacy-course

RED: reference
  Pentest Codex         zavetsec/pentestcodex
```

---

<div align="center">

*Attack-informed defense. Detection-aware offense.*<br>
Security reports: see `SECURITY.md` in each repository · Consulting: [zavetsec.net](https://zavetsec.net)

</div>
