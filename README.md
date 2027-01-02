# Awesome Honeypots with stars

A curated list of awesome honeypots, plus related components and much more, divided into categories such as Web, services, and others, with a focus on free and open source projects.

There is no pre-established order of items in each category, the order is for contribution. If you want to contribute, please read the [guide](CONTRIBUTING.md).

Discover more awesome lists at [sindresorhus/awesome](https://github.com/sindresorhus/awesome) ⭐ 562,882 | 🐛 101 | 📅 2026-09-02.

# Contents

* [Awesome Honeypots](#awesome-honeypots-)
* [Contents](#contents)
  * [Related Lists](#related-lists)
  * [Commercial Honeypots](#commercial-honeypots)
  * [Honeypots](#honeypots)
    * [Database Honeypots](#database-honeypots)
    * [Web Honeypots](#web-honeypots)
    * [AI / LLM Honeypots](#ai--llm-honeypots)
    * [Service Honeypots](#service-honeypots)
    * [SSH Honeypots](#ssh-honeypots)
    * [Spam Traps](#spam-traps)
    * [ICS/SCADA Honeypots](#icsscada-honeypots)
    * [IoT and Router Honeypots](#iot-and-router-honeypots)
    * [Client Honeypots (Honeyclients)](#client-honeypots-honeyclients)
    * [Honeytokens](#honeytokens)
    * [Anti-Honeypot / Honeypot Detection](#anti-honeypot--honeypot-detection)
    * [Dynamic Deception and Moving Target Defense](#dynamic-deception-and-moving-target-defense)
    * [Other and Specialty Honeypots](#other-and-specialty-honeypots)
    * [Botnet C2 Tools](#botnet-c2-tools)
  * [Threat Intelligence Feeds](#threat-intelligence-feeds)
  * [Deployment and Management Platforms](#deployment-and-management-platforms)
  * [Data Collection and Sharing](#data-collection-and-sharing)
  * [Honeyd Tools](#honeyd-tools)
  * [Network and Artifact Analysis](#network-and-artifact-analysis)
  * [Data Tools](#data-tools)
  * [Historic / Unmaintained](#historic--unmaintained)
  * [Guides](#guides)

## Related Lists

* [awesome-malware-analysis](https://github.com/rshipp/awesome-malware-analysis) ⭐ 14,569 | 🐛 26 | 📅 2024-06-07 - Some overlap here for artifact analysis.
* [awesome-pcaptools](https://github.com/caesar0301/awesome-pcaptools) ⭐ 3,458 | 🐛 24 | 📅 2025-09-03 - Useful in network traffic analysis.

## Commercial Honeypots

* [Anantis TrapEye](https://anantis.io/) - Enterprise decoys emulating 10+ protocols (SSH with a sandboxed shell, SMB, RDP, FTP) with an AI tarpit to detect lateral movement.
* [DECTRAX](https://dectrax.com) - Enterprise active cyber deception and distributed honeypot platform providing decoy services, canary credentials/tokens, automated containment, and high-fidelity threat telemetry.
* [honerix](https://www.honerix.com) - Distributed system for capturing web-based attacks. Honerix works by simulating vulnerable applications, with the goal of pushing attackers into deploying their malicious payload.
* [OffSeq Mirage](https://mirage.offseq.com) - Honeypot console for sensors on your own network, with attacker clustering, campaign attribution, session replay and fleet-wide context. Free plan with one honeypot.
* [Whatoblock](https://whatoblock.com/) - Commercial network of HoneyBot sensors (HTTP/S, SMB, SSH, RDP, Telnet) that classifies attacking IPs as scanners, botnet C2, proxies, Tor exits and DDoS sources and publishes them as firewall-ready blocklists. Free tier available.
  * [Cymmetria Mazerunner](ttps://cymmetria.com/products/mazerunner/) - Leads attackers away from real targets and creates a footprint of the attack.

## Honeypots

### Database Honeypots

* [Acra](https://github.com/cossacklabs/acra) ⭐ 1,511 | 🐛 33 | 🌐 Go | 📅 2026-12-22 - Effective SQL database protection suite: strong selective encryption, SQL injections prevention, intrusion detection system based on using honeypots/poison records in the database.
* [Elastic honey](https://github.com/jordan-wright/elastichoney) ⭐ 193 | 🐛 6 | 🌐 Go | 📅 2015-07-14 - A simple Elasticsearch Honeypot.
* [NoSQLpot](https://github.com/torque59/nosqlpot) ⭐ 104 | 🐛 5 | 🌐 Python | 📅 2023-10-17 - The NoSQL Honeypot Framework.
* [MongoDB-HoneyProxy](https://github.com/Plazmaz/MongoDB-HoneyProxy) ⭐ 92 | 🐛 1 | 🌐 JavaScript | 📅 2023-02-20 - A MongoDB honeypot proxy.
* [mysql-honeypotd](https://github.com/sjinks/mysql-honeypotd) ⭐ 39 | 🐛 2 | 🌐 C | 📅 2026-12-29 - Low interaction MySQL honeypot written in C.
* [ESPot](https://github.com/mycert/ESPot) ⭐ 28 | 🐛 0 | 🌐 JavaScript | 📅 2014-08-25 - An Elasticsearch honeypot written in NodeJS, to capture every attempt to exploit CVE-2014-3120.
* [Delilah](https://github.com/SecurityTW/delilah) ⭐ 25 | 🐛 0 | 🌐 Python | 📅 2015-06-11 - Elasticsearch Honeypot written in Python (originally from Novetta).
* [RedisHoneyPot](https://github.com/cypwnpwnsocute/RedisHoneyPot) ⭐ 25 | 🐛 0 | 🌐 Go | 📅 2021-04-23 - High Interaction Honeypot Solution for Redis protocol.
* [MysqlPot](https://github.com/schmalle/MysqlPot) ⭐ 22 | 🐛 0 | 🌐 C# | 📅 2012-10-14 - A MySQL honeypot, still very early stage.
* [pghoney](https://github.com/betheroot/pghoney) ⭐ 20 | 🐛 3 | 🌐 Go | 📅 2024-05-20 - Low-interaction Postgres Honeypot.
* [sticky\_elephant](https://github.com/betheroot/sticky_elephant) ⭐ 13 | 🐛 0 | 🌐 Ruby | 📅 2024-08-06 - Medium interaction PostgreSQL honeypot.
* [Hedgerow](https://github.com/benc-data/hedgerow) ⭐ 1 | 🐛 10 | 🌐 Go | 📅 2026-12-24 - Field-level encryption proxy for PostgreSQL and MongoDB that sends a webhook alert when planted canary records are read.
* [ElasticPot](https://gitlab.com/bontchev/elasticpot) - An Elasticsearch Honeypot.
* [HoneyMysql](https://github.com/xiaoxiaoleo/HoneyMysql) - A simple MySQL honeypot project.

### Web Honeypots

* [HellPot](https://github.com/yunginnanet/HellPot) ⭐ 1,180 | 🐛 13 | 🌐 Go | 📅 2025-12-19 - Honeypot that tries to crash the bots and clients that visit its location.
* [django-admin-honeypot](https://github.com/dmpayton/django-admin-honeypot) ⭐ 1,083 | 🐛 19 | 🌐 Python | 📅 2024-04-10 - Fake Django admin login screen to notify admins of attempted unauthorized access.
* [Glastopf](https://github.com/mushorg/glastopf) ⭐ 607 | 🐛 1 | 🌐 Python | 📅 2024-07-23 - Web Application Honeypot.
* [Python-Honeypot](https://github.com/OWASP/Python-Honeypot) ⭐ 498 | 🐛 26 | 🌐 Python | 📅 2024-09-15 - OWASP Honeypot, Automated Deception Framework.
* [Cloud Active Defense](https://github.com/SAP/cloud-active-defense) ⭐ 112 | 🐛 22 | 🌐 JavaScript | 📅 2026-12-25 - Cloud active defense lets you deploy decoys right into your cloud applications, putting adversaries into a dilemma: to hack or not to hack?
* [StrutsHoneypot](https://github.com/Cymmetria/StrutsHoneypot) ⭐ 73 | 🐛 0 | 🌐 PHP | 📅 2017-03-24 - Struts Apache 2 based honeypot as well as a detection module for Apache 2 servers.
* [phpmyadmin\_honeypot](https://github.com/gfoss/phpmyadmin_honeypot) ⭐ 70 | 🐛 3 | 🌐 PHP | 📅 2018-02-11 - Simple and effective phpMyAdmin honeypot.
* [owa-honeypot](https://github.com/joda32/owa-honeypot) ⭐ 69 | 🐛 2 | 🌐 HTML | 📅 2023-05-02 - A basic flask based Outlook Web Honeypot.
* [WebTrap](https://github.com/IllusiveNetworks-Labs/WebTrap) ⭐ 68 | 🐛 2 | 🌐 Python | 📅 2018-03-28 - Designed to create deceptive webpages to deceive and redirect attackers away from real websites.
* [modpot](https://github.com/referefref/modpot) ⭐ 64 | 🐛 0 | 🌐 HTML | 📅 2024-05-08 - Modular web application honeypot framework and management application written in Golang, making use of gin framework.
* [drupo](https://github.com/d1str0/drupot) ⭐ 59 | 🐛 0 | 🌐 HTML | 📅 2019-07-14 - Drupal Honeypot.
* [basic-auth-pot (bap)](https://github.com/bjeborn/basic-auth-pot) ⭐ 56 | 🐛 0 | 🌐 Python | 📅 2015-01-15 - HTTP Basic Authentication honeypot.
* [honeyhttpd](https://github.com/bocajspear1/honeyhttpd) ⭐ 55 | 🐛 7 | 🌐 Python | 📅 2024-06-29 - Python-based web server honeypot builder.
* [Nodepot](https://github.com/schmalle/Nodepot) ⭐ 50 | 🐛 1 | 🌐 HTML | 📅 2015-08-23 - NodeJS web application honeypot.
* [bwpot](https://github.com/graneed/bwpot) ⭐ 31 | 🐛 0 | 🌐 Shell | 📅 2019-03-10 - Breakable Web applications honeyPot.
* [honeyup](https://github.com/LogoiLab/honeyup) ⭐ 31 | 🐛 0 | 🌐 Rust | 📅 2025-04-19 - An uploader honeypot designed to look like poor website security.
* [Lophiid](https://github.com/mrheinen/lophiid/) ⚠️ Archived - Distributed web application honeypot to interact with large scale exploitation attempts.
* [mir4ge-nginx](https://github.com/b44x/mir4ge-nginx) ⭐ 29 | 🐛 0 | 🌐 Python | 📅 2026-12-28 - nginx module that sets honeypot traps for web scanners and AI pentest agents: believable decoy files, 404-burst detection, payload signatures and silent tarpit bans.
* [Express honeypot](https://github.com/christophe77/express-honeypot) ⭐ 21 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-09 - RFI & LFI honeypot using nodeJS and express.
* [smart-honeypot](https://github.com/freak3dot/smart-honeypot) ⭐ 18 | 🐛 0 | 🌐 PHP | 📅 2014-04-19 - PHP Script demonstrating a smart honey pot.
* [Servletpot](https://github.com/schmalle/servletpot) ⭐ 17 | 🐛 0 | 🌐 Java | 📅 2013-05-12 - Web application Honeypot.
* [tomcat-manager-honeypot](https://github.com/helospark/tomcat-manager-honeypot) ⭐ 12 | 🐛 0 | 🌐 Java | 📅 2017-08-27 - Honeypot that mimics Tomcat manager endpoints. Logs requests and saves attacker's WAR file for later study.
* [flux](https://github.com/andrewmichaelsmith/flux) ⭐ 7 | 🐛 2 | 🌐 Python | 📅 2026-11-01 - Dynamic Web Honeypot with Canary Token Integration.
* [MirageMesh](https://github.com/Parsa-Emami/Miragemesh) ⭐ 5 | 🐛 11 | 🌐 Go | 📅 2026-12-30 - Self-hosted HTTP honeypot monitoring with authenticated sensors, durable offline spooling, and scoped incident review.
* [PasitheaHoneypot](https://github.com/Marist-Innovation-Lab/PasitheaHoneypot) ⭐ 5 | 🐛 0 | 🌐 Java | 📅 2018-04-24 - RestAPI honeypot.
* [iis-honeypot](https://github.com/gncnpk/nemesiis-honeypot) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2026-12-29 - Low-interaction IIS honeypot for NemesIIS CVE-2026-142748, logs exploit attempts as JSON, publishes IoCs and sample logs, optional AbuseIPDB/Spamhaus reporting.
* [Net Ward](https://github.com/Dragon-Lady/netward-standalone) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-23 - Local reverse proxy that answers known scanner probes with decoy responses and logs them, shielding small HTTP services.
* [sanadamaru](https://github.com/mamorune-com/sanadamaru) ⭐ 1 | 🐛 1 | 🌐 Python | 📅 2026-12-03 - Dependency-free decoy endpoints and fake API keys for Python ASGI/WSGI apps.
* [nginx-scanner-trap](https://github.com/gistrec/nginx-scanner-trap) ⭐ 0 | 🐛 0 | 🌐 Shell | 📅 2026-08-21 - One-script honeypot for existing nginx servers: the first probe of paths like /.env or /.git gets the bot banned on all ports via fail2ban and nftables.
* [Google Hack Honeypot](http://ghh.sourceforge.net) - Designed to provide reconnaissance against attackers that use search engines as a hacking tool against your resources. ⚠ site down
* [nginx-honeypot](https://github.com/GetPageSpeed/nginx-honeypot) - A simple honeypot based on NGINX configuration that logs and blocks bots scanning for vulnerabilities.
* [Shadow Daemon](https://shadowd.zecure.org/overview/introduction/) - Modular Web Application Firewall / High-Interaction Honeypot for PHP, Perl, and Python apps.
* [shockpot](https://github.com/threatstream/shockpot) - WebApp Honeypot for detecting Shell Shock exploit attempts.
* Snare/Tanner - successors to Glastopf
  * [Snare](https://github.com/mushorg/snare) ⭐ 487 | 🐛 34 | 🌐 Python | 📅 2024-06-10 - Super Next generation Advanced Reactive honeypot.
  * [Tanner](https://github.com/mushorg/tanner) ⭐ 236 | 🐛 32 | 🌐 Python | 📅 2024-08-19 - Evaluating SNARE events.
* WordPress honeypots
  * [wordpot](https://github.com/gbrindisi/wordpot) ⭐ 191 | 🐛 3 | 🌐 CSS | 📅 2023-02-07 - WordPress Honeypot.
  * [HonnyPotter](https://github.com/MartinIngesen/HonnyPotter) ⭐ 36 | 🐛 1 | 🌐 PHP | 📅 2018-01-18 - WordPress login honeypot for collection and analysis of failed login attempts.
  * [HoneyPress](https://github.com/kungfuguapo/HoneyPress) ⭐ 9 | 🐛 1 | 🌐 PHP | 📅 2020-11-19 - Python based WordPress honeypot in a Docker container.
  * [WebDecoy](https://github.com/WebDecoy/wordpress-plugin) ⭐ 1 | 🐛 1 | 🌐 PHP | 📅 2026-12-31 - Zero-configuration WordPress plugin with invisible honeypot fields, behavioral analysis, and SHA-256 proof-of-work challenges to detect bots, headless browsers, and automation frameworks.
* Form / anti-spam honeypots (deception for bots, not attack engagement)
  * [Laravel Application Honeypot](https://github.com/msurguy/Honeypot) ⭐ 437 | 🐛 10 | 🌐 PHP | 📅 2026-04-08 - Simple spam prevention package for Laravel applications.
  * [FCaptcha](https://github.com/WebDecoy/FCaptcha) ⭐ 331 | 🐛 2 | 🌐 JavaScript | 📅 2026-12-30 - Self-hosted CAPTCHA that acts as an inline honeypot, detecting bots and vision AI agents through 40+ behavioral signals, headless browser fingerprinting, and SHA-256 proof of work.
  * [EoHoneypotBundle](https://github.com/eymengunay/EoHoneypotBundle) ⭐ 39 | 🐛 6 | 🌐 PHP | 📅 2026-12-08 - Honeypot type for Symfony2 forms.
  * [wp-smart-honeypot](https://github.com/freak3dot/wp-smart-honeypot) ⭐ 29 | 🐛 5 | 🌐 PHP | 📅 2017-10-13 - WordPress plugin to reduce comment spam with a smarter honeypot.
  * [stack-honeypot](https://github.com/CHH/stack-honeypot) ⭐ 24 | 🐛 0 | 🌐 PHP | 📅 2014-01-30 - Inserts a trap for spam bots into responses.

### AI / LLM Honeypots

* [Krawl](https://github.com/BlessedRebuS/Krawl) ⭐ 863 | 🐛 7 | 🌐 Python | 📅 2026-12-31 - Lightweight deception server and anti-crawler that deploys realistic fake web applications with low-hanging vulnerabilities and randomly generated decoy data.
* [galah](https://github.com/0x4D31/galah) ⭐ 685 | 🐛 12 | 🌐 Go | 📅 2025-07-24 - An LLM-powered web honeypot using the OpenAI API.
* [agent-canary](https://github.com/DorianChn/agent-canary) ⭐ 93 | 🐛 21 | 🌐 JavaScript | 📅 2026-12-30 - Canary tripwires for AI coding agents: inert decoy MCP tools (fake wire transfer, prod-secrets reader, sudo shell) plus unique canary tokens planted in honeypot files; any touch is a zero-false-positive signal that the agent was hijacked by prompt injection.
* [TuringPot](https://github.com/tracebit-com/turingpot) ⭐ 77 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-19 - Web honeypot that detects AI agents and autonomous offensive frameworks by timing how quickly visitors solve puzzles, logging source IPs and JA4 fingerprints.
* [OpenAIPot](https://github.com/referefref/OpenAIPot) ⭐ 28 | 🐛 0 | 🌐 Go | 📅 2026-12-30 - OpenAI API compatible honeypot gateway that serves lure API keys and prompt injection to attackers while passing valid requests through.
* [Adaptive AI Honeypot System](https://github.com/Varunpoojari/Adaptive_AI_Honeypot_System) ⭐ 6 | 🐛 0 | 🌐 Python | 📅 2027-01-01 - ML-driven adaptive honeypot with attacker behavioural profiling and reinforcement learning.
* [agent-trap](https://github.com/iam1980/agent-trap) ⭐ 5 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-30 - Web deception kit that detects, fingerprints and attributes AI agents and scanners with a deterministic fake admin maze and per-visitor canary credentials (Docker, Express, Next.js, Cloudflare Workers).
* [PromptPot](https://github.com/ta-061/promptpot) ⭐ 5 | 🐛 9 | 🌐 Python | 📅 2026-07-23 - Low interaction honeypot imitating HTTP APIs of local LLM/AI services (Ollama, LM Studio, vLLM, Gradio, ComfyUI) and logging full requests including prompts, standalone or alongside T-Pot.
* [MIRAGE Agent Testbed](https://github.com/olus85/mirage-agent-testbed) ⭐ 0 | 🐛 0 | 📅 2026-12-23 - Public, zero-egress live AI-agent and MCP honeypot testbed exposing MCP (2025-06-18), OpenAI/Anthropic/Ollama APIs, an llms.txt canary labyrinth, and a pure-Python emulated A100 SSH shell with probe scripts.
* [GenAIPot](https://github.com/ls1911/GenAIPot) - The first A.I based open source honeypot. Supports POP3 and SMTP protocols and generates content using A.I based on user description.
  * [HoneyGPT](https://github.com/zyw-286/HoneyGPT) ⭐ 14 | 🐛 0 | 🌐 JavaScript | 📅 2026-06-11 - LLM-powered SSH/Telnet honeypot on Cowrie that analyzes attacker intent in real time and returns intent-tailored, stateful responses to prolong engagement at low cost, while logging attack behavior for analysis (Computer Networks 2026).

### Service Honeypots

* [beelzebub](https://github.com/mariocandela/beelzebub) ⭐ 2,357 | 🐛 11 | 🌐 Go | 📅 2027-01-02 - A secure honeypot framework, extremely easy to configure by yaml 🚀
* [pyrdp](https://github.com/gosecure/pyrdp) ⭐ 1,792 | 🐛 62 | 🌐 Python | 📅 2026-05-13 - RDP man-in-the-middle and library for Python 3 with the ability to watch connections live or after the fact.
* [RDPy](https://github.com/citronneur/rdpy) ⭐ 1,732 | 🐛 78 | 🌐 Python | 📅 2021-06-28 - Microsoft Remote Desktop Protocol (RDP) honeypot implemented in Python.
* [honeytrap](https://github.com/honeytrap/honeytrap) ⭐ 1,315 | 🐛 148 | 🌐 Go | 📅 2023-10-09 - Advanced Honeypot framework written in Go that can be connected with other honeypot software. *(the older tillmannw/honeytrap is listed under Historic)*
* [Artillery](https://github.com/BinaryDefense/artillery) ⭐ 1,040 | 🐛 25 | 🌐 Python | 📅 2022-01-06 - Open-source blue team tool designed to protect Linux and Windows operating systems through multiple methods.
* [honeypots](https://github.com/qeeqbox/honeypots) ⭐ 996 | 🐛 14 | 🌐 Python | 📅 2025-12-03 - 25 different honeypots in a single pypi package! (dns, ftp, httpproxy, http, https, imap, mysql, pop3, postgres, redis, smb, smtp, socks5, ssh, telnet, vnc, mssql, elastic, ldap, ntp, memcache, snmp, oracle, sip and irc).
* [dionaea](https://github.com/DinoTools/dionaea) ⭐ 831 | 🐛 65 | 🌐 Python | 📅 2024-08-01 - Home of the dionaea honeypot.
* [HoneyPy](https://github.com/foospidy/HoneyPy) ⚠️ Archived - Low interaction honeypot.
* [ADBHoney](https://github.com/huuck/ADBHoney) ⭐ 182 | 🐛 3 | 🌐 Python | 📅 2025-03-05 - Low interaction honeypot that simulates an Android device running Android Debug Bridge (ADB) server process.
* [rdppot](https://github.com/kryptoslogic/rdppot) ⭐ 71 | 🐛 0 | 🌐 Python | 📅 2019-06-06 - RDP honeypot.
* [Ensnare](https://github.com/ahoernecke/ensnare) ⭐ 68 | 🐛 3 | 🌐 Ruby | 📅 2017-04-18 - Easy to deploy Ruby honeypot.
* [ddospot](https://github.com/aelth/ddospot) ⭐ 64 | 🐛 3 | 🌐 Python | 📅 2020-12-27 - NTP, DNS, SSDP, Chargen and generic UDP-based amplification DDoS honeypot.
* [honeyntp](https://github.com/fygrave/honeyntp) ⭐ 57 | 🐛 1 | 🌐 Python | 📅 2014-03-27 - NTP logger/honeypot.
* [honeypot-camera](https://github.com/alexbredo/honeypot-camera) ⭐ 53 | 🐛 1 | 🌐 Python | 📅 2015-06-18 - Observation camera honeypot.
* [SMB Honeypot](https://github.com/r0hi7/HoneySMB) ⭐ 50 | 🐛 5 | 🌐 Python | 📅 2021-03-28 - High interaction SMB service honeypot capable of capturing wannacry-like Malware.
* [honeyport](https://github.com/securitygeneration/Honeyport) ⭐ 46 | 🐛 0 | 🌐 Shell | 📅 2017-02-22 - Simple honeyport written in Bash and Python.
* [troje](https://github.com/dutchcoders/troje/) ⭐ 45 | 🐛 0 | 🌐 Go | 📅 2014-08-12 - Honeypot that runs each connection with the service within a separate LXC container.
* [Helix](https://github.com/Zeerg/helix-honeypot) ⭐ 44 | 🐛 0 | 🌐 Go | 📅 2026-10-02 - K8s API Honeypot with Active Defense Capabilities.
* [dhp](https://github.com/ciscocsirt/dhp) ⭐ 34 | 🐛 1 | 🌐 Python | 📅 2020-10-06 - Simple Docker Honeypot server emulating small snippets of the Docker HTTP API.
* [honeypot-ftp](https://github.com/alexbredo/honeypot-ftp) ⭐ 34 | 🐛 5 | 🌐 Python | 📅 2024-01-22 - FTP Honeypot.
* [ESP-Watchtower](https://github.com/prasadabhishek/esp-watchtower) ⭐ 33 | 🐛 1 | 🌐 C++ | 📅 2026-10-29 - Autonomous low-cost hardware sentinel and canary honeypot for ESP8266 emulating Telnet, HTTP, and RTSP services with LittleFS persistence and Discord alerting.
* [WebLogic honeypot](https://github.com/Cymmetria/weblogic_honeypot) ⭐ 33 | 🐛 3 | 🌐 Python | 📅 2020-04-25 - Low interaction honeypot to detect CVE-2017-10271 in the Oracle WebLogic Server component of Oracle Fusion Middleware.
* [honeycomb\_plugins](https://github.com/Cymmetria/honeycomb_plugins) ⭐ 26 | 🐛 46 | 🌐 HTML | 📅 2023-10-19 - Plugin repository for Honeycomb, the honeypot framework by Cymmetria.
* [Tom's Honeypot](https://github.com/inguardians/toms_honeypot) ⭐ 26 | 🐛 0 | 🌐 Python | 📅 2015-04-27 - Low interaction Python honeypot.
* [Honeyprint](https://github.com/glaslos/honeyprint) ⭐ 21 | 🐛 0 | 🌐 Python | 📅 2016-01-28 - Printer honeypot.
* [Honeygrove](https://github.com/UHH-ISS/honeygrove) ⭐ 20 | 🐛 7 | 🌐 HTML | 📅 2021-06-07 - Multi-purpose modular honeypot based on Twisted.
* [MICROS honeypot](https://github.com/Cymmetria/micros_honeypot) ⭐ 18 | 🐛 2 | 🌐 ASP | 📅 2018-09-25 - Low interaction honeypot to detect CVE-2018-2636 in the Oracle Hospitality Simphony component of Oracle Hospitality Applications (MICROS).
* [Spip-Go](https://github.com/honeylabshq/Spip-Go) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2027-01-01 - Network sensor written in Go that listens on all TCP ports and captures full attack payloads (TLS included), with low-interaction Redis and Telnet responders to elicit second-stage requests.
* [cupspot-2024-47177](https://github.com/referefref/cupspot-2024-47177) ⭐ 8 | 🐛 0 | 🌐 Python | 📅 2026-12-30 - CUPS (IPP) honeypot for detecting exploitation attempts against CVE-2024-47177.
* [node-ftp-honeypot](https://github.com/christophe77/node-ftp-honeypot) ⭐ 6 | 🐛 0 | 🌐 JavaScript | 📅 2026-10-09 - FTP server honeypot in JS.
* [Echidra](https://github.com/Qyleron/EchidraOSS) ⭐ 5 | 🐛 7 | 🌐 Python | 📅 2027-01-01 - Open-source multi-protocol honeypot with SSH, HTTP, FTP, and Telnet decoys, MITRE ATT\&CK-based attacker behavior classification, threat intelligence, and a live dashboard.
* [DolosHoneypot](https://github.com/Marist-Innovation-Lab/DolosHoneypot) ⭐ 4 | 🐛 0 | 🌐 CSS | 📅 2018-04-23 - SDN (software defined networking) honeypot.
* [AMTHoneypot](https://github.com/packetflare/amthoneypot) - Honeypot for Intel's AMT Firmware Vulnerability CVE-2017-5689.
* [honeydb](https://honeydb.io/downloads) - Multi-service honeypot that is easy to deploy and configure. Can be configured to send interaction data to HoneyDB's centralized collectors for access via REST API.
* [Lyrebird](https://hub.docker.com/r/lyrebird/honeypot-base/) - Modern high-interaction honeypot framework.

### SSH Honeypots

* [endlessh](https://github.com/skeeto/endlessh) ⭐ 8,622 | 🐛 49 | 🌐 C | 📅 2024-06-03 - SSH tarpit that slowly sends an endless banner. (docker image)
* [cowrie](https://github.com/cowrie/cowrie) ⭐ 7,042 | 🐛 69 | 🌐 Python | 📅 2027-01-01 - Cowrie SSH Honeypot (based on kippo).
* [sshesame](https://github.com/jaksi/sshesame) ⭐ 1,790 | 🐛 17 | 🌐 Go | 📅 2024-10-21 - Fake SSH server that lets everyone in and logs their activity.
* [Kippo](https://github.com/desaster/kippo) ⭐ 1,719 | 🐛 83 | 🌐 Python | 📅 2023-11-19 - Medium interaction SSH honeypot.
* [ssh-honeypot](https://github.com/droberson/ssh-honeypot) ⭐ 677 | 🐛 11 | 🌐 C | 📅 2024-10-29 - Fake sshd that logs IP addresses, usernames, and passwords.
* [HonSSH](https://github.com/tnich/honssh) ⚠️ Archived - Logs all SSH communications between a client and server.
* [sshhipot](https://github.com/magisterquis/sshhipot) ⭐ 175 | 🐛 5 | 🌐 Go | 📅 2018-05-13 - High-interaction MitM SSH honeypot.
* [MockSSH](https://github.com/ncouture/MockSSH) ⭐ 133 | 🐛 10 | 🌐 Python | 📅 2026-11-07 - Mock an SSH server and define all commands it supports (Python, Twisted).
* [sshsyrup](https://github.com/mkishere/sshsyrup) ⭐ 100 | 🐛 6 | 🌐 Go | 📅 2019-02-25 - Simple SSH Honeypot with features to capture terminal activity and upload to asciinema.org.
* [twisted-honeypots](https://github.com/lanjelot/twisted-honeypots) ⭐ 87 | 🐛 3 | 🌐 Shell | 📅 2019-12-27 - SSH, FTP and Telnet honeypots based on Twisted.
* [hnypots-agent)](https://github.com/joshrendek/hnypots-agent) ⭐ 39 | 🐛 1 | 🌐 Go | 📅 2026-11-15 - SSH Server in Go that logs username and password combinations.
* [Kojoney2](https://github.com/madirish/kojoney2) ⭐ 39 | 🐛 3 | 🌐 Ruby | 📅 2015-01-06 - Low interaction SSH honeypot written in Python and based on Kojoney by Jose Antonio Coret.
* [sshForShits](https://github.com/traetox/sshForShits) ⭐ 39 | 🐛 1 | 🌐 Go | 📅 2020-04-08 - Framework for a high interaction SSH honeypot.
* [go0r](https://github.com/fzerorubigd/go0r) ⭐ 37 | 🐛 0 | 🌐 Go | 📅 2015-04-07 - Simple ssh honeypot in Golang.
* [go-sshoney](https://github.com/ashmckenzie/go-sshoney) ⚠️ Archived - SSH Honeypot.
* [honeypot.go](https://github.com/mdp/honeypot.go) ⭐ 31 | 🐛 0 | 🌐 Go | 📅 2013-12-20 - SSH Honeypot written in Go.
* [Blacknet](https://github.com/morian/blacknet) ⭐ 27 | 🐛 0 | 🌐 Python | 📅 2024-03-21 - Multi-head SSH honeypot system.
* [ssh-honeypot](https://github.com/amv42/sshd-honeypot) ⭐ 27 | 🐛 0 | 🌐 C | 📅 2018-12-20 - Modified version of the OpenSSH deamon that forwards commands to Cowrie where all commands are interpreted and returned.
* [ssh-auth-logger](https://github.com/JustinAzoff/ssh-auth-logger) ⭐ 26 | 🐛 4 | 🌐 Go | 📅 2026-05-29 - Low/zero interaction SSH authentication logging honeypot.
* [ssh-honeypotd](https://github.com/sjinks/ssh-honeypotd) ⭐ 20 | 🐛 3 | 🌐 C | 📅 2026-12-29 - Low-interaction SSH honeypot written in C.
* [Longitudinal Analysis of SSH Cowrie Honeypot Logs](https://github.com/deroux/longitudinal-analysis-cowrie) ⭐ 19 | 🐛 0 | 🌐 HTML | 📅 2022-11-14 - Python based command line tool to analyze cowrie logs over time.
* [DShield docker](https://github.com/xme/dshield-docker) ⭐ 16 | 🐛 3 | 🌐 Shell | 📅 2016-06-08 - Docker container running cowrie with DShield output enabled.
* [sshlowpot](https://github.com/magisterquis/sshlowpot) ⚠️ Archived - Yet another no-frills low-interaction SSH honeypot in Go.
* [gohoney](https://github.com/PaulMaddox/gohoney) ⭐ 14 | 🐛 1 | 🌐 Go | 📅 2013-12-12 - SSH honeypot written in Go.
* [honeyssh](https://github.com/ppacher/honeyssh) ⭐ 14 | 🐛 0 | 🌐 Go | 📅 2019-10-18 - Credential dumping SSH honeypot with statistics.
* [Kippo\_JunOS](https://github.com/gregcmartin/Kippo_JunOS) ⭐ 11 | 🐛 0 | 🌐 Python | 📅 2015-12-22 - Kippo configured to be a backdoored netscreen.
* [cowrie2neo](https://github.com/xlfe/cowrie2neo) ⭐ 8 | 🐛 0 | 🌐 Python | 📅 2017-10-16 - Parse cowrie honeypot logs into a neo4j database.
* [HUDINX](https://github.com/Cryptix720/HUDINX) ⭐ 8 | 🐛 1 | 🌐 Tcl | 📅 2019-04-30 - Tiny interaction SSH honeypot engineered in Python to log brute force attacks and, most importantly, the entire shell interaction performed by the attacker.
* [Malbait](https://github.com/batchmcnulty/Malbait) ⭐ 8 | 🐛 1 | 🌐 Perl | 📅 2024-04-27 - Simple TCP/UDP honeypot implemented in Perl.
* [ShardLure](https://github.com/hett-patell/ShardLure) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2026-12-21 - Wraps Cowrie to cluster attackers into identities by HASSH fingerprint, enrich them against threat-intel feeds, and share captured payloads to MalwareBazaar/URLhaus.
* [ssh-honey-gateway](https://github.com/referefref/ssh-honey-gateway) ⭐ 8 | 🐛 0 | 🌐 Go | 📅 2024-07-08 - SSH gateway that forwards connections with matching credentials or keys to deception environments and all others to the real server.
* [hived](https://github.com/sahilm/hived) ⭐ 4 | 🐛 0 | 🌐 Go | 📅 2017-08-28 - Golang-based honeypot.
* [BeeFlag](https://github.com/alexandru-rusuu/beeflag) ⭐ 1 | 🐛 0 | 🌐 Python | 📅 2026-12-16 - SSH and HTTP honeypot with a live dashboard, session replay and static analysis of uploaded files.
* [MIMIC](https://github.com/Kevin1S1/mimic-ssh-honeypot) ⭐ 1 | 🐛 2 | 🌐 Rust | 📅 2026-12-28 - Medium-to-high interaction SSH honeypot in Rust that runs as a pure in-memory state machine, with no real shell or filesystem access - enforced at compile time.
* [Kotivahdit toolkit](https://github.com/kotivahdit/toolkit) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-11-21 - Lightweight telnet/SSH/HTTP tarpits, fake Docker API, bait-file web trap and a detection-resistant LLM honeypot shim that answers fingerprinting probes with an isolated real shell.
* [ssh-auth-logger](https://github.com/GAS85/ssh-auth-logger) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2026-12-16 - Simple SSH and Telnet authentication logging honeypot with automatic AbuseIPDB reporting. Evolution of [ssh-auth-logger](https://github.com/JustinAzoff/ssh-auth-logger) ⭐ 26 | 🐛 4 | 🌐 Go | 📅 2026-05-29.
* [InnerWarden](https://github.com/InnerWarden/innerwarden) - Security agent with built-in SSH and HTTP honeypots featuring an LLM-powered interactive fake shell that captures credentials and attacker commands.
* [LongTail Log Analysis @ Marist College](http://longtail.it.marist.edu/honey/) - Analyzed SSH honeypot logs.

### Spam Traps

* [Mailoney](https://github.com/phin3has/mailoney) ⭐ 291 | 🐛 0 | 🌐 Python | 📅 2026-11-21 - SMTP honeypot written in python.
* [Shiva](https://github.com/shiva-spampot/shiva) ⭐ 138 | 🐛 9 | 🌐 Python | 📅 2025-03-31 - Spam Honeypot with Intelligent Virtual Analyzer.
* [SpamHAT](https://github.com/miguelraulb/spamhat) ⭐ 27 | 🐛 2 | 🌐 Perl | 📅 2016-06-01 - Spam Honeypot Tool.
* [SendMeSpamIDS.py](https://github.com/johestephan/VerySimpleHoneypot) ⚠️ Archived - Simple SMTP fetch all IDS and analyzer.
* [SMTPLLMPot](https://github.com/referefref/SMTPLLMPot) ⭐ 7 | 🐛 0 | 🌐 Shell | 📅 2023-12-01 - A super simple SMTP Honeypot built using GPT3.5
* [honeypot](https://github.com/jadb/honeypot) ⭐ 2 | 🐛 0 | 🌐 PHP | 📅 2016-01-23 - The Project Honey Pot un-official PHP SDK.
* [mailoney-ng](https://github.com/referefref/mailoney-ng) ⭐ 2 | 🐛 0 | 🌐 Python | 📅 2024-05-10 - Fork of Mailoney rewritten for current async libraries, with detection mitigation, daemonisation and extended logging.
* [Mail::SMTP::Honeypot](https://metacpan.org/pod/release/MIKER/Mail-SMTP-Honeypot-0.11/Honeypot.pm) - Perl module that appears to provide the functionality of a standard SMTP server.
* [Shiva The Spam Honeypot Tips And Tricks For Getting It Up And Running](https://www.pentestpartners.com/security-blog/shiva-the-spam-honeypot-tips-and-tricks-for-getting-it-up-and-running/)
* [Spamhole](http://www.spamhole.net/)
* [spamd](http://man.openbsd.org/cgi-bin/man.cgi?query=spamd%26apropos=0%26sektion=0%26manpath=OpenBSD+Current%26arch=i386%26format=html)

### ICS/SCADA Honeypots

* [Conpot](https://github.com/mushorg/conpot) ⭐ 1,566 | 🐛 35 | 🌐 Python | 📅 2026-12-26 - ICS/SCADA honeypot. *(duplicate conpot.org entry removed)*
* [GasPot](https://github.com/sjhilt/GasPot) ⭐ 152 | 🐛 0 | 🌐 Python | 📅 2026-12-02 - Veeder Root Gaurdian AST, common in the oil and gas industry.
* [HoneyPLC](https://github.com/sefcom/honeyplc) ⭐ 105 | 🐛 4 | 🌐 Pascal | 📅 2023-05-16 - Mimics multiple PLC devices, including Siemens and Rockwell.
* [gridpot](https://github.com/sk4ld/gridpot) ⭐ 62 | 🐛 3 | 🌐 C | 📅 2015-03-23 - Open source tools for realistic-behaving electric grid honeynets.
* [SCADA Honeynet](http://scadahoneynet.sourceforge.net) - Building Honeypots for Industrial Networks. ⚠ site down, see Historic
* [scada-honeynet (Digital Bond)](http://www.digitalbond.com/blog/2007/07/24/scada-honeynet-article-in-infragard-publication/) - Mimics many of the services from a popular PLC and better helps SCADA researchers understand potential risks of exposed control system devices. ⚠ site down, see Historic

### IoT and Router Honeypots

* [telnet-iot-honeypot](https://github.com/Phype/telnet-iot-honeypot) ⭐ 313 | 🐛 3 | 🌐 Python | 📅 2024-02-02 - Python telnet honeypot for catching botnet binaries.
* [HoneyThing](https://github.com/omererdem/honeything) ⭐ 129 | 🐛 4 | 🌐 Python | 📅 2016-03-16 - TR-069 Honeypot.
* [potd](https://github.com/lnslbrty/potd) ⚠️ Archived - Highly scalable low- to medium-interaction SSH/TCP honeypot designed for OpenWrt/IoT devices leveraging several Linux kernel features, such as namespaces, seccomp and thread capabilities.
* [Kako](https://github.com/darkarnium/kako) ⚠️ Archived - Honeypots for a number of well known and deployed embedded device vulnerabilities.
* [WAPot](https://github.com/lcashdol/WAPot) ⭐ 22 | 🐛 0 | 🌐 CSS | 📅 2018-11-14 - Honeypot that can be used to observe traffic directed at home routers.
* [Honeypot-32764](https://github.com/knalli/honeypot-for-tcp-32764) ⚠️ Archived - Honeypot for router backdoor (TCP 32764).
* [ESP-Watchtower](#) — see Service Honeypots (hardware, cross-listed).

### Client Honeypots (Honeyclients)

* [Jsunpack-n](https://github.com/urule99/jsunpack-n) ⭐ 169 | 🐛 30 | 🌐 Python | 📅 2015-04-02
* [YALIH (Yet Another Low Interaction Honeyclient)](https://github.com/Masood-M/yalih) ⭐ 68 | 🐛 1 | 🌐 Python | 📅 2019-06-18 - Low-interaction client honeypot designed to detect malicious websites through signature, anomaly, and pattern matching techniques.
* [HoneySpider Network](https://github.com/CERT-Polska/hsn2-bundle) ⚠️ Archived - Highly-scalable system integrating multiple client honeypots to detect malicious websites.
* [PhoneyC](https://github.com/honeynet/phoneyc) ⭐ 26 | 🐛 0 | 🌐 C | 📅 2015-05-22 - Python honeyclient (later replaced by Thug).
* [Capture-HPC-NG](https://github.com/CERT-Polska/HSN-Capture-HPC-NG) ⚠️ Archived
* [Capture-HPC-Linux](https://redmine.honeynet.org/projects/linux-capture-hpc/wiki)
* [Capture-HPC](https://projects.honeynet.org/capture-hpc) - High interaction client honeypot (also called honeyclient).
* [CWSandbox / GFI Sandbox](https://www.gfi.com/products-and-solutions/all-products)
* [HoneyBOT](http://www.atomicsoftwaresolutions.com/)
* [HoneyC](https://projects.honeynet.org/honeyc)
* [HoneyWeb](https://code.google.com/archive/p/gsoc-honeyweb/) - Web interface created to manage and remotely share Honeyclients resources.
* [MonkeySpider](http://monkeyspider.sourceforge.net)
* [Pwnypot](https://github.com/shjalayeri/pwnypot) - High Interaction Client Honeypot.
* [Rumal](https://github.com/thugs-rumal/) - Thug's Rumāl: a Thug's dress and weapon.
* [Shelia](https://www.cs.vu.nl/~herbertb/misc/shelia/) - Client-side honeypot for attack detection.
* [Thug Distributed Task Queuing](https://thug-distributed.readthedocs.io/en/latest/index.html)
* [Thug](https://buffer.github.io/thug/) - Python-based low-interaction honeyclient.
* [Trigona](https://www.honeynet.org/project/Trigona)
* [URLQuery](https://urlquery.net/)

### Honeytokens

* [CanaryTokens](https://github.com/thinkst/canarytokens) ⭐ 2,375 | 🐛 7 | 🌐 Python | 📅 2026-12-08 - Self-hostable honeytoken generator and reporting dashboard; demo version available at CanaryTokens.org.
* [HoneyLambda](https://github.com/0x4D31/honeylambda) ⭐ 527 | 🐛 4 | 🌐 Python | 📅 2026-09-18 - Simple, serverless application designed to create and monitor URL honeytokens, on top of AWS Lambda and Amazon API Gateway.
* [dcept](https://github.com/secureworks/dcept) ⭐ 502 | 🐛 4 | 🌐 Python | 📅 2022-07-13 - Tool for deploying and detecting use of Active Directory honeytokens.
* [Honeybits](https://github.com/0x4D31/honeybits) ⚠️ Archived - Simple tool designed to enhance the effectiveness of your traps by spreading breadcrumbs and honeytokens across your production servers and workstations to lure the attacker toward your honeypots.
* [honeyku](https://github.com/0x4D31/honeyku) ⚠️ Archived - Heroku-based web honeypot that can be used to create and monitor fake HTTP endpoints (i.e. honeytokens).
* [Lure](https://github.com/SilentMesh-Systems/Lure) ⭐ 9 | 🐛 0 | 🌐 Python | 📅 2027-01-02 - Self-hosted credential honeytokens that alert when a decoy credential is used.
* [BaitGuard](https://github.com/socialtommy/BaitGuard) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2026-12-17 - Windows bait-file guard that plants decoy wallets, browser credential stores and documents, and freezes any process that touches them.
* [AgentDecoy](https://github.com/KyleClouthier/agentdecoy) ⚠️ Archived - Web decoys and honeytokens for the AI-agent era: fake .env files, AI API keys, MCP configs and admin logins that log and label scripts versus AI agents (Express, Next.js, Cloudflare Workers, Firebase, PHP).
* [Honeytokens as Code](https://github.com/Dradradre/honeytokens-as-code) ⭐ 2 | 🐛 4 | 🌐 TypeScript | 📅 2027-01-01 - MCP server, agent skill and CLI that let AI coding agents plant AWS canary keys and webhook honeytokens in repositories, with CloudTrail, Slack and Discord alerts.
* [Compass](https://github.com/beamreach-ai/compass) ⭐ 0 | 🐛 35 | 🌐 Python | 📅 2026-12-23 - Plants honeytokens (decoy AWS IAM keys, database passwords, SSH keys, S3 objects) in AWS workloads as Terraform pull requests and alerts when one is used; see the [guide to AWS canary credentials](https://beamreach.ai/docs/aws-canary-credentials.html).
* [Decoy](https://github.com/nizartuanku/decoy) ⭐ 0 | 🐛 0 | 🌐 Go | 📅 2027-01-02 - Self-hosted canary tokens and honeypot services in a single Go binary; web tokens, document beacons, and traps that log every credential tried.
* [decoy-kit](https://github.com/falsetrailhq/decoy-kit) ⭐ 0 | 🐛 0 | 🌐 JavaScript | 📅 2026-11-25 - Self-hosted generator and listener for honeytoken files (.env, kubeconfig, MCP client config, .git-credentials, .npmrc, SSH config) that alert when their credentials are used against your own domain.
* [Tracebit Community Edition](https://tracebit.com/) - Online free canary tokens (AWS, SSH, Email, Web).

### Anti-Honeypot / Honeypot Detection

* [honeydet](https://github.com/referefref/honeydet) ⭐ 118 | 🐛 0 | 🌐 Go | 📅 2026-12-29 - Signature based honeypot detector tool written in Golang.
* [kippo\_detect](https://github.com/andrew-morris/kippo_detect) ⭐ 60 | 🐛 0 | 🌐 Python | 📅 2014-12-10 - Offensive component that detects the presence of the kippo honeypot.
* [canarytokendetector](https://github.com/referefref/canarytokendetector) ⭐ 27 | 🐛 0 | 🌐 Shell | 📅 2023-12-09 - Tool for detection and nullification of Thinkst CanaryTokens.
* [potsnitch](https://github.com/f0rw4rd/potsnitch) ⭐ 17 | 🐛 0 | 🌐 Python | 📅 2026-06-14 - Honeypot detection toolkit with protocol fingerprinting for 25+ honeypot types.

### Dynamic Deception and Moving Target Defense

* [sinon](https://github.com/referefref/sinon) ⭐ 85 | 🐛 0 | 🌐 Go | 📅 2024-12-04 - Automates burn-in of Windows deception hosts (user personalisation, application installs, web browsing) so they look lived-in.
* [Mimicry](https://github.com/chaitin/mimicry) ⭐ 62 | 🐛 0 | 🌐 Dockerfile | 📅 2026-03-20 - Dynamic deception tool that actively deceives an attacker during exploitation and post-exploitation.
* [howls-moving-docker](https://github.com/referefref/howls-moving-docker) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2024-08-20 - Moving target defence orchestration for Docker containers.
* [proxmox-moving-castle](https://github.com/referefref/proxmox-moving-castle) ⭐ 4 | 🐛 0 | 🌐 Python | 📅 2024-08-14 - Moving target defence orchestration for Proxmox LXC containers and VMs.

### Other and Specialty Honeypots

* [OpenCanary](https://github.com/thinkst/opencanary) ⭐ 3,294 | 🐛 22 | 🌐 Python | 📅 2026-12-22 - Modular and decentralised honeypot daemon that runs several canary versions of services that alerts when a service is (ab)used.
* [fapro](https://github.com/fofapro/fapro) ⭐ 1,615 | 🐛 14 | 🌐 Python | 📅 2025-01-02 - Fake Protocol Server.
* [Heralding](https://github.com/johnnykv/heralding) ⭐ 400 | 🐛 19 | 🌐 Python | 📅 2024-05-21 - Credentials catching honeypot.
* [Honeypot (Discord)](https://github.com/RiskyMH/Honeypot) ⭐ 392 | 🐛 4 | 🌐 TypeScript | 📅 2027-01-02 - A Discord honeypot that uses decoy channels to detect and automatically remove malicious accounts.
* [glutton](https://github.com/mushorg/glutton) ⭐ 314 | 🐛 14 | 🌐 Go | 📅 2026-12-26 - All eating honeypot.
* [Bluepot](https://github.com/andrewmichaelsmith/bluepot) ⭐ 279 | 🐛 4 | 🌐 Java | 📅 2026-04-02 - Bluetooth honeypot.
* [miniprint](https://github.com/sa7mon/miniprint) ⭐ 202 | 🐛 18 | 🌐 Python | 📅 2023-07-09 - A medium interaction printer honeypot.
* [Hontel](https://github.com/stamparm/hontel) ⭐ 165 | 🐛 0 | 🌐 Python | 📅 2019-03-05 - Telnet Honeypot.
* [Masscanned](https://github.com/ivre/masscanned) ⭐ 141 | 🐛 11 | 🌐 Rust | 📅 2026-06-17 - Let's be scanned. A low-interaction honeypot focused on network scanners and bots. It integrates very well with IVRE to build a self-hosted alternative to GreyNoise.
* [CitrixHoneypot](https://github.com/MalwareTech/CitrixHoneypot) ⭐ 122 | 🐛 2 | 🌐 HTML | 📅 2020-01-15 - Detect and log CVE-2019-19781 scan and exploitation attempts.
* [MTPot](https://github.com/Cymmetria/MTPot) ⭐ 106 | 🐛 0 | 🌐 Python | 📅 2017-03-20 - Open Source Telnet Honeypot, focused on Mirai malware.
* [Log4Pot](https://github.com/thomaspatzke/Log4Pot) ⭐ 94 | 🐛 0 | 🌐 Python | 📅 2024-11-29 - A honeypot for the Log4Shell vulnerability (CVE-2021-44228).
* [NOVA](https://github.com/DataSoft/Nova) ⭐ 82 | 🐛 6 | 🌐 C++ | 📅 2023-06-08 - Uses honeypots as detectors, looks like a complete system.
* [ciscoasa\_honeypot](https://github.com/cymmetria/ciscoasa_honeypot) ⭐ 55 | 🐛 5 | 🌐 JavaScript | 📅 2018-11-23 - A low interaction honeypot for the Cisco ASA component capable of detecting CVE-2018-0101, a DoS and remote code execution vulnerability.
* [UDPot Honeypot](https://github.com/jekil/UDPot) ⭐ 50 | 🐛 0 | 🌐 Python | 📅 2026-01-23 - Simple UDP/DNS honeypot scripts.
* [go-HoneyPot](https://github.com/Mojachieee/go-HoneyPot) ⭐ 49 | 🐛 0 | 🌐 Go | 📅 2019-10-05 - Honeypot server written in Go.
* [portlurker](https://github.com/bartnv/portlurker) ⭐ 35 | 🐛 1 | 🌐 Rust | 📅 2026-11-04 - Port listener in Rust with protocol guessing and safe string display.
* [dicompot](https://github.com/nsmfoo/dicompot) ⭐ 29 | 🐛 2 | 🌐 Go | 📅 2027-01-01 - DICOM Honeypot.
* [medpot](https://github.com/schmalle/medpot) ⭐ 27 | 🐛 4 | 🌐 Go | 📅 2024-05-20 - HL7 / FHIR honeypot.
* [imap-honey](https://github.com/yvesago/imap-honey) ⭐ 26 | 🐛 0 | 🌐 Go | 📅 2022-04-22 - IMAP honeypot written in Golang.
* [HoneyWRT](https://github.com/CanadianJeff/honeywrt) ⭐ 25 | 🐛 2 | 🌐 Python | 📅 2015-08-25 - Low interaction Python honeypot designed to mimic services or ports that might get targeted by attackers.
* [OpenFlow Honeypot (OFPot)](https://github.com/upa/ofpot) ⭐ 25 | 🐛 0 | 🌐 Python | 📅 2013-01-05 - Redirects traffic for unused IPs to a honeypot, built on POX.
* [Damn Simple Honeypot (DSHP)](https://github.com/naorlivne/dshp) ⭐ 18 | 🐛 0 | 🌐 Python | 📅 2016-05-31 - Honeypot framework with pluggable handlers.
* [SIREN](https://github.com/blaverick62/SIREN) ⭐ 15 | 🐛 0 | 🌐 Python | 📅 2018-03-17 - Semi-Intelligent HoneyPot Network - HoneyNet Intelligent Virtual Environment.
* [FortiGate SSL-VPN Honeypot](https://github.com/PeterGabaldon/Fortigate.VPN-SSL.Honeypot) ⭐ 13 | 🐛 0 | 🌐 Python | 📅 2026-06-28 - Mimics FortiGate SSL-VPN devices to capture brute-force attempts, symlink exploit probes, and malicious IP telemetry.
* [go-emulators](https://github.com/kingtuna/go-emulators) ⭐ 12 | 🐛 0 | 🌐 Go | 📅 2016-02-28 - Honeypot Golang emulators.
* [Yet Another Fake Honeypot (YAFH)](https://github.com/fnzv/YAFH) ⭐ 10 | 🐛 0 | 🌐 Go | 📅 2017-12-08 - Simple honeypot written in Go.
* [arctic-swallow](https://github.com/ajackal/arctic-swallow) ⭐ 3 | 🐛 0 | 🌐 Python | 📅 2018-07-26 - Low interaction honeypot.
* [proxea](https://github.com/proxea/proxea) ⭐ 3 | 🐛 1 | 🌐 Go | 📅 2026-12-16 - Self-hosted defensive reverse proxy built on active deception: honeypot paths, canary URLs, credential canaries, ghost tarpits, and an infinite poison maze for hostile crawlers.
* [TelnetHoney](https://github.com/balte/TelnetHoney) ⭐ 2 | 🐛 0 | 🌐 C# | 📅 2016-01-20 - Simple telnet honeypot.
* [HoneySat](https://github.com/HoneySat/honeysat-deploy) ⭐ 1 | 🐛 0 | 🌐 JavaScript | 📅 2025-07-08 - Mimics multiple satellite missions.
* [Droidbox](https://github.com/pjlopez/droidbox) - Dynamic analysis of Android apps.
* [IPP Honey](https://gitlab.com/bontchev/ipphoney) - A honeypot for the Internet Printing Protocol.
* [KFSensor](http://www.keyfocus.net/kfsensor/) - Windows based honeypot Intrusion Detection System (IDS).
* [LaBrea](http://labrea.sourceforge.net/labrea-info.html) - Takes over unused IP addresses, and creates virtual servers that are attractive to worms, hackers, and other denizens of the Internet. ⚠ site down, see Historic
* [mwcollectd](https://www.openhub.net/p/mwcollectd) - Versatile malware collection daemon, uniting the best features of nepenthes and honeytrap.

### Botnet C2 Tools

* [Hale](https://github.com/pjlantz/Hale) ⭐ 201 | 🐛 2 | 🌐 Python | 📅 2022-05-23 - Botnet command and control monitor.
* [dnsMole](https://code.google.com/archive/p/dns-mole/) - Analyses DNS traffic and potentially detect botnet command and control server activity, along with infected hosts.

## Threat Intelligence Feeds

* [BlackDome](https://blackdome.ai/products/threat-intel) - Attacker IP blocklist from BlackDome's own honeypots, as plain text or JSON. Free with an account, 72 hours behind live; live data is paid. The IP lookup and attack map need no account.
* [CyberBriefing IOC Feeds API](https://cyberbriefing.info) - REST API with 63K+ active IOCs from 20+ feeds. Useful for cross-referencing honeypot-captured IPs and domains against known malicious indicators. Free tier available. ⚠ site unreachable when checked
* [jamesbrine.com.au](https://www.jamesbrine.com.au) - CVE exploitation intelligence, daily IP threat feeds and STIX2 reports from a global honeypot sensor network.
* [OffSeq Mirage Feed](https://feeds.offseq.com/) - Free daily attacker IPs, exploited CVEs, payload URLs and fingerprints from the OffSeq Mirage honeypot fleet, in firewall, SIEM, STIX 2.1 and MISP formats, CC BY 4.0.
* [SiberKapan](https://siberkapan.org) - Open-source threat intelligence platform operating its own honeypot network (HoneypotKapan) alongside FortiGate and nginx sensors, focused on threats targeting Turkish infrastructure. Official MISP default feed provider. Free IP/domain/malware-hash feeds in MISP, TAXII, STIX, TXT and JSON formats.

## Deployment and Management Platforms

* [T-Pot](https://github.com/dtag-dev-sec/tpotce) ⭐ 9,939 | 🐛 3 | 🌐 Shell | 📅 2027-01-01 - All in one honeypot appliance from telecom provider Deutsche Telekom. *(moved out of "Low interaction honeypot")*
* [Trapster Community](https://github.com/0xBallpoint/trapster-community) ⭐ 180 | 🐛 5 | 🌐 Python | 📅 2027-01-01 - Modular and easy to install Python Honeypot, with comprehensive alerting. *(fixed "Commmunity" typo)*
* [Dockerpot](https://github.com/mrschyte/dockerpot) ⭐ 152 | 🐛 0 | 🌐 Shell | 📅 2015-05-05 - Docker based honeypot.
* [HoneyWire](https://github.com/andreicscs/HoneyWire) ⭐ 127 | 🐛 8 | 🌐 Go | 📅 2026-08-28 - A fully distributed, self-hosted, zero-agent deception platform built on hardened distroless containers. Turn any linux box into a canary in under 60 seconds.
* [DemonHunter](https://github.com/RevengeComing/DemonHunter) ⭐ 62 | 🐛 1 | 🌐 Python | 📅 2018-04-29 - Low interaction honeypot server.
* [mhn-core-docker](https://github.com/MattCarothers/mhn-core-docker) ⭐ 35 | 🐛 1 | 🌐 Dockerfile | 📅 2022-03-28 - Core elements of the Modern Honey Network implemented in Docker.
* [Manuka](https://github.com/andrewmichaelsmith/manuka) ⭐ 26 | 🐛 2 | 🌐 Shell | 📅 2015-03-21 - Docker based honeypot (Dionaea and Kippo).
* [Docker honeynet](https://github.com/sreinhardt/Docker-Honeynet) ⭐ 22 | 🐛 0 | 🌐 Shell | 📅 2014-12-21 - Several Honeynet tools set up for Docker containers.
* [Melissae](https://github.com/ilostmypassword/Melissae-Honeypot-Framework) ⭐ 14 | 🐛 1 | 🌐 Python | 📅 2027-01-02 - Self-hosted honeypot fleet with distributed sensors (SSH, Telnet, FTP, HTTP, Modbus, MQTT and CVE decoys) reporting over mTLS to a central manager with rule-based scoring, attacker campaign clustering, shell session replay and STIX 2.1 export.
* [honey\_ports](https://github.com/run41/honey_ports) ⭐ 9 | 🐛 0 | 🌐 Shell | 📅 2019-10-26 - Very simple but effective docker deployed honeypot to detect port scanning in your environment.
* [honeyfs](https://github.com/referefref/honeyfs) ⭐ 9 | 🐛 1 | 🌐 Python | 📅 2026-12-12 - Tool to create artificial file systems for medium/high interaction honeypots.
* [Deceptionfield](https://github.com/ahmadjehad2000/deceptionfield) ⭐ 2 | 🐛 2 | 🌐 Python | 📅 2027-01-02 - Self-hosted, multi-tenant deception platform with network and endpoint decoys, canary tokens and honey cloud and identity credentials.
* [Dataforge Honeypot](https://github.com/carlvon1800/honeypot-detector) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-05-28 - Simple and effective honeypot system with real world penetration test experience. Single node at no charge.
* [Community Honey Network](https://communityhoneynetwork.readthedocs.io/en/stable/) - CHN aims to make deployments of honeypots and honeypot management tools easy and flexible. The default deployment method uses Docker Compose and Docker to deploy with a few simple commands.
* [Modern Honey Network](https://github.com/threatstream/mhn) - Multi-snort and honeypot sensor management, uses a network of VMs, small footprint SNORT installations, stealthy dionaeas, and a centralized server for management.
* [PHARM](http://www.nepenthespharm.com/) - Manage, report, and analyze your distributed Nepenthes instances.

## Data Collection and Sharing

* [HPFeeds](https://github.com/rep/hpfeeds/) ⭐ 219 | 🐛 6 | 🌐 Python | 📅 2023-10-19 - Lightweight authenticated publish-subscribe protocol.
* [cowrie2neo](#) - see SSH Honeypots (cross-listed).
* [HPfriends](http://hpfriends.honeycloud.net/#/home) - Honeypot data-sharing platform.
  * [hpfriends - real-time social data-sharing](https://heipei.io/sigint-hpfriends/) - Presentation about HPFriends feed system
* [Kippo-Malware](https://bruteforcelab.com/kippo-malware) - Python script that will download all malicious files stored as URLs in a Kippo SSH honeypot database.
  * [Kippo2ElasticSearch](https://bruteforcelab.com/kippo2elasticsearch) - Python script to transfer data from a Kippo SSH honeypot MySQL database to an ElasticSearch instance (server or cluster).
* [Kippo2MySQL](https://bruteforcelab.com/kippo2mysql) - Extracts some very basic stats from Kippo's text-based log files and inserts them in a MySQL database.
* [LongTail Log Analysis @ Marist College](#) - see SSH Honeypots (cross-listed).

## Honeyd Tools

* Honeyd plugin
  * [Honeycomb](http://www.icir.org/christian/honeycomb/) - Automated signature creation using honeypots.
* Honeyd stats
  * [Honeydsum.pl](https://github.com/DataSoft/Honeyd/blob/master/scripts/misc/honeydsum-v0.3/honeydsum.pl) ⭐ 398 | 🐛 31 | 🌐 C | 📅 2023-05-20

*(plus [Honeyd](https://github.com/provos/honeyd) ⭐ 14 | 🐛 0 | 🌐 C | 📅 2015-03-14 itself*

## Network and Artifact Analysis

* Sandbox
  * [dorothy2](https://github.com/m4rco-/dorothy2) ⭐ 197 | 🐛 1 | 🌐 Ruby | 📅 2023-09-26 - Malware/botnet analysis framework written in Ruby.
  * [libemu](https://github.com/buffer/libemu) ⭐ 155 | 🐛 7 | 🌐 C | 📅 2024-03-27 - Shellcode emulation library, useful for shellcode detection.
  * [Pylibemu](https://github.com/buffer/pylibemu) ⭐ 128 | 🐛 3 | 🌐 Python | 📅 2023-11-29 - Libemu Cython wrapper.
  * [imalse](https://github.com/hbhzwj/imalse) ⭐ 13 | 🐛 1 | 🌐 Tcl | 📅 2013-12-10 - Integrated MALware Simulator and Emulator.
  * [Argos](http://www.few.vu.nl/argos/) - Emulator for capturing zero-day attacks.
  * [COMODO automated sandbox](https://help.comodo.com/topic-72-1-451-4768-.html)
  * [Cuckoo](https://cuckoosandbox.org/) - Leading open source automated malware analysis system.
  * [RFISandbox](https://monkey.org/~jose/software/rfi-sandbox/) - PHP 5.x script sandbox built on top of [funcall](https://pecl.php.net/package/funcall).
* Sandbox-as-a-Service
  * [Hybrid Analysis](https://www.hybrid-analysis.com) - Free malware analysis service powered by Payload Security that detects and analyzes unknown threats using a unique Hybrid Analysis technology.
  * [Joebox Cloud](https://jbxcloud.joesecurity.org/login) - Analyzes the behavior of malicious files including PEs, PDFs, DOCs, PPTs, XLSs, APKs, URLs and MachOs on Windows, Android and Mac OS X for suspicious activities.
  * [malwr.com](https://malwr.com/) - Free malware analysis service and community.
  * [VirusTotal](https://www.virustotal.com/) - Analyze suspicious files and URLs to detect types of malware, and automatically share them with the security community.
* System instrumentation
  * [Fibratus](https://github.com/rabbitstack/fibratus) ⭐ 2,606 | 🐛 46 | 🌐 Go | 📅 2027-01-01 - Tool for exploration and tracing of the Windows kernel.
  * [Frida](https://www.frida.re) - Inject JavaScript to explore native apps on Windows, Mac, Linux, iOS and Android.
  * [Sysdig](https://sysdig.com/opensource/) - Open source, system-level exploration allows one to capture system state and activity from a running GNU/Linux instance, then save, filter, and analyze the results.
* Network and traffic analysis
  * [mitmproxy](https://mitmproxy.org/) - Allows traffic flows to be intercepted, inspected, modified, and replayed.
  * [Tracexploit](https://code.google.com/archive/p/tracexploit/) - Replay network packets.
* Log anonymizer
  * [LogAnon](https://code.google.com/archive/p/loganon/) - Log anonymization library that helps having anonymous logs consistent between logs and network captures.
* VM monitoring and tools
  * [Antivmdetect](https://github.com/nsmfoo/antivmdetection) ⭐ 782 | 🐛 11 | 🌐 Python | 📅 2022-11-05 - Script to create templates to use with VirtualBox to make VM detection harder.
  * [VMCloak](https://github.com/hatching/vmcloak) ⭐ 529 | 🐛 65 | 🌐 Python | 📅 2024-05-14 - Automated Virtual Machine Generation and Cloaking for Cuckoo Sandbox.
  * [vmitools](http://libvmi.com/) - C library with Python bindings that makes it easy to monitor the low-level details of a running virtual machine.
* Passive network audit framework parser
  * [Passive Network Audit Framework (pnaf)](https://github.com/jusafing/pnaf) ⭐ 32 | 🐛 0 | 🌐 Perl | 📅 2018-05-17 - Framework that combines multiple passive and automated analysis techniques in order to provide a security assessment of network platforms.
* Mobile analysis
  * [Androguard](https://github.com/androguard/androguard) ⭐ 6,525 | 🐛 5 | 🌐 Python | 📅 2026-10-25 - Reverse engineering, Malware and goodware analysis of Android applications and more.
  * [APKinspector](https://github.com/honeynet/apkinspector/) ⭐ 859 | 🐛 15 | 🌐 Java | 📅 2013-02-25 - Powerful GUI tool for analysts to analyze the Android applications.
* Binary debugger
  * [Hexgolems - Schem Debugger Frontend](https://github.com/hexgolems/schem) ⭐ 141 | 🐛 21 | 🌐 HTML | 📅 2015-11-11 - Debugger frontend.
  * [Hexgolems - Pint Debugger Backend](https://github.com/hexgolems/pint) ⭐ 33 | 🐛 9 | 🌐 C++ | 📅 2013-11-06 - Debugger backend and LUA wrapper for PIN.
* File carving
  * [TestDisk & PhotoRec](https://www.cgsecurity.org/wiki/TestDisk_Download)

## Data Tools

* Front Ends
  * [Tango](https://github.com/aplura/Tango) ⭐ 255 | 🐛 26 | 🌐 Shell | 📅 2018-10-18 - Honeypot Intelligence with Splunk.
  * [DionaeaFR](https://github.com/rubenespadas/DionaeaFR) ⭐ 68 | 🐛 20 | 🌐 Python | 📅 2017-08-07 - Front Web to Dionaea low-interaction honeypot.
  * [Django-kippo](https://github.com/jedie/django-kippo) ⭐ 13 | 🐛 0 | 🌐 Python | 📅 2012-07-09 - Django App for kippo SSH Honeypot.
  * [Wordpot-Frontend](https://github.com/GovCERT-CZ/Wordpot-Frontend) ⚠️ Archived - Full featured script to visualize statistics from a Wordpot honeypot.
  * [honeypotDisplay](https://github.com/Joss-Steward/honeypotDisplay) ⭐ 4 | 🐛 0 | 🌐 JavaScript | 📅 2016-02-05 - Flask website which displays data gathered from an SSH Honeypot.
  * [Shockpot-Frontend](https://github.com/GovCERT-CZ/Shockpot-Frontend) ⚠️ Archived - Full featured script to visualize statistics from a Shockpot honeypot.
  * [honeyalarmg2](https://github.com/schmalle/honeyalarmg2) - Simplified UI for showing honeypot alarms.
* Visualization
  * [IVRE](https://github.com/ivre/ivre) ⭐ 4,258 | 🐛 53 | 🌐 Python | 📅 2026-12-29 - Network recon framework, published by @cea-sec & @ANSSI-FR. Build your own, self-hosted and fully-controlled alternatives to Criminalip / Shodan / ZoomEye / Censys and GreyNoise, run your Passive DNS service, collect and analyse network intelligence from your sensors, and much more!
  * [HoneyMap](https://github.com/fw42/honeymap) ⭐ 229 | 🐛 9 | 🌐 CoffeeScript | 📅 2016-08-09 - Real-time websocket stream of GPS events on a fancy SVG world map.
  * [The Intelligent HoneyNet](https://github.com/jpyorre/IntelligentHoneyNet) ⭐ 65 | 🐛 1 | 🌐 Python | 📅 2015-11-05 - Create actionable information from honeypots.
  * [ovizart](https://github.com/oguzy/ovizart) ⭐ 50 | 🐛 7 | 🌐 JavaScript | 📅 2013-04-22 - Visual analysis for network traffic.
  * [Kippo stats](https://github.com/mfontani/kippo-stats) ⭐ 19 | 🐛 2 | 🌐 Perl | 📅 2011-05-04 - Mojolicious app to display statistics for your kippo SSH honeypot.
  * [Afterglow Cloud](https://github.com/ayrus/afterglow-cloud) ⭐ 18 | 🐛 0 | 🌐 Perl | 📅 2013-05-04
  * [HpfeedsHoneyGraph](https://github.com/yuchincheng/HpfeedsHoneyGraph) ⭐ 16 | 🐛 0 | 🌐 JavaScript | 📅 2013-02-13 - Visualization app to visualize hpfeeds logs.
  * [HoneyMalt](https://github.com/SneakersInc/HoneyMalt) ⚠️ Archived - Maltego tranforms for mapping Honeypot systems.
  * [Acapulco](https://github.com/hgascon/acapulco) ⭐ 12 | 🐛 0 | 🌐 JavaScript | 📅 2015-10-05 - Automated Attack Community Graph Construction.
  * [Glastopf Analytics](https://github.com/katkad/Glastopf-Analytics) ⭐ 4 | 🐛 0 | 🌐 Perl | 📅 2015-12-14 - Easy honeypot statistics.
  * [SSH-Radar](https://github.com/antonsatt/ssh-radar) ⭐ 3 | 🐛 1 | 🌐 Python | 📅 2026-12-28 - Real-time monitoring and visualization of failed SSH login attempts with geolocation and Grafana dashboards.
  * [Afterglow](http://afterglow.sourceforge.net/)
  * [HoneyStats](https://sourceforge.net/projects/honeystats/) - Statistical view of the recorded activity on a Honeynet.
  * [Kippo-Graph](https://bruteforcelab.com/kippo-graph) - Full featured script to visualize statistics from a Kippo SSH honeypot.
* Datasets
  * [Bear Builds Honeynet](https://github.com/beartester34/bearbuilds-honeynet) ⭐ 0 | 🐛 0 | 🌐 Python | 📅 2026-12-07 - One year of scrubbed honeypot events from a single sensor (SSH, MySQL, VPN and web panels, plus emulated AI and developer tools such as Ollama, MCP and the Docker and Kubernetes APIs), with IP blocklists and credential wordlists, under CC BY 4.0.

## Historic / Unmaintained

* [SentryPeer](https://github.com/sentrypeer/sentrypeer) ⭐ 215 | 🐛 20 | 🌐 C | 📅 2027-01-01 - Protect your SIP Servers from bad actors. *(kept: actually active; move to Service Honeypots if preferred)*
* [Ghost-usb](https://github.com/honeynet/ghost-usb-honeypot) ⭐ 105 | 🐛 3 | 🌐 C | 📅 2015-03-24 - Honeypot for malware that propagates via USB storage devices.
* [honeytrap (original)](https://github.com/tillmannw/honeytrap) ⭐ 96 | 🐛 4 | 🌐 C | 📅 2017-06-04 - Low-interaction honeypot and network security tool written to catch attacks against TCP and UDP services. Superseded by honeytrap/honeytrap.
* [ipv6-attack-detector](https://github.com/mzweilin/ipv6-attack-detector/) ⭐ 44 | 🐛 0 | 🌐 Python | 📅 2020-07-30 - Google Summer of Code 2012 project, supported by The Honeynet Project organization.
* [Bifrozt](https://github.com/Ziemeck/bifrozt-ansible) ⭐ 6 | 🐛 0 | 🌐 Shell | 📅 2016-03-17 - Automatic deploy bifrozt with ansible.
* [Amun](http://amunhoney.sourceforge.net) - Vulnerability emulation honeypot. ⚠ site down
* [Bait and Switch](http://baitnswitch.sourceforge.net) - Redirects all hostile traffic to a honeypot that is partially mirroring your production system. ⚠ site down
* [HFlow2](https://projects.honeynet.org/hflow) - Data coalescing tool for honeynet/network analysis. ⚠ site down
* [HIHAT](http://hihat.sourceforge.net/) - Transform arbitrary PHP applications into web-based high-interaction Honeypots. ⚠ site down
* [Honeyperl](https://sourceforge.net/projects/honeyperl/) - Honeypot software based in Perl with plugins developed for many functions like: wingates, telnet, squid, smtp, etc.
* [Honeymole](https://web.archive.org/web/20100326040550/http://www.honeynet.org.pt:80/index.php/HoneyMole) - Deploy multiple sensors that redirect traffic to a centralized collection of honeypots.
* [HoneyDrive](https://www.honeynet.org/tags/honeydrive/)
* [Honeywall](https://projects.honeynet.org/honeywall/)
* [Google Hack Honeypot](http://ghh.sourceforge.net) - see Web Honeypots. ⚠ site down
* \[KFSensor] - see Other and Specialty Honeypots (commercial, Windows).
* [scada-honeynet](http://scadahoneynet.sourceforge.net) - Building Honeypots for Industrial Networks. ⚠ site down
* [scada-honeynet (Digital Bond article)](http://www.digitalbond.com/blog/2007/07/24/scada-honeynet-article-in-infragard-publication/) - ⚠ site down
* [Honeysink](http://www.honeynet.org/node/773) - Open source network sinkhole. ⚠ 404
* [LaBrea](http://labrea.sourceforge.net/labrea-info.html) - ⚠ site down
* [Conpot (old project site)](http://conpot.org/) - superseded by the GitHub repo in ICS/SCADA.
* [Honeycomb](http://www.icir.org/christian/honeycomb/) - Automated signature creation using honeypots (site still up, project ancient).
* [Artemnesia VoIP](https://github.com/) - SIP Server honeypot. 🔎 no link in source, please supply

## Guides

* [Honeypot (Dionaea and kippo) setup script](https://github.com/andrewmichaelsmith/honeypot-setup-script/) ⭐ 83 | 🐛 5 | 🌐 Shell | 📅 2016-11-09
* [HoneypotFind](https://github.com/ryzetv7505/HoneypotFind) ⭐ 5 | 🐛 3 | 🌐 C | 📅 2026-12-31 - Static analyses, YARA rules and IOC feeds from multi-protocol honeypot captures.
* [T-Pot: A Multi-Honeypot Platform](https://dtag-dev-sec.github.io/mediator/feature/2015/03/17/concept.html)
* [The Security Canary Maturity Model](https://tracebit.com/blog/the-security-canary-maturity-model)
* Deployment
  * [Running a DNS Honeypot: 24 Hours of Data](https://github.com/tg12/dns-honeypot) ⚠️ Archived - Unbound-based DNS honeypot with live public Prometheus/Loki/Grafana threat dashboards.
  * [honeypotpi](https://github.com/free5ty1e/honeypotpi) ⭐ 35 | 🐛 0 | 🌐 Shell | 📅 2024-09-25 - Script for turning a Raspberry Pi into a HoneyPot Pi.
  * [Dionaea and EC2 in 20 Minutes](http://andrewmichaelsmith.com/2012/03/dionaea-honeypot-on-ec2-in-20-minutes/) - Tutorial on setting up Dionaea on an EC2 instance.
  * [Using a Raspberry Pi honeypot to contribute data to DShield/ISC](https://isc.sans.edu/diary/22680) - The Raspberry Pi based system will allow us to maintain one code base that will make it easier to collect rich logs beyond firewall logs.
* Research Papers
  * [Honeypot research papers](https://github.com/shbhmsingh72/Honeypot-Research-Papers) ⭐ 35 | 🐛 0 | 📅 2018-06-02 - PDFs of research papers on honeypots.
  * [Warden Lab Notes](https://github.com/oumuamuawarden/warden-lab-notes) ⭐ 0 | 🐛 0 | 🌐 HTML | 📅 2026-12-22 - High-interaction honeypot study with aggregate data and a redacted replay of AI agent activity.
  * [vEYE](https://link.springer.com/article/10.1007%2Fs10115-008-0137-3) - Behavioral footprinting for self-propagating worm detection and profiling.
  * [The Tularosa Study: An Experimental Design and Implementation to Quantify the Effectiveness of Cyber Deception](https://www.osti.gov/servlets/purl/1524844)
  * ['It's Not Paranoia If They're Really After You': When Announcing Deception Technology Can Change Attacker Decisions](https://scholarspace.manoa.hawaii.edu/items/88cd00a5-914f-456e-a322-01c22fd5b7d7)
  * [When to Deceive: A Cross-Layer Stackelberg Game Framework for Strategic Timing of Cyber Deception](https://arxiv.org/pdf/2505.21244)
  * [What scanners look for on a new website](https://cybersecurity.acidripp.com/en/research/what-scanners-look-for/) - Web honeypot observations covering the files automated scanners request and how those requests are counted.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
