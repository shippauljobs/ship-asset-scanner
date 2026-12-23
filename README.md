<div align="center">

<img src="https://raw.githubusercontent.com/shippauljobs/.github/main/profile/assets/shippauljobs-crest.png" width="72" alt="ShipPaulJobs" />

# ShipPaulJobs — Ship Asset Scanner

**A small, read-only script that scans _your own_ computer and the devices it already knows on the network. Runs locally — nothing is uploaded.**

[![Download page](https://img.shields.io/badge/▶_Download_&_docs-1a9e82?style=flat-square)](https://shippauljobs.github.io/ship-asset-scanner/)
[![Maritime Tools](https://img.shields.io/badge/ShipPaulJobs-Maritime%20Tools-154f7a?style=flat-square)](https://www.shippauljobs.com/p/maritime-tools.html)
[![Version](https://img.shields.io/badge/version-1.0-0a2342?style=flat-square)](https://www.shippauljobs.com/p/maritime-tools.html#mit-rel)

**▶ Download, verify and run it from the [Ship Asset Scanner page](https://shippauljobs.github.io/ship-asset-scanner/).** Then check the report for known vulnerabilities with the [Ship Vulnerability Analyzer](https://shippauljobs.github.io/ship-vulnerability-analyzer/web/).

</div>

---

## What it is

A small, read-only script that builds an asset list of **your own computer** and the devices it already knows on the same network. Run it yourself; the report (HTML + CSV) stays on your computer. **Nothing is sent anywhere.**

It is meant as a first, honest look at what sits on a network you own or manage — the asset inventory that underpins ship-cyber and IT hygiene (IACS UR&nbsp;E26/E27, IMO, and the "Identify" function of the NIST CSF).

> 📖 On the blog: https://www.shippauljobs.com/p/visitor-intel.html#spj-inventory

## Where it fits

Ship Asset Scanner answers **"what do I have?"** — the *Identify* step. It does **not** generate an SBOM or scan for vulnerabilities, secrets or misconfigurations. That is the next step, and mature open-source tools already do it well: once you know your assets and software, feed them to a supply-chain scanner such as [Trivy](https://github.com/aquasecurity/trivy), [Syft](https://github.com/anchore/syft) or [OSV-Scanner](https://github.com/google/osv-scanner). See the blog brief [*SBOMs reach the ship*](https://www.shippauljobs.com/2026/12/sboms-reach-ship-five-security-repos.html) for how these fit UR E26/E27 supply-chain defense.

## Download &amp; run

| File | For | Run |
|---|---|---|
| `SPJ-Asset-Inventory-mac.zip` | macOS | unzip, double-click `SPJ Asset Inventory.command` (first time: System Settings › Privacy &amp; Security › **Open Anyway**) |
| `SPJ-Asset-Inventory.cmd` | Windows 10/11 | double-click (first time: **More info › Run anyway**) |
| `spj-inventory.sh` | macOS, Linux | `bash spj-inventory.sh` |
| `spj-inventory.ps1` | Windows 10/11 (PowerShell 5.1+) | `powershell -ExecutionPolicy Bypass -File .\spj-inventory.ps1` |

**Options**

- `--sweep` / `-Sweep` — ping the local /24 first to find quiet devices. Use **only on networks you own or manage**; on company and ship networks, ask IT first.
- `--out DIR` / `-Out DIR` — set the report folder (default: Desktop).
- `--no-open` / `-NoOpen` — don't open the report when it's done.

## Verify before running (SHA-256)

```
82f4161655758a00137fd952b3f12ade1ea7e9bb9fe72e0417f6e43042880a84  spj-inventory.sh
1b470cd6ff54ccccac48ffd7726dd5cfc4d451af0fb17b65bab8df1b0b800489  spj-inventory.ps1
c9b1c8b2d87452d41418fa6d6737a73a8dd69b7a2c66f4ebb706b1a1f9ac25bb  SPJ-Asset-Inventory.cmd
ddbb822ff2a35a945ba30dcb3f7dda299ffd9bf3039bdab334742d5e9c34d188  SPJ-Asset-Inventory-mac.zip
```

macOS / Linux: `shasum -a 256 spj-inventory.sh` &nbsp;·&nbsp; Windows: `certutil -hashfile spj-inventory.ps1 SHA256`

## What it reads — and what it never does

- **Reads:** OS and version, model, CPU, memory, disk, security settings (disk encryption, firewall, antivirus, remote access), network adapters, gateway and DNS, the neighbour (ARP) table, installed software.
- **Never:** port scans · logins to other devices · changes to settings · uploads.

> ⚠️ Keep the report private — it lists addresses and software that would help an attacker plan.

## Changelog

Versions and changes are logged on the blog's
[Tool Release Board](https://www.shippauljobs.com/p/maritime-tools.html#mit-rel).

- **1.0** — first public release (macOS/Linux `.sh`, Windows `.ps1`/`.cmd`, macOS `.command` bundle).

---

<div align="center">
<sub>Part of <a href="https://github.com/shippauljobs">ShipPaulJobs · Maritime Tools</a> ·
© ShipPaulJobs · <a href="https://www.shippauljobs.com/">shippauljobs.com</a></sub>
</div>
