<!---------------------------------------------------------------------------->
<!--                        VISION-CORE  ·  README.md                       -->
<!---------------------------------------------------------------------------->

<div align="center">

```
██╗   ██╗██╗███████╗██╗ ██████╗ ███╗   ██╗       ██████╗ ██████╗ ██████╗ ███████╗
██║   ██║██║██╔════╝██║██╔═══██╗████╗  ██║      ██╔════╝██╔═══██╗██╔══██╗██╔════╝
██║   ██║██║███████╗██║██║   ██║██╔██╗ ██║█████╗██║     ██║   ██║██████╔╝█████╗
╚██╗ ██╔╝██║╚════██║██║██║   ██║██║╚██╗██║╚════╝██║     ██║   ██║██╔══██╗██╔══╝
 ╚████╔╝ ██║███████║██║╚██████╔╝██║ ╚████║      ╚██████╗╚██████╔╝██║  ██║███████╗
  ╚═══╝  ╚═╝╚══════╝╚═╝ ╚═════╝ ╚═╝  ╚═══╝       ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝
```

### `// INTELLIGENCE · RECONNAISSANCE · PRECISION`

---

![Python](https://img.shields.io/badge/Python-3.8%2B-white?style=for-the-badge&logo=python&logoColor=black&labelColor=white&color=black)
![Platform](https://img.shields.io/badge/Platform-Linux-white?style=for-the-badge&logo=linux&logoColor=black&labelColor=white&color=black)
![Termux](https://img.shields.io/badge/Termux-Android-white?style=for-the-badge&logo=android&logoColor=black&labelColor=white&color=black)
![License](https://img.shields.io/badge/License-MIT-white?style=for-the-badge&logo=opensourceinitiative&logoColor=black&labelColor=white&color=black)
![Status](https://img.shields.io/badge/Status-Active-white?style=for-the-badge&logo=statuspage&logoColor=black&labelColor=black&color=white)
![Red Team](https://img.shields.io/badge/Red%20Team-Oriented-white?style=for-the-badge&logo=hackthebox&logoColor=white&labelColor=black&color=black)

</div>

---

<br/>

## `01 //` &nbsp; What is VISION-CORE?

**VISION-CORE** is a curated, modular ecosystem of lightweight cybersecurity tools engineered for the field — built to run identically on a **Kali Linux** workstation and a **rooted Android phone running Termux**. Every module in the V-Core suite is purpose-built, stripped of bloat, and optimized for speed without sacrificing depth.

This is not a framework. This is an **operator's toolkit.**

V-Core was designed from the ground up for the **self-taught security researcher** — the kind who doesn't wait for enterprise tooling, who builds their own environment, and who understands that the best recon happens before the target knows you're looking. Whether you're running an authorized red team engagement from a command center or auditing your own network from the back of a cab with an Android phone, V-Core keeps pace.

> *"The general who wins the battle makes many calculations before the battle is fought."*  
> — Sun Tzu, The Art of War

<br/>

---

## `02 //` &nbsp; The Philosophy

```
┌─────────────────────────────────────────────────────────────────────────┐
│                                                                         │
│   LIGHTWEIGHT   ·   MODULAR   ·   PORTABLE   ·   PRECISE                │
│                                                                         │
│   Built for Termux. Hardened for Kali. Ready for the field.             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

Most security tooling is designed for well-resourced labs. V-Core was built for **the opposite constraint** — low compute, small footprint, high portability. Every tool in this ecosystem:

- Runs entirely on **Python 3** with minimal dependencies
- Requires **no GUI** and no complex setup
- Is **self-contained** — each module is its own repository, independently usable
- Produces **clean, parseable output** — readable by humans and pipeable to other tools
- Works on **both ARM (Android/Termux) and x86_64 (Linux)** architectures without modification

<br/>

---

## `03 //` &nbsp; The Arsenal

<div align="center">

```
╔══════════════════════════════════════════════════════════════════════╗
║            V I S I O N - C O R E   M O D U L E S                     ║
╠══════════════════════════════════════════════════════════════════════╣
║   V-RADAR  ·  The Eyes       >>>   Map. Discover. Identify.          ║
║   V-SONAR  ·  The Depth      >>>   Probe. Pierce. Enumerate.         ║
╚══════════════════════════════════════════════════════════════════════╝
```

</div>

<br/>

### 📡 &nbsp; V-RADAR &nbsp;·&nbsp; SIGINT & Network Discovery

> *The eyes of the operation.*

**V-Radar** is a signal intelligence and host discovery tool built for rapid perimeter mapping. Before you can attack a target, you need to see it — V-Radar handles that first, critical phase of reconnaissance. It scans the local broadcast domain, identifies live hosts, fingerprints device types, and delivers a structured map of the network surface.

| Capability | Description |
|---|---|
| **Host Discovery** | ARP and ICMP sweeps across subnet ranges |
| **Signal Intelligence** | Nearby wireless network enumeration and metadata collection |
| **OS Fingerprinting** | Passive TTL-based and banner-based OS guessing |
| **Output** | Clean structured tables · Exportable to `.txt` / `.json` |
| **Platform** | Linux · Termux (Android) |

```bash
# Example — Discover all live hosts in a /24 subnet
python3 vradar.py -r 192.168.1.0/24

# Example — SIGINT mode: scan visible wireless networks
python3 vradar.py --sigint
```

🔗 **Repository:** [`VlSlON-CORE/V-Radar`](https://github.com/VlSlON-CORE/V-Radar)

<br/>

---

### 🔊 &nbsp; V-SONAR &nbsp;·&nbsp; Advanced Port Scanner & Banner Grabber

> *The depth-finder.*

Once **V-Radar** has mapped the surface and identified live targets, **V-Sonar** takes over. It descends below the surface — scanning open ports, probing service banners, and building a granular picture of what is running and where. V-Sonar is engineered for speed without noise, with tunable scan profiles designed to evade basic intrusion detection systems.

| Capability | Description |
|---|---|
| **Scan Modes** | TCP Connect · UDP · SYN Half-Open (root) |
| **Banner Grabbing** | Captures raw service version strings from open ports |
| **Proxy Rotation** | SOCKS4/5 proxy chaining via `PySocks` |
| **Speed Profiles** | Slow (stealthy) · Normal · Aggressive |
| **Threading** | Up to 100 concurrent threads via `ThreadPoolExecutor` |
| **Output** | Summary tables · `.txt` reports · `.json` exports |
| **Platform** | Linux · Termux (Android) |

```bash
# Example — Scan top 1000 ports with banner grabbing
python3 vsonar.py -t 192.168.1.1 -b

# Example — Aggressive full-range scan with JSON output
python3 vsonar.py -t 10.10.10.5 -p 1-65535 -sp aggressive -tc 100 -o report -of json

# Example — Stealth scan through SOCKS5 proxy
python3 vsonar.py -t 10.0.0.1 -pr proxies.txt -sp slow -tc 10
```

🔗 **Repository:** [`VlSlON-CORE/V-Sonar`](https://github.com/VlSlON-CORE/V-Sonar)

<br/>

---

## `04 //` &nbsp; Operational Workflow

The true power of V-Core lies in the **synergy between its modules**. Each tool is a phase — and the phases are designed to chain together into a seamless intelligence pipeline.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    V - C O R E   O P E R A T I O N A L   F L O W            │
└─────────────────────────────────────────────────────────────────────────────┘

  PHASE 1 — PERIMETER MAPPING                   [ V-RADAR ]
  ─────────────────────────────────────────────────────────
  ► Identify the network range
  ► Sweep for live hosts (ARP / ICMP)
  ► Collect SIGINT — wireless networks, SSIDs, signal data
  ► Export a clean target list
         │
         │  Target confirmed.
         ▼
  PHASE 2 — DEEP RECONNAISSANCE                 [ V-SONAR ]
  ─────────────────────────────────────────────────────────
  ► Feed V-Radar's output directly as target input
  ► Scan open ports (TCP / UDP / SYN)
  ► Grab service banners and version strings
  ► Profile running services and flag potential attack vectors
  ► Export structured report (.txt / .json)
         │
         │  Attack surface mapped.
         ▼
  PHASE 3 — [FUTURE MODULES]               [ VISION-CORE+ ]
  ─────────────────────────────────────────────────────────
  ► Automated exploitation assistance
  ► Credential surface analysis
  ► Signal exploitation modules
```

> **In plain terms:** Use **V-Radar** to answer *"what is out there?"* — then hand those answers to **V-Sonar** to answer *"what is it running, and where is it exposed?"*

<br/>

---

## `05 //` &nbsp; Repository Structure

V-Core is organized under the **`VlSlON-CORE`** GitHub organization. Every tool lives in its own standalone repository — this keeps the ecosystem **modular, independently versionable, and clean**.

| Repository | Role | Status |
|---|---|---|
| [`VlSlON-CORE/VISION-CORE`](https://github.com/VlSlON-CORE/VISION-CORE) | 🏠 Parent hub — documentation & ecosystem overview | `Active` |
| [`VlSlON-CORE/V-Radar`](https://github.com/VlSlON-CORE/V-Radar) | 📡 SIGINT & Host Discovery | `Active` |
| [`VlSlON-CORE/V-Sonar`](https://github.com/VlSlON-CORE/V-Sonar) | 🔊 Port Scanner & Banner Grabber | `Active` |
| `VlSlON-CORE/V-Ghost` *(coming soon)* | 👻 Red Team Automation & Payload Staging | `Planned` |
| `VlSlON-CORE/V-Trace` *(coming soon)* | 🔍 Automated OSINT & Recon Scripts | `Planned` |
| `VlSlON-CORE/V-Wave` *(coming soon)* | 📶 Signal Exploitation & RF Analysis | `Planned` |

> Each repository includes its own `README.md`, `requirements.txt`, and usage documentation. Clone only what you need.

<br/>

---

## `06 //` &nbsp; Quick Start

```bash
# Prerequisites — Python 3.8+ must be installed
python3 --version

# Install on Linux / Kali
pip3 install colorama PySocks

# Install on Termux (Android)
pkg update && pkg install python
pip install colorama PySocks

# Clone a specific module
git clone https://github.com/VlSlON-CORE/V-Radar.git
git clone https://github.com/VlSlON-CORE/V-Sonar.git

# Or clone the entire ecosystem (sparse checkout)
git clone https://github.com/VlSlON-CORE/VISION-CORE.git
```

<br/>

---

## `07 //` &nbsp; Roadmap

V-Core is an **actively expanding ecosystem.** The current release establishes the reconnaissance and intelligence-gathering foundation. Future development phases will extend the toolkit into active operations.

```
[2025  Q1-Q2]  ████████████████████  V-Radar   ·  Released
[2025  Q1-Q2]  ████████████████████  V-Sonar   ·  Released
[2025  Q3   ]  ██████████░░░░░░░░░░  V-Trace   ·  Automated OSINT & recon scripting
[2025  Q3-Q4]  █████░░░░░░░░░░░░░░░  V-Ghost   ·  Red team automation & payload support
[2026  Q1   ]  ██░░░░░░░░░░░░░░░░░░  V-Wave    ·  RF signal exploitation & analysis
[2026+      ]  ░░░░░░░░░░░░░░░░░░░░  V-Core+   ·  Unified CLI orchestration layer
```

> Follow the organization at **[github.com/VlSlON-CORE](https://github.com/VlSlON-CORE)** to get notified on new releases.

<br/>

---

## `08 //` &nbsp; Contributing

Contributions, bug reports, and module proposals are welcome.

1. **Fork** the relevant repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: describe your change"`
4. Push and open a **Pull Request**

Please ensure your code is clean, commented, and tested on both **Linux** and **Termux** before submitting. All contributions must respect the ethical guidelines below.

<br/>

---

## `09 //` &nbsp; Legal Disclaimer

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                          ⚠   IMPORTANT NOTICE   ⚠                           ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                              ║
║   All tools within the VISION-CORE ecosystem are developed strictly for:     ║
║                                                                              ║
║     ✔  Authorized penetration testing and red team engagements              ║
║     ✔  Personal network auditing and security research                      ║
║     ✔  Educational purposes and cybersecurity skill development             ║
║                                                                              ║
║   Using these tools against systems you do not own or have explicit          ║
║   written authorization to test is ILLEGAL under computer crime laws         ║
║   in most jurisdictions, including but not limited to:                       ║
║                                                                              ║
║     ✖  The Computer Fraud and Abuse Act (CFAA) — United States              ║
║     ✖  The Computer Misuse Act (CMA) — United Kingdom                       ║
║     ✖  The IT Act, 2000 — India                                             ║
║     ✖  Equivalent legislation in your jurisdiction                          ║
║                                                                             ║
║   The authors and contributors of V-Core assume NO liability for any        ║
║   misuse, damage, or legal consequences arising from use of these tools.    ║
║                                                                             ║
║   By using any V-Core tool, you confirm that you have obtained all          ║
║   necessary permissions and accept full responsibility for your actions.    ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

<br/>

---

## `10 //` &nbsp; License

Distributed under the **MIT License.**  
See [`LICENSE`](./LICENSE) for full terms.

<br/>

---

<div align="center">

```
  ╔══════════════════════════════════════════════════╗
  ║   V I S I O N - C O R E   ·   VISION-CORE        ║
  ║   Built in the field. Sharpened by necessity.    ║
  ╚══════════════════════════════════════════════════╝
```

*"If you know the enemy and know yourself, you need not fear the result of a hundred battles."*  
— **Sun Tzu**

<br/>

![Built with Purpose](https://img.shields.io/badge/Built%20with-Purpose-black?style=flat-square)
![Tested on Termux](https://img.shields.io/badge/Tested%20on-Termux-black?style=flat-square&logo=android&logoColor=white)
![Tested on Kali](https://img.shields.io/badge/Tested%20on-Kali%20Linux-black?style=flat-square&logo=kalilinux&logoColor=white)

</div>
