<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-masthead.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-masthead-light.svg" />
    <img src="assets/banner-masthead.svg" alt="Amir M. Alimadadi — Chief Technology Officer & IT/OT Cybersecurity Engineer" width="100%" />
  </picture>
</p>

<p align="center">
  <a href="https://am-alimadadi.com" target="_blank">
    <img src="https://img.shields.io/badge/Executive_Portfolio-am--alimadadi.com-B66D77?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Executive Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/amir-m-alimadadi" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-Amir_M._Alimadadi-1A1718?style=for-the-badge&logo=linkedin&logoColor=E0A3AB" alt="LinkedIn" />
  </a>
  <a href="mailto:info@am-alimadadi.com">
    <img src="https://img.shields.io/badge/Email-info%40am--alimadadi.com-1A1718?style=for-the-badge&logo=gmail&logoColor=E0A3AB" alt="Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=AmirMA-git&label=Profile%20Views&color=B66D77&style=for-the-badge" alt="Profile Views" />
</p>

<p align="center">
  <a href="#open-source-engineering-portfolio-10-ci-verified-repositories">Portfolio</a> &nbsp;·&nbsp;
  <a href="#core-technology-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#executive-career-track">Experience</a> &nbsp;·&nbsp;
  <a href="#verified-credentials-research--honors">Credentials</a> &nbsp;·&nbsp;
  <a href="#github-analytics--contribution-telemetry">Analytics</a>
</p>

---

### Executive Overview

I am **Amir M. Alimadadi** (*Amirmahdi Alimadadi / امیرمهدی علیمددی*), currently serving as **Chief Technology Officer** at **Tejarat Milan Hooshmand Aras (TMHA)** and **Head of Technology Desk** at **Adineh Press News Agency**. Previously, I served as **Chief Information Security Officer (CISO)** at **Kimiya Johar Rah-e Abrisham** and **IT Infrastructure Manager** at **Adineh Press**.

My work sits at the intersection of enterprise systems architecture, Linux infrastructure, OT/ICS security, and applied AI. Because most of the commercial platforms and security tooling I lead live in private corporate version control, I maintain 10 public, CI-tested repositories here as open-source reference implementations.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-matrix.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/architecture-matrix-light.svg" />
    <img src="assets/architecture-matrix.svg" alt="Core Engineering and Leadership Domains" width="100%" />
  </picture>
</p>

---

### Open-Source Engineering Portfolio (10 CI-Verified Repositories)

#### Applied AI, LLM Infrastructure & Agentic Systems
| Repository | Primary Stack | What It Does |
| :--- | :--- | :--- |
| [**`mcp-router-gateway`**](https://github.com/AmirMA-git/mcp-router-gateway)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/mcp-router-gateway/ci.yml?style=flat-square&label=CI) | `Python` · `HTML/CSS/JS` | Multi-model LLM router (`Ollama`, `vLLM`, `Gemini`, `Anthropic`) with cost/latency strategies, circuit breakers, TTL response cache, CLI runner, and observability dashboard. |
| [**`rag-eval-bench`**](https://github.com/AmirMA-git/rag-eval-bench)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/rag-eval-bench/ci.yml?style=flat-square&label=CI) | `Python` | Offline RAG retrieval and groundedness benchmark computing Okapi BM25, Precision@K, Recall@K, MRR, NDCG@K, and lexical faithfulness scores. |
| [**`llm-guardrail-proxy`**](https://github.com/AmirMA-git/llm-guardrail-proxy)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/llm-guardrail-proxy/ci.yml?style=flat-square&label=CI) | `Python` | Stdlib-only DLP proxy and Python SDK that redacts emails, Luhn-valid payment cards, RFC-1918 IPs, API keys, and JWTs, and blocks PEM private keys before outbound LLM calls. |
| [**`soc-triage-agent`**](https://github.com/AmirMA-git/soc-triage-agent)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/soc-triage-agent/ci.yml?style=flat-square&label=CI) | `Python` | Two-stage SOC, NetOps, and OT/ICS log triage CLI mapping Linux `sshd`, Cisco IOS, and industrial alerts to MITRE ATT&CK containment steps with an optional local LLM brief adapter. |

#### OT/ICS Security, DevSecOps & CTO Enterprise Systems
| Repository | Primary Stack | What It Does |
| :--- | :--- | :--- |
| [**`ics-packet-guard`**](https://github.com/AmirMA-git/ics-packet-guard)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/ics-packet-guard/ci.yml?style=flat-square&label=CI) | `C++20` · `Python` · `JS` | Passive, zero-dependency C++20 Modbus TCP (502) and Siemens S7comm (102) packet inspector with MITRE ATT&CK for ICS alerting and an offline SCADA telemetry HMI. |
| [**`linux-cis-auditor`**](https://github.com/AmirMA-git/linux-cis-auditor)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/linux-cis-auditor/ci.yml?style=flat-square&label=CI) | `Bash` · `Python` | Dependency-free CIS Linux host auditor (`sshd -T` and `sshd_config.d`, `sysctl`, firewall, `auditd`) paired with a Python baseline drift checker and SARIF 2.1.0 exporter. |
| [**`secret-hygiene-gate`**](https://github.com/AmirMA-git/secret-hygiene-gate)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/secret-hygiene-gate/ci.yml?style=flat-square&label=CI) | `Python` | Pre-commit and CI secret scanner for local repositories and RAG datasets combining vendor token rules with Shannon entropy checks and SARIF 2.1.0 output. |
| [**`tls-posture-watch`**](https://github.com/AmirMA-git/tls-posture-watch)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/tls-posture-watch/ci.yml?style=flat-square&label=CI) | `Python` | TLS certificate expiry, protocol version, and HTTP security header checker (`HSTS`, `CSP`, `X-Frame-Options`) with JSON and Prometheus textfile output. |
| [**`nginx-ha-kit`**](https://github.com/AmirMA-git/nginx-ha-kit)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/nginx-ha-kit/ci.yml?style=flat-square&label=CI) | `Bash` · `Python` | Atomic Nginx blue/green upstream switcher with rollback, AES-256 encrypted backup vault with restore verification, and a Prometheus HTTP/TCP endpoint probe. |
| [**`serial-warranty-core`**](https://github.com/AmirMA-git/serial-warranty-core)<br/>![CI](https://img.shields.io/github/actions/workflow/status/AmirMA-git/serial-warranty-core/ci.yml?style=flat-square&label=CI) | `PHP 8.3` · `JS` · `HTML/CSS` | Strict PHP 8.3 HMAC-SHA256 serial minting and constant-time warranty verification engine with duplicate-scan fraud detection and an operations dashboard. |

---

### Core Technology Stack

<table>
<tr>
<td valign="top" width="33%">

#### Systems, OT/ICS & Security
<p align="left">
  <img src="https://img.shields.io/badge/C%2B%2B20-161314?style=for-the-badge&logo=cplusplus&logoColor=E0A3AB" alt="C++20" />
  <img src="https://img.shields.io/badge/Bash-161314?style=for-the-badge&logo=gnubash&logoColor=E0A3AB" alt="Bash" />
  <img src="https://img.shields.io/badge/Linux-161314?style=for-the-badge&logo=linux&logoColor=E0A3AB" alt="Linux" />
  <img src="https://img.shields.io/badge/Cisco-161314?style=for-the-badge&logo=cisco&logoColor=E0A3AB" alt="Cisco" />
  <img src="https://img.shields.io/badge/Modbus_%2F_S7comm-161314?style=for-the-badge&logo=siemens&logoColor=E0A3AB" alt="Siemens S7comm" />
</p>

</td>
<td valign="top" width="33%">

#### Applied AI & LLM Systems
<p align="left">
  <img src="https://img.shields.io/badge/Python-161314?style=for-the-badge&logo=python&logoColor=E0A3AB" alt="Python" />
  <img src="https://img.shields.io/badge/OpenCV-161314?style=for-the-badge&logo=opencv&logoColor=E0A3AB" alt="OpenCV" />
  <img src="https://img.shields.io/badge/PyTorch-161314?style=for-the-badge&logo=pytorch&logoColor=E0A3AB" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Neo4j-161314?style=for-the-badge&logo=neo4j&logoColor=E0A3AB" alt="Neo4j" />
  <img src="https://img.shields.io/badge/RAG_%26_Agents-161314?style=for-the-badge&logo=openai&logoColor=E0A3AB" alt="AI Agents" />
</p>

</td>
<td valign="top" width="33%">

#### Enterprise, DevOps & Data
<p align="left">
  <img src="https://img.shields.io/badge/PHP_8.3-161314?style=for-the-badge&logo=php&logoColor=E0A3AB" alt="PHP 8.3" />
  <img src="https://img.shields.io/badge/JavaScript-161314?style=for-the-badge&logo=javascript&logoColor=E0A3AB" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Docker-161314?style=for-the-badge&logo=docker&logoColor=E0A3AB" alt="Docker" />
  <img src="https://img.shields.io/badge/Nginx-161314?style=for-the-badge&logo=nginx&logoColor=E0A3AB" alt="Nginx" />
  <img src="https://img.shields.io/badge/MySQL_%2F_Redis-161314?style=for-the-badge&logo=mysql&logoColor=E0A3AB" alt="MySQL and Redis" />
  <img src="https://img.shields.io/badge/GitHub_Actions-161314?style=for-the-badge&logo=githubactions&logoColor=E0A3AB" alt="GitHub Actions" />
</p>

</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,py,bash,php,js,html,css,linux,docker,nginx,mysql,redis,git,githubactions,vscode&theme=dark&perline=15" alt="Technology Stack Icons" />
</p>

---

### Executive Career Track

| Tenure | Role | Organization | Scope |
| :--- | :--- | :--- | :--- |
| **May 2026 – Present** | **Chief Technology Officer (CTO)** | Tejarat Milan Hooshmand Aras (TMHA) | Technology strategy and engineering delivery for Pumbuk E-Commerce, Corporate B2B CRM, Smart Warranty & Labeling, and SDSP Sales Intelligence. |
| **Mar 2026 – Present** | **Head of Technology Desk** | Asr-e Adineh / Adineh Press News Agency | Newsroom systems modernization, publishing automation, and the AI-Based News Publishing Radar. |
| **Dec 2025 – May 2026** | **Chief Information Security Officer (CISO)** | Kimiya Johar Rah-e Abrisham | Security governance, risk management, host/network hardening baselines, and IT/industrial defense. |
| **Oct 2025 – Mar 2026** | **IT Infrastructure Manager** | Adineh Press News Agency | Ground-up Linux server, network security, automated backup, and 24/7 high-availability rebuild. |
| **Nov 2024** | **Technology & Implementation Officer** | Renofest National Festival | Architecture and live operations of the Participant Management System for national student competitions. |

---

### Verified Credentials, Research & Honors

| Qualification / Recognition | Issuing Institution | Reference / Status |
| :--- | :--- | :--- |
| **Certified Ethical Hacker (CEH)** | EC-Council | Active (`Aug 2024 – Aug 2027`) |
| **Infrastructure Planning & Cybersecurity** | Asian Development Bank Institute (ADBI) | `160814-177-163-7325` · `160814-177-109-6997` |
| **Business in Artificial Intelligence (CPD)** | Oxford Home Study Centre (OHSC) | `OHSCSO2780` |
| **Nardebam Executive Leadership Bootcamp** | Iran Elites Network | Verified (`Dec 2025`) |
| **AI & Cybersecurity Executive Series (3 Certs)** | BrightTALK | `2025 – 2026` |
| **MATLAB & SIMULINK Engineering** | Shahid Fakhrizadeh Research Center | `1403/03/10077` |
| **LPIC-2 & LPIC-1** | Linux Professional Institute | `Aug 2023` |
| **CCNP & CCNA** | Cisco Enterprise Networking | `2020 – 2023` |
| **CompTIA Linux+ & Security+** | CompTIA | `2019 – 2023` |
| **Patent Pending: EMG Wearable HCI Device** | Amirkabir University of Technology / `ipm.ssaa.ir` | Filed `Oct 2025` |
| **AI Saffron Disease Detection Research** | University of Tabriz | `Nov 2025` |
| **National AI & Robotics Judge** | RINOFEST / TVTO | `Dec 2024` |
| **Khwarizmi Festival (Artificial Intelligence)** | Khwarizmi AI Division (Aref Graph Face Recognition) | `Sep 2023` |
| **3rd Place, Heavy Robotics Competition** | Sharif University of Technology | `Feb 2016` |
| **B.Eng. Computer Engineering** | Technical and Vocational University (TVU), Tabriz | `Jan 2025` |

---

### GitHub Analytics & Contribution Telemetry

<p align="center">
  <img src="https://github-readme-stats.shion.dev/api?username=AmirMA-git&show_icons=true&hide_rank=true&hide=stars&bg_color=0D0B0C&title_color=E0A3AB&text_color=CFC6C8&icon_color=B66D77&border_color=2B2426&hide_border=false" height="168" alt="GitHub Stats" />
  &nbsp;
  <img src="https://github-readme-stats.shion.dev/api/top-langs/?username=AmirMA-git&layout=compact&bg_color=0D0B0C&title_color=E0A3AB&text_color=CFC6C8&border_color=2B2426&hide_border=false" height="168" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=AmirMA-git&theme=dark&hide_border=false&background=0D0B0C&border=2B2426&stroke=2B2426&ring=B66D77&fire=E0A3AB&currStreakLabel=E0A3AB" height="168" alt="GitHub Streak" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=AmirMA-git&bg_color=0D0B0C&color=CFC6C8&line=B66D77&point=E0A3AB&area=true&area_color=B66D77&hide_border=false" width="100%" alt="GitHub Activity Graph" />
</p>

---

<p align="center">
  <sub>© 2027 Amir M. Alimadadi · <a href="https://am-alimadadi.com">am-alimadadi.com</a> · <a href="https://www.linkedin.com/in/amir-m-alimadadi">LinkedIn</a></sub>
</p>
