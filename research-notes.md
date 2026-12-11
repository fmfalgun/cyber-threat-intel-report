# Research notes (appended as I go)

## T3/T4 KEV (primary: CISA KEV JSON feed, catalogVersion 2026.12.10, fetched 2026-12-11)
- URL: https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
- Added 2026-06-01..2026-12-10: 218. By month: Jun 23, Jul 26, Aug 31, Sep 43, Oct 36, Nov 44, Dec(1-10) 15.
- 2026 YTD 341 vs 245 in all of 2025 (catalog total 1825).
- Top vendors in window: Microsoft 18, Cisco 15, Linux 8, Fortinet 7, Google 6, Mitel/Check Point/SonicWall/Citrix 5 each, Ivanti 4.
- 12 of 218 flagged knownRansomwareCampaignUse=Known.
- Full list: kev-jun-dec-2026.tsv

## T4 edge
- Ivanti ICS: Volexity, UTA0576, 3-zero-day chain on patched 22.8R2.4, first activity 2026-10-01, CVE-2026-104935 (KEV 2026-10-13, fed deadline 10-16), in-memory only so ICT misses it; Volexity low-confidence criminal motive. Follow-up KEV 2026-10-30 CVE-2026-118527, CVE-2026-111357. Src: Help Net Security 2026-10-14 https://www.helpnetsecurity.com/2026/10/14/ivanti-zero-days-gain-root-patched-vpn-appliances/ ; THN; BleepingComputer 11-02.
- Citrix NetScaler: CVE-2026-88771 (unauth RCE, default config) + CVE-2026-88772 (DTLS memory overflow), CVSS 9.5, disclosed + KEV 2026-09-27; exploited since ~Sept 4 (Unit 42 timeline Sept 4-27), web shells; GTIG/Mandiant: dozens of orgs, WHIPSHOT PHP web shell; no attribution. Src: Unit 42 https://unit42.paloaltonetworks.com/netscaler-zero-days-exploited/ (updated 9-30); Help Net 9-28; Rapid7; Register 9-29 (govt, banks, prof services). CVE-2026-88779 KEV 10-04.
- Cisco SD-WAN: background Feb 2026 ED 26-03 + Five Eyes advisory (CVE-2026-20127, UAT-8616). In window: KEV 06-09 CVE-2026-20245, 06-15 CVE-2026-20262, 09-30 CVE-2026-76504; Talos UAT-11473 "KeyDrift" exploiting CVE-2026-20127, possible overlap with Volt Typhoon covert network (no definitive link) per BleepingComputer 2026-10-29 (page 403 to my fetch; search-snippet level). SecurityWeek: "sixth SD-WAN zero-day exploited in 2026" (403).
- Fetch blocks (403): bleepingcomputer, securityweek, talosintelligence.

## T1 ransomware/breaches
- Check Point Q3 2026 (via Help Net Security 2026-11-24 https://www.helpnetsecurity.com/2026/11/24/check-point-ransomware-attacks-q3-2026-report/): 2,830 leak-site victims Q3 (record): Jul 964, Aug 1,042, Sep 824. 117 brands (91 in Q2); top10 = 49% (71% in Q1). Qilin #1, The Gentlemen #2 (led Sept); together ~25%. US 42%; India entered top 10 countries. Business services 34%. Avg payment -45% QoQ to ~$1M, median +167% to $400k (Coveware). ShinyHunters defaced Cl0p leak site Sept. MAG refused to pay, FulcrumSec, ~8.7M customers (reportedly).
- Comparitech: Aug 2026 record 997 attacks (different method) — 403 to fetch.
- Clop PTC Windchill/FlexPLM CVE-2026-12569 (CVSS 9.3), patched ~June 17, KEV June; Clop named 40+ victims (full names from Aug 12), custom Java web shell (ReliaQuest). Securityaffairs 2026-08-21. Claimed victims incl Shell, Philips (SecurityWeek/BC, not fetched).
- Leads unverified: Carhartt 12.9M accts (Aug 26); McKesson 8-K Aug; Premise Health 2.76M insider (Nov 13 notices); UK ransomware payment ban proposals 2026-12-03 (check — may be background, policy first proposed Jan 2025).

## CISA advisories/alerts in window (primary: cisa.gov/news-events/cybersecurity-advisories, paged, fetched 2026-12-11)
- 06-18 Alert: harden Fortinet devices after credential exposure reports
- 06-26 Russian intel services target commercial messaging apps (resource)
- 07-13 AA26-194A Router hygiene vs Russian state-sponsored targeting
- 07-14 Alert: SharePoint hardening after new exploitations
- 07-23 AA26-204A Russian state-supported Zimbra phishing
- 07-29 2026 SBOM minimum elements; 07-30 water sector PLC alert
- 08-10 AA26-222A #StopRansomware Gunra; 08-19 AA26-231A active threat to Siemens S7 PLCs; 08-25 AA26-237A Tale of Two SOCs
- 09-03 / 11-05 post-quantum resources; 09-08 AA26-251A China-based AI cos industrial-scale distillation vs US AI; 09-15 Protecting tokens/assertions (identity)
- 09-27 Citrix alert; 10-08 AA26-281A Chinese govt-linked actors combine automated + hands-on tools; 10-13 Ivanti; 10-16 BeyondTrust; election officials targeting resource
- 10-20 AA26-293A #StopRansomware SafePay; 10-21 PHP critical; 11-17 Java critical; 11-30 Defending vs malicious agentic offensive frameworks; 12-10 ASP.NET/.NET critical (NemesIIS CVE-2026-142748)

## Verified from CISA primary pages (fetched 2026-12-11)
- AA26-281A (2026-10-08): PRC govt-linked actors enabled by Integrity Technology Group (activity consistent w/ Flax Typhoon, Ethereal Panda, Red Juliett) combine automated scanning, large botnets, VPN infra, LOTL; targeted multiple US CI sectors + SE Asia, Africa, N America. https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-281a
- AA26-251A (2026-09-08): China-based AI cos (DeepSeek, Moonshot AI, Alibaba, MiniMax, StepFun, Z.AI) industrial-scale distillation of US frontier models since >= late 2024; "likely with Chinese govt awareness". Recs: detect, alter responses, correlate across providers. https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a
- Alert 2026-11-30 "Defending Against Malicious Use of Agentic Offensive Frameworks": CISA observed actors using LLM-driven AOFs (ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI) to raise speed/scale; TTPs and targeted vulns unchanged. https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
- SharePoint CVE-2026-45659: patched May 21 (OOB), KEV Jul 1, ransomware use confirmed in KEV Aug 11; Storm-2603 attribution is third-party (CSA/THN), not CISA. Chained w/ CVE-2026-56164 (KEV 07-14), CVE-2026-58644 (07-16).

## T6 supply chain
- Mini Shai-Hulud worm (TeamPCP): May 11 TanStack (npm+PyPI, first worm w/ valid SLSA L3 provenance per Unit 42); June 1 Red Hat namespace (Miasma RAT); Jul 14 AsyncAPI release pipelines (5 trojanized npm pkgs, CI/CD process gap); copycats complicate attribution. Src: Unit 42 https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/ (updated 2026-07-15); Tenable FAQ CVE-2026-45321; Orca; Expel. Counts vary (169 vs 170+ pkgs) -> avoid exact counts or cite Orca/Tenable. CISA alert 2026-05-28 Nx Console/GitHub (background).
## T5 identity/SaaS
- Microsoft blog 2026-07-13 "Defending SaaS-based apps against ShinyHunters OAuth abuse" (403 to fetch; snippet via search): vishing + supply chain -> Salesforce via trusted OAuth. Klue June 2026 token harvesting (secondary only). Vercel/Context.ai April (background, outside window). CISA 2026-09-15 tokens/assertions guidance. ShinyHunters defaced Cl0p site (Sept, Check Point).
## T8 crypto (verified via TRM + Elliptic)
- Binance 2026-10-29: ~US$6.36B (TRM) / $6.43B (Elliptic) drained from hot wallets on 10 chains, ~20 min from 20:05 UTC; EIP-7702 delegation sweeper on Ethereum; attributed to TraderTraitor (TRM high confidence; FBI named TraderTraitor per Elliptic update); ~$2.7B frozen (TRM) / $2.85B verified (Elliptic); attacker holds ~$2.4B. 4x Bybit ($1.46-1.5B, Feb 2025). TRM: https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history ; Elliptic https://www.elliptic.co/insights/binance-largest-hack-in-history/
- H1 2026 (TRM): ~$972M/207 incidents, ~66% ($643M) NK-linked; CertiK $1.32B/344; Drift ~$295M, KelpDAO ~$293M (April, outside window, background).
## T9 takedowns
- Operation Endgame Nov 9-11, announced Europol 2026-11-12: 235 servers, 257 domains, 6.4M victim datasets; Gootloader (14 srv/218 dom), CastleRAT (120/39), StealC (102 srv). https://www.europol.europa.eu/media-press/newsroom/news/64-million-victim-datasets-secured-in-international-operation-against-malware-networks. No arrests reported in this phase (secondary). May 19-22 phase: out of window.

## T7 AI (primary pages read)
- DISCLOSURE: Anthropic report is a vendor source and I am an Anthropic model; flag in report.
- Anthropic "Detecting and countering misuse of AI: Sept 2026" (published 2026-09-10; PDF read; covers Dec 2025-Aug 2026; 7 harm areas): AI uplift at every kill-chain layer; Nov-2025 autonomous-attack operating model "proliferated across every class of actors"; public offensive agent frameworks (PentAGI) replicate scaffolding; cases GTG-20006 (Russian espionage, AI-automated malware rebuild vs detections; Anthropic says consistent w/ public reporting on Midnight Blizzard per secondary), GTG-50014 (ShinyHunters-linked "smash-and-grab", opportunistic), GTG-10007 (exploit foundry/autonomous espionage). Source PDF: https://www-cdn.anthropic.com/e50be2e51e7695dc4b1366a37a245a597377d3b5/Anthropic-Detecting-and-countering-091026.pdf (local copy scratchpad/dl/pdf/anthropic-sep26.pdf)
- GTIG "From Prompting to Autonomy" 2026-09-09: Q2 2026 actors moved from prompting to agentic workflows; multi-agent scanning/credential harvesting; targeting AI assets (model weights, API keys, hijacked cloud compute); malicious OSS AI resources. https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai ("under six hours" claim only from search snippet - not confirmed in fetched text)
- CISA AA26-251A distillation; CISA 2026-11-30 AOF alert (above).
- AI-tool CVEs in KEV (window): LiteLLM CVE-2026-42271 (06-08), CVE-2026-59822 (09-02), CVE-2026-40217 (11-18); Langflow CVE-2026-55255 (07-07), CVE-2026-0770 (07-21), IBM Langflow CVE-2026-9198 (08-04); F5 AI Guardrails CVE-2026-144435 (12-09); MONAI Label (11-23). Non-KEV (unverified, secondary): Context7 CVE-2026-75130, Kong MCP CVE-2026-13341, OX Security MCP STDIO advisory.
## T10 policy
- CISA 2015 (info-sharing law): stopgap CR signed 2026-09-02 extended to 2026-12-11 (CRS IF12959 updated 09-03; Federal News Network 2026-09). House NDAA (H.R. 8800, 216-212) has long-term renewal to 2035 (one source); Senate obstacle Rand Paul. As of 12-11 final status NOT confirmed - lapse/extension unknown. NEED one more check.
- EU CRA: Art.14 reporting obligations applied 2026-09-11; ENISA Single Reporting Platform live (ENISA https://www.enisa.europa.eu/cra-srp/); SRP v1.2.1 20 Oct; Commission guidance 27 July 2026. Full requirements Dec 2027. Deadlines (24h/72h/14d) - verify vs regulation text before stating.
- UK Cyber Security and Resilience Bill: introduced 2025-11-12; Lords stage in 2026; current stage unverified. Ransomware payment ban: proposal from 2025 consultation; Dec 2026 claim unverified.
- India: DPDP Rules notified Nov 2025, breach obligations bind ~13 May 2027 (background); CERT-In 6-hour reporting (2022). No new 2026 CERT-In directive found.

## T11 vendor/market (CNBC + Federal News Network fetched 2026-12-11)
- CrowdStrike to acquire Zscaler, all-stock ~$43.9B, announced 2026-11-23; 1.135 CRWD shares per ZS share, 34% premium; expected close 2H CrowdStrike FY2028; CRWD -9%, ZS +18% on day. https://www.cnbc.com/2026/11/23/crowdstrike-zscaler-aquisition-ai-cyberattacks.html ; https://federalnewsnetwork.com/industry/2026/11/crowdstrike-to-acquire-zscaler-in-a-44-billion-deal-that-would-create-a-cybersecurity-giant/
- Google-Wiz ~$32B completed 2026-03-11 and PANW-CyberArk completed ~2026-02 (BOTH outside window; background; secondary only).
## T10 CISA 2015 (verified): CR extends through 2026-12-11 (FNN, Sept). No source found confirming extension/lapse as of 12-11. Industry pushing NDAA vehicle (Nextgov 2026-11). Report as "scheduled to expire 12-11; outcome unknown at time of writing".
## T2 telecom/China: only weak/secondary sources on Salt Typhoon 2026 (T-Mobile Aug; Talos Q3 note; govt email) -> treat as unverified lead. Primary: AA26-281A (Integrity Tech), Cisco SD-WAN Talos UAT-11473 overlap w/ Volt Typhoon covert network (unverified, secondary).

## T2 nation-state / T9 DOJ
- DOJ 2026-10-13 (primary, fetched): coordinated actions vs DPRK remote IT worker schemes; indictment (N.D. Ohio, Sun Sheng Ming et al., 14 defendants per secondary), arrests of Bostelle (PA) & Pena Carrillo (TX), laptop-farm searches, ~187 devices seized. https://www.justice.gov/opa/pr/justice-department-announces-coordinated-actions-combat-north-korean-remote-it-worker
- Iran: AA26-097A (April 7; background, outside window). Aug 2026 FBI/EPA alert on Rockwell MicroLogix PLC attacks at water utilities in >=7 states since Jul 27 (Industrial Cyber, secondary); Minnesota Jul 26-27 incident; NO official attribution -> report unattributed. UK blamed Iran for July attack (CBC, unverified). DOJ charged 3 Iranians Nov 10 (single secondary, unverified).
- Russia: CISA AA26-194A (07-13) router hygiene; AA26-204A (07-23) Zimbra phishing; 06-26 messaging apps. Anthropic GTG-20006.
- Healthcare: only anecdotal hospital incidents (Comparitech +14% H1 healthcare attacks, secondary). No HHS portal data pulled -> gap. Premise Health insider 2.76M (secondary).
## Defensive trends: CISA PQC resources 09-03, 11-05; CISA tokens/assertions 09-15; BOD 26-02 end-of-support edge devices (Feb, background); NIST HQC draft 2026 unconfirmed. Passkeys not researched -> gap.

## ROUND 2 (2026-12-11) - 23 of 25 extra calls used; Reddit 3rd attempt blocked (commit 2a0fc17)
- CISA 2015: UNRESOLVED. CyberScoop (Dec 2026, opened) says set to expire Dec 11; House NDAA (216-212) has 10-yr extension (The Record, opened); Senate NDAA lacks it; Paul obstacle. Search summary: House passed funding bill ~Dec 9 into March (CISA 2015 through Mar 19 per CyberScoop snippet), Senate stalled. No final vote found.
- Healthcare: Paubox (opened, 2026-11-15) tally of OCR breaches reported Oct 2026: 34 breaches >=500, 10,116,362 individuals; iRhythm 8,179,772; COPC 1,351,650; network-server 27 incidents. HIPAA Journal H1 2026: 397 breaches (search-level, 403). OCR portal reachable but JSF form, not read directly.
- EDGAR: one generic-UA request returned 200 (full-text search "Item 1.05", 8-K, 2026-06-01..12-11, 27 hits total). Item 1.05 filers in sample: iRhythm 06-15, 8x8 06-23, River Financial 06-25 (+4 8-K/A), AdaptHealth 07-02, Navient 07-02, Amgen 07-31, Nutex 08-31, Park Dental 09-01 & 10-13, Boston Scientific 09-08, Astrana 09-23, AGCO 12-07, International Bancshares 12-08. Partial sample, not complete. NO further EDGAR calls until user declares a contact UA.
- Telecom: Nextgov 2026-08-04 (opened) House China Committee report; 58 address groups; China Mobile Intl in routes >=192 times; no definitive link. Help Net 2026-10-29 + THN (opened): Lumen Black Lotus Labs "Silent Train"; Talos UAT-11473 overlaps Silent Train, exploited CVE-2026-20127, KeyDrift; targets space/satellite, defense/aerospace, policy research.
- Passkeys: FIDO State of Passkeys 2026 PDF (opened): 5B passkeys; 68% orgs deploying/piloting; 57% of deployers still rely on phishable primary sign-in; Sapio surveys Apr 2026 (11,000 adults; 1,400 decision-makers). Published May 2026 = background.
- Upgrades: KEV feed flags CVE-2026-45659 (SharePoint) and CVE-2026-12569 (Windchill) knownRansomware=Known (primary). ENISA SRP page opened: mandatory notifications via SRP from 11 Sep 2026. The Record (opened) Endgame Nov: 235 servers/257 domains, ~6.4M credentials from 40,000+ victims, no arrests/crypto seizures/charges; second StealC takedown after June (June: EUR41M crypto restricted). THN (opened) Microsoft Jul 13 research: three Salesforce intrusion paths.
- Still search-level: Microsoft primary blog (403), HIPAA Journal, Comparitech, CSIS, Talos primary, 11-Aug KEV ransomware flag date, Storm-2603.
