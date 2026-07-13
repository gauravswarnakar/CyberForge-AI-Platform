🛡️ CyberForge AI Platform
> **Enterprise-Grade AI-Powered Cybersecurity Operations Platform**
> A unified SOC dashboard — powered by real security tools and local/cloud LLMs.
---
Table of Contents
Platform Overview
Architecture
Security Tools Used
AI/ML Models Used
Tech Stack
Prerequisites
Installation
How to Run
How to Use Each Module
API Reference
Configuration
Security Notes
Troubleshooting
---
Overview
CyberForge AI Platform is a production-grade, fully containerized cybersecurity operations platform:
9 Security Modules — Network, Vulnerability, Web App, Malware, SIEM, Red Team, Threat Intel, Cloud, Compliance
AI Security Copilot — Groq Llama3-70b + Anthropic Claude for analysis and report writing
Real Tool Integration — Nmap, Nuclei, OWASP ZAP, YARA, VirusTotal, Shodan, and more
Enterprise SIEM — Elasticsearch-backed with real-time alert correlation (11 built-in rules)
Threat Intelligence — CISA KEV, AlienVault OTX, Abuse.ch MalwareBazaar & URLhaus feeds
Professional Reports — AI-written PDF/HTML/Markdown reports in one click
Environment: Kali Linux / Ubuntu 22.04 LTS  
Deployment: Fully Docker containerized — runs anywhere Docker is installed
---
Architecture
```
┌──────────────────── NGINX Port 80/443 ────────────────────────┐
│                   Reverse Proxy + Rate Limiting                │
└────────┬──────────────────────────────────────┬───────────────┘
         │                                      │
  ┌──────▼──────┐                     ┌─────────▼────────┐
  │  Frontend   │                     │    Backend API   │
  │  Next.js 14 │◄──── REST/WS ──────►│    FastAPI       │
  │  Port 3000  │                     │    Port 8000     │
  └─────────────┘                     └────────┬─────────┘
                                               │
              ┌────────────────────────────────┤
              │            │                   │
    ┌─────────▼──────┐  ┌──▼──────┐ ┌─────────▼──────────┐
    │  PostgreSQL 15 │  │ Redis 7 │ │  Elasticsearch 8   │
    │  (Primary DB)  │  │(Cache/Q)│ │  (SIEM Logs)       │
    └────────────────┘  └─────────┘ └────────────────────┘
              │
    ┌─────────▼──────┐  ┌─────────┐  ┌───────────────────┐
    │   AI Engine    │  │  MinIO  │  │  Celery Workers   │
    │  LangChain     │  │ (Files) │  │  (Async Scans)    │
    │  Port 8001     │  │ Port 9k │  │                   │
    └────────────────┘  └─────────┘  └───────────────────┘
```
---
Security Tools Used
Network Scanning
Tool	Purpose	Install
Nmap 7.94+	Port scanning, service detection, OS fingerprinting, vuln scripts	`apt install nmap`
Masscan	Ultra-fast port scanning (1M packets/sec)	`apt install masscan`
Shodan API	Passive recon — internet-exposed assets	API key at shodan.io
Netdiscover	ARP-based local network discovery	`apt install netdiscover`
Vulnerability Assessment
Tool	Purpose	Install
Nuclei 3.x	5000+ template vulnerability scanner — fastest vuln scanner available	`go install github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest`
OpenVAS	Full vulnerability management	Docker: `greenbone/openvas-scanner`
Trivy	Container/IaC scanning	`apt install trivy`
NVD API (NIST)	CVE details + CVSS scores	Free public API
EPSS API	Exploit Prediction Scoring System	Free public API
CISA KEV	Known Exploited Vulnerabilities feed	Free JSON feed
Web Application Testing
Tool	Purpose	Install
OWASP ZAP 2.14+	Full web app security scanner — OWASP Top 10	Docker: `ghcr.io/zaproxy/zaproxy:stable`
Nikto	Web server misconfig scanner	`apt install nikto`
SQLMap	Automated SQL injection	`apt install sqlmap`
ffuf	Web fuzzing — directories/files	`apt install ffuf`
Malware Analysis
Tool	Purpose	Install
YARA 4.5+	Malware pattern matching (10 built-in rule sets)	`pip install yara-python`
VirusTotal API v3	72-engine malware scanning	API key at virustotal.com
Python-magic	File type detection from magic bytes	`pip install python-magic`
Binwalk	Binary/firmware analysis	`apt install binwalk`
ExifTool	File metadata extraction	`apt install exiftool`
SIEM & Monitoring
Tool	Purpose	Deploy
Elasticsearch 8.12	Log storage + full-text search + SIEM backend	Docker
Kibana 8.12	Elasticsearch visualization dashboards	Docker
Wazuh 4.7+	HIDS, file integrity monitoring, log analysis	Docker
Suricata 7.x	Network IDS/IPS	`apt install suricata`
Zeek 6.x	Network traffic analysis	`apt install zeek`
Threat Intelligence Feeds
Source	Data Provided	Access
CISA KEV	Known Exploited Vulnerabilities (daily updated)	Free JSON
Abuse.ch MalwareBazaar	Recent malware sample hashes + metadata	Free API
Abuse.ch URLhaus	Malicious URL database (live)	Free API
AlienVault OTX	IOC feeds, threat actor profiles, TTPs	Free API key
AbuseIPDB	IP reputation + abuse reports	Free API key
VirusTotal	Multi-engine IOC enrichment	Free/paid API key
Cloud Security
Tool	Purpose	Install
Prowler 4.x	AWS/Azure/GCP security auditing (400+ checks)	`pip install prowler`
Boto3 1.34+	Direct AWS API security checks	`pip install boto3`
Checkov 3.x	IaC (Terraform/CloudFormation) scanning	`pip install checkov`
ScoutSuite	Multi-cloud security auditing	`pip install scoutsuite`
Report Generation
Tool	Purpose
ReportLab	Professional PDF generation
Jinja2	HTML report templating
WeasyPrint	HTML-to-PDF rendering
OpenPyXL	Excel/CSV exports
---
AI/ML Models Used
Primary: Groq API (Cloud — Ultra Fast)
Model	Params	Use Case	Speed
llama3-70b-8192	70B	Security analysis, vuln assessment, threat intel, reports	~400 tok/s
llama3-8b-8192	8B	Fast responses, simple queries, real-time chat	~1200 tok/s
Why Groq? Groq provides ~10x faster inference than OpenAI for the same Llama3 models.
Speed matters in security — you want analysis in seconds, not minutes.
Get free key: https://console.groq.com (30 requests/min free tier)
Fallback: Anthropic Claude (Best Report Writing)
Model	Use Case
claude-sonnet-4-20250514	Executive report writing, complex analysis, long-form summaries
Get key: https://console.anthropic.com
Local: Ollama (Offline / Air-Gapped Environments)
Model	RAM	Best For
deepseek-r1:7b	8GB	Reasoning, security analysis offline
llama3:8b	8GB	General chat offline
qwen2.5:7b	8GB	Multilingual security queries
Enable: Set `OLLAMA_ENABLED=true` in `.env`
AI Agent Pipeline
```
User Query
    │
    ▼
┌──────────────────┐
│  Analysis Agent  │ ← Groq llama3-70b
│  (per module)    │   Analyzes scan results
│                  │   Maps to MITRE ATT&CK
│                  │   Scores risk 0-10
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│  Report Agent    │ ← Anthropic Claude
│                  │   Writes executive summary
│                  │   Professional language
│                  │   PDF/HTML output
└────────┬─────────┘
         │
         ▼
    Structured JSON
    + Downloadable Report
```
YARA Rules (Built-in ML Pattern Matching)
Rule Name	Detects	Severity
`Ransomware_Generic`	Ransom notes, encrypted file extensions, BTC addresses	Critical
`Suspicious_PowerShell`	Encoded/obfuscated PowerShell execution	High
`C2_Communication_Indicators`	C2 beacon patterns, reverse shell commands	Critical
`Keylogger_Indicators`	Windows keylogging API calls	Critical
`Packer_UPX`	UPX-packed executables (common malware packing)	Medium
`Suspicious_Base64_Payload`	Base64-encoded shellcode/PE headers	Medium
`Webshell_PHP`	PHP webshell eval+exec patterns	Critical
`RAT_Generic`	Remote Access Trojan behavior patterns	Critical
`Suspicious_Registry_Persistence`	Registry Run key persistence	High
`Crypto_Miner`	Cryptocurrency mining indicators	High
---
Tech Stack
Backend
Component	Technology	Version
Framework	FastAPI	0.111.0
Language	Python	3.11
ORM	SQLAlchemy 2.0 (async)	2.0.30
Migrations	Alembic	1.13.1
Task Queue	Celery + Redis	5.4.0
Auth	PyJWT + bcrypt	-
Validation	Pydantic v2	2.7.1
HTTP Client	httpx (async)	0.27.0
Logging	structlog (JSON)	24.1.0
Frontend
Component	Technology	Version
Framework	Next.js 14 App Router	14.2.3
Language	TypeScript	5.4.5
UI	React 18	18.3.1
Styling	Tailwind CSS	3.4.4
State	Zustand	4.5.2
Data Fetching	TanStack Query	5.40.0
Charts	Recharts	2.12.7
HTTP	Axios	1.7.2
Toasts	react-hot-toast	2.4.1
Infrastructure
Component	Technology	Version
Primary DB	PostgreSQL	15
Cache/Broker	Redis	7
SIEM Storage	Elasticsearch	8.12
Object Storage	MinIO	Latest
Reverse Proxy	Nginx	1.25
Containers	Docker + Compose	24.x
---
Prerequisites
Hardware
Item	Minimum	Recommended
RAM	8 GB	16 GB
CPU	4 cores	8 cores
Disk	50 GB	100 GB SSD
Software
```bash
# Kali Linux / Ubuntu 22.04 required
sudo apt update
sudo apt install -y docker.io docker-compose-plugin git curl openssl

# Add to docker group
sudo usermod -aG docker $USER && newgrp docker

# Verify
docker --version           # 24.x+
docker compose version     # 2.x+
```
API Keys (Minimum Required)
Key	Required	Free Tier	Get From
GROQ_API_KEY	✅ YES	30 req/min	https://console.groq.com
ANTHROPIC_API_KEY	Optional	Pay per use	https://console.anthropic.com
VIRUSTOTAL_API_KEY	Optional	4 req/min	https://virustotal.com
SHODAN_API_KEY	Optional	$60/year	https://shodan.io
ABUSEIPDB_API_KEY	Optional	1000/day	https://abuseipdb.com
ALIENVAULT_OTX_KEY	Optional	Free	https://otx.alienvault.com
---
Installation
Option 1: Automated Setup
```bash
git clone https://github.com/yourorg/cyberforge.git
cd cyberforge
chmod +x scripts/setup_environment.sh
./scripts/setup_environment.sh
```
Option 2: Manual Setup
```bash
# 1. Clone
git clone https://github.com/yourorg/cyberforge.git
cd cyberforge

# 2. Setup .env
cp .env.example .env

# 3. Generate SECRET_KEY
echo "SECRET_KEY=$(openssl rand -hex 64)"
# Copy this value into .env

# 4. Edit .env (REQUIRED values)
nano .env
# Set: SECRET_KEY, POSTGRES_PASSWORD, REDIS_PASSWORD, GROQ_API_KEY

# 5. Install Kali security tools (optional)
sudo chmod +x scripts/install_kali_tools.sh
sudo ./scripts/install_kali_tools.sh

# 6. Build images
docker compose build

# 7. Start platform
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d

# 8. Run migrations
docker compose exec backend alembic upgrade head

# 9. Seed default users
docker compose exec backend python -m app.scripts.seed_data
```
---
How to Run
Start (Development)
```bash
make up
```
Start (Production)
```bash
make up-prod
```
Check Status
```bash
make status
```
Output:
```
  Frontend:      http://localhost:3000
  Backend API:   http://localhost:8000
  API Docs:      http://localhost:8000/docs
  AI Engine:     http://localhost:8001
  Kibana:        http://localhost:5601
  MinIO:         http://localhost:9001
```
Stop
```bash
make down
```
Useful Commands
```bash
make logs              # All service logs
make logs-backend      # Backend logs only
make logs-ai           # AI engine logs
make migrate           # Run DB migrations
make seed              # Create default users
make shell-backend     # Shell into backend
make db-shell          # PostgreSQL CLI
make redis-shell       # Redis CLI
make build             # Rebuild all images
make clean             # Remove stopped containers
```
---
Modules
1. SOC Dashboard — `/dashboard`
Main overview: risk score, live alerts (WebSocket), compliance scores, module status.
Auto-refreshes every 30 seconds.
---
2. Network Scanner — `/dashboard/network`
```
Target: 192.168.1.0/24
Type:   Quick / Full / Stealth / UDP / Vuln Scripts
Tool:   Real Nmap execution
AI:     Auto-explains findings, maps to MITRE ATT&CK
```
Steps: Enter target → Choose type → Click Scan → Results appear automatically
```bash
# API
curl -X POST http://localhost:8000/api/v1/network/scan \
  -H "Authorization: Bearer <token>" \
  -d '{"target":"192.168.1.0/24","scan_type":"quick"}'
```
---
3. Vulnerability Assessment — `/dashboard/vulnerability`
```
Tool:   Nuclei (5000+ templates)
Enrich: NVD API (CVE details) + EPSS (exploitability score)
Output: Findings with CVE IDs, CVSS scores, remediation steps
```
Steps: Enter target URL or IP → Choose profile → Click Scan
---
4. Web App Testing — `/dashboard/webapp`
```
Checks: Security headers (HSTS, CSP, X-Frame-Options...)
        SSL/TLS certificate validity and cipher strength
        Technology fingerprinting (WordPress, React, nginx...)
        OWASP ZAP active scan (if ZAP container running)
```
Steps: Enter https://target.com → Toggle ZAP → Click Scan
---
5. Malware Analysis — `/dashboard/malware`
```
Pipeline: Upload → SHA256 hash → YARA matching → VirusTotal → IOC extraction
Output:   Verdict (malicious/suspicious/clean), Risk Score, IOCs, YARA matches
Max Size: 50 MB
```
Steps: Drag & drop file onto upload zone → Instant results
```bash
# API
curl -X POST http://localhost:8000/api/v1/malware/analyze \
  -H "Authorization: Bearer <token>" \
  -F "file=@sample.exe"
```
---
6. SIEM — `/dashboard/siem`
```
Backend:  Elasticsearch 8.12
Alerts:   11 built-in detection rules
Real-time: WebSocket live alert stream
Tabs:     Alerts | Log Stream | Detection Rules
```
Ingest logs via API, view alerts with MITRE mapping, update alert status.
```bash
# Ingest logs
curl -X POST http://localhost:8000/api/v1/siem/ingest \
  -H "Authorization: Bearer <token>" \
  -d '{"logs":[{"host":"web-01","message":"Failed password for root","level":"WARNING"}]}'
```
---
7. Threat Intelligence — `/dashboard/threat-intel`
```
IOC Types: IP, Domain, MD5/SHA256, URL
Sources:   VirusTotal + AbuseIPDB + AlienVault OTX (per IOC type)
Feeds:     CISA KEV (live), MalwareBazaar (live), URLhaus (live)
```
Steps: Type any IOC → Press Enter → Multi-source enrichment results
---
8. Cloud Security — `/dashboard/cloud`
```
Provider: AWS (Azure/GCP coming)
Checks:   S3 public access, Root MFA, Security groups (0.0.0.0/0), IAM
Tools:    Prowler (if installed) OR boto3 direct checks
```
Setup: Add `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` to `.env`
---
9. Compliance — `/dashboard/compliance`
```
Frameworks: ISO 27001:2022 | NIST CSF 2.0 | PCI-DSS v4.0
Output:     Score per framework, gap analysis, remediation guidance
```
---
10. AI Copilot — `/dashboard/ai-assistant`
Ask anything:
```
"Analyze this IP: 185.220.101.45"
"What is MITRE T1059?"
"Write a YARA rule for ransomware"
"Explain CVE-2024-1234 and its risk"
"How do I detect lateral movement in logs?"
```
Paste any log/scan output — AI will analyze it instantly.
---
11. Reports — `/dashboard/reports`
```
Types:   Executive | Technical | Vulnerability | Network | Malware | Incident
Formats: HTML | PDF | Markdown | JSON
AI:      Writes executive summary automatically using Groq/Anthropic
```
Steps: Select type + format → Click Generate → Download when complete
---
API Reference
Authentication
```bash
# Login
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@cyberforge.io","password":"CyberForge@2025!"}'

# Use token in all requests:
curl -H "Authorization: Bearer <access_token>" http://localhost:8000/api/v1/dashboard/stats
```
Full Swagger docs: http://localhost:8000/docs (dev mode only)
Quick Reference
```
POST /api/v1/auth/login              Login
GET  /api/v1/auth/me                 Current user profile
GET  /api/v1/dashboard/stats         SOC overview stats
POST /api/v1/network/scan            Start Nmap scan
GET  /api/v1/network/scans/{id}      Get scan results
POST /api/v1/vulnerability/scan      Start Nuclei scan
GET  /api/v1/vulnerability/scans/{id} Get vuln results
POST /api/v1/webapp/scan             Start web app scan
POST /api/v1/malware/analyze         Upload + analyze file
GET  /api/v1/siem/alerts             Get SIEM alerts
POST /api/v1/siem/ingest             Ingest log entries
GET  /api/v1/threat-intel/ioc/lookup IOC enrichment
GET  /api/v1/threat-intel/cisa-kev   CISA KEV feed
GET  /api/v1/threat-intel/feeds      All feed status
POST /api/v1/cloud/scan              AWS security scan
GET  /api/v1/compliance/frameworks   Compliance scores
POST /api/v1/reports/generate        Generate report
GET  /api/v1/reports/{id}/download   Download report
POST /api/v1/ai/chat                 AI chat
POST /api/v1/ai/analyze              AI analysis of scan data
WS   /api/v1/ws/alerts               Real-time alert stream
WS   /api/v1/ws/scan/{id}            Scan progress stream
```
---
Configuration
Minimum .env for Platform to Work
```bash
SECRET_KEY=<openssl rand -hex 64>
POSTGRES_PASSWORD=<strong-password>
REDIS_PASSWORD=<strong-password>
GROQ_API_KEY=<your-groq-api-key>
```
Enable Full Functionality
```bash
# Malware analysis
VIRUSTOTAL_API_KEY=<key>

# Network reconnaissance  
SHODAN_API_KEY=<key>

# IP reputation
ABUSEIPDB_API_KEY=<key>

# Threat intel feeds
ALIENVAULT_OTX_KEY=<key>

# Better report writing
ANTHROPIC_API_KEY=<key>

# AWS cloud security
AWS_ACCESS_KEY_ID=<key>
AWS_SECRET_ACCESS_KEY=<key>

# Local LLM (offline mode)
OLLAMA_ENABLED=true
OLLAMA_BASE_URL=http://ollama:11434
OLLAMA_MODEL=deepseek-r1:7b
```
---
Security Notes
Never scan targets you don't own — illegal in most jurisdictions
Never expose DB ports (5432, 6379, 9200) to internet
Change default passwords immediately after first login
Rotate SECRET_KEY in production — invalidates all sessions
Enable HTTPS — add SSL certs to `infrastructure/nginx/ssl/`
All tool executions are sandboxed inside Docker containers
Complete audit trail — every action logged to PostgreSQL
Default Accounts (Change Immediately!)
```
admin@cyberforge.io    / CyberForge@2025!    (Admin role)
analyst@cyberforge.io  / Analyst@2025!        (Analyst role)
```
---
Troubleshooting
Platform won't start
```bash
make down && make up
sleep 30 && make migrate
```
Elasticsearch won't start (vm.max_map_count)
```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee -a /etc/sysctl.conf
```
AI features not working
```bash
make logs-ai
# Check GROQ_API_KEY is set in .env
# Test: curl http://localhost:8001/health
```
Nmap needs root for SYN scans
```bash
# Use "Quick" scan type (TCP connect, no root needed)
# OR add to docker-compose.dev.yml:
# cap_add: [NET_ADMIN, NET_RAW]
```
Port already in use
```bash
sudo lsof -ti:3000 | xargs sudo kill -9
sudo lsof -ti:8000 | xargs sudo kill -9
make up
```
---
Roadmap
Phase	Status	What Was Built
1	✅ Done	Foundation, Auth, Docker, SOC Dashboard
2	✅ Done	Real Nmap + Shodan + XML Parser
3	✅ Done	ZAP, Malware Analysis, YARA, VirusTotal
4	✅ Done	Groq AI Engine, LangChain Agents
5	✅ Done	SIEM, Elasticsearch, 11 Detection Rules
6	✅ Done	Threat Intel Feeds, Cloud (AWS)
7	✅ Done	PDF Reports, Compliance, Full Frontend
8	Planned	Ollama local LLM, MFA, Kubernetes
9	Planned	Metasploit, BloodHound, AD attacks
10	Planned	Azure/GCP, MISP, full RBAC
---
CyberForge AI Platform — For authorized security testing only. Use responsibly.
