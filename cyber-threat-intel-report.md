# Cybersecurity threat intelligence report: 1 June – 11 December 2026
Written 2026-12-11. Local repo, no remote.
Working files in this folder: `research-notes.md` (raw findings and source notes, appended as the research ran) and `kev-jun-dec-2026.tsv` (CISA Known Exploited Vulnerabilities added 1 Jun to 10 Dec 2026, from the CISA feed release 2026.12.10).
Claude Doc (same report): https://claude.ai/artifact/ELPJuG8HAqMmHSeZZ1KTvG
Reddit was unavailable (blocked), so section 4 is empty.

Prepared 11 December 2026. Scope: global, extra weight on US, EU/UK and India; sectors with extra weight: cloud/SaaS, finance, healthcare, government, critical infrastructure/OT, telecom.

**Method and honesty notes.** Claims marked [n] cite the numbered source list in section 7. "Opened" means I read the page text itself; "search-level" means I only saw a search-result summary because the site blocked my fetch (HTTP 403) — those claims carry lower confidence. Reddit could not be used at all (section 6). One author's conflict of interest: this report was written by an Anthropic model, and two cited sources are Anthropic's own report [15] and a CISA advisory that names Anthropic's models as distillation targets [7]; read those with that in mind.

## 1. Executive summary

- **Exploitation volume is at a record.** CISA added 218 vulnerabilities to its Known Exploited Vulnerabilities (KEV) catalog between 1 Jun and 10 Dec 2026, and 341 in 2026 to date versus 245 in all of 2025 [1]. FACT.
- **Edge devices stayed the front door.** Citrix NetScaler (CVE-2026-88771/-88772, exploited from early September, disclosed 27 Sep), a three-bug zero-day chain in fully patched Ivanti Connect Secure (October), plus repeated Cisco, Fortinet, SonicWall, Check Point and Palo Alto entries [1][2][3].
- **Ransomware volume hit a record in Q3 but is fragmenting.** Check Point counted 2,830 leak-site victims in Q3 (117 active brands, top ten at 49% of victims vs 71% in Q1); fewer victims pay [4].
- **Mass-extortion via one enterprise bug came back.** Clop's PTC Windchill/FlexPLM campaign (CVE-2026-12569) named 40+ victims by late August [5]; on-prem SharePoint bugs were chained and later flagged as used by ransomware groups [1].
- **The largest crypto theft on record happened on 29 Oct.** About US$6.36B (TRM) / $6.43B (Elliptic) left Binance wallets in roughly 20 minutes; both attribute it to North Korea's TraderTraitor; about US$2.7B was frozen [10][11].
- **AI moved from "assistant" to "operator" in attacker workflows.** CISA now warns of LLM-driven offensive frameworks [8]; Google and Anthropic describe agentic, multi-victim campaigns by actors from lone individuals to state services [15][16]. CISA also publicly accused six China-based AI firms of industrial-scale distillation of US models [7].
- **Software supply-chain worms defeated provenance.** The "Mini Shai-Hulud" worm (TeamPCP) spread across npm and PyPI and, per Unit 42, was the first worm to publish malicious packages with valid SLSA Build Level 3 provenance [9].
- **Law enforcement kept hitting the malware ecosystem.** Operation Endgame's November phase took down Gootloader, CastleRAT and StealC infrastructure and secured 6.4 million victim datasets [12]; DOJ moved against North Korean IT-worker "laptop farms" on 13 Oct [17].
- **Policy is unsettled in the US, concrete in the EU.** The US information-sharing law (CISA 2015) was scheduled to expire on 11 Dec; a House-passed funding bill reportedly extends it, but I found no report of a final Senate vote, so the outcome is unconfirmed [14][28]. EU Cyber Resilience Act vulnerability-reporting duties began 11 Sep [19].
- **Market consolidation accelerated.** CrowdStrike agreed to buy Zscaler for about US$43.9B in stock (23 Nov), pending approvals [13].

## 2. Timeline (date – event – source)

**June**
- 1 Jun – Red Hat npm namespace compromised in the Mini Shai-Hulud/TeamPCP wave (Miasma RAT) [9].
- 8 Jun – KEV adds LiteLLM CVE-2026-42271 (AI gateway) and Check Point Security Gateway CVE-2026-50751 (flagged as used in ransomware campaigns) [1].
- 15 Jun – iRhythm Holdings files an 8-K under Item 1.05 (material cybersecurity incident) [25].
- 17–25 Jun – PTC patches Windchill/FlexPLM CVE-2026-12569 (17 Jun); CISA adds it to KEV 25 Jun [1][5].
- 18 Jun – CISA urges hardening Fortinet devices after reports of credential exposure [18].

**July**
- 1 Jul – KEV adds SharePoint CVE-2026-45659 (patched out-of-band 21 May) [1]; related SharePoint bugs follow 14, 16, 22 Jul [1].
- 13 Jul – CISA advisory AA26-194A on Russian state-sponsored targeting of routers [18]. 13 Jul – Microsoft publishes research on ShinyHunters OAuth abuse of SaaS (its own page blocked my fetch; The Hacker News write-up opened) [26].
- 14 Jul – AsyncAPI release pipelines compromised, five trojanized npm packages [9]; KEV adds two SonicWall SMA1000 flaws marked ransomware-known [1].
- 23 Jul – AA26-204A: Russian state-supported phishing against Zimbra users [18].

**August**
- 4 Aug – House China Committee report: Chinese carriers kept US network footholds; a China Mobile network appeared in routes to Salt Typhoon servers, with no definitive link [22].
- 10 Aug – AA26-222A #StopRansomware: Gunra [18]. 19 Aug – AA26-231A on an active threat to Siemens S7 PLCs [18].
- 11 Aug – KEV adds Cisco ASA/FTD CVE-2026-20349 [1]. (Reports that CISA marked CVE-2026-45659 as ransomware-used on 11 Aug are search-level.)
- 12–21 Aug – Clop switches to full victim names; claims 40+ organizations [5].

**September**
- 2 Sep – A stopgap spending law extends CISA 2015 to 11 Dec (search-level, consistent with [14]).
- 8 Sep – AA26-251A on China-based AI firms distilling US models [7]. 9 Sep – Google GTIG report on agentic adversary use of AI [16]. 10 Sep – Anthropic threat report [15].
- 11 Sep – EU CRA reporting obligations apply; ENISA platform live [19].
- 27 Sep – Citrix discloses NetScaler zero-days; CISA adds both to KEV the same day; exploitation seen from about 4 Sep [1][3].

**October**
- 8 Oct – AA26-281A: PRC-linked actors enabled by Integrity Technology Group [6].
- 13 Oct – Volexity reports Ivanti Connect Secure three-zero-day chain (first activity 1 Oct); CISA adds CVE-2026-104935 to KEV [1][2]. Same day, DOJ announces North Korean IT-worker actions with about 187 devices seized [17].
- 20 Oct – AA26-293A #StopRansomware: SafePay [18].
- 28–29 Oct – Talos reports UAT-11473 using CVE-2026-20127 to deploy KeyDrift; Lumen describes Volt Typhoon's Silent Train relay network [27].
- 29 Oct – Binance theft (about US$6.4B) [10][11].

**November**
- 12 Nov – Europol announces Endgame phase run 9–11 Nov: 235 servers and 257 domains disrupted, no arrests [12][21]. 23 Nov – CrowdStrike–Zscaler deal [13]. 24 Nov – Check Point Q3 ransomware report coverage [4]. 30 Nov – CISA alert on agentic offensive frameworks [8].

**December**
- 9–10 Dec – KEV adds WhatsApp CVE-2026-23871, Cisco Secure Email Gateway CVE-2026-131530, Fortinet FortiManager/FortiAnalyzer CVE-2026-147577, Palo Alto PAN-OS CVE-2026-0342, a Windows flaw and a .NET Framework flaw [1]; CISA issues an urgent ASP.NET/.NET patching alert 10 Dec [18].
- 11 Dec – CISA 2015 scheduled sunset date [14].

## 3. Thematic sections

### 3.1 Actively exploited vulnerabilities and CISA KEV — confidence High
FACT [1]: 218 KEV additions in the window (Jun 23, Jul 26, Aug 31, Sep 43, Oct 36, Nov 44, Dec 1–10: 15). Top vendors by additions: Microsoft 18, Cisco 15, Linux kernel 8, Fortinet 7, Google 6. Twelve were flagged "known ransomware campaign use". Microsoft entries were dominated by SharePoint (six). Why it matters: patch windows between disclosure and exploitation are short, and the pace is higher than any prior year on record in this catalog. (The catalog total, 1,825 entries, is as of the 10 Dec release.)

### 3.2 Edge-device exploitation — confidence High (events), Medium (attribution)
- **Citrix NetScaler** [3][1]: CVE-2026-88771 (unauthenticated RCE) and CVE-2026-88772 (DTLS memory corruption), both CVSS 9.5 per reporting; exploitation observed from about 4 Sep, web shells deployed; Unit 42 notes post-disclosure activity may differ from the original actor's. No public attribution found. A related CVE-2026-88779 was added 4 Oct.
- **Ivanti Connect Secure** [2]: Volexity tracks UTA0576; three chained zero-days gave root on a fully patched 22.8R2.4 appliance; the exploit patches library code in memory and restores configuration, so Ivanti's Integrity Checker Tool does not detect it. Volexity assesses with low confidence a criminal rather than espionage motive. Further Ivanti entries followed on 30 Oct [1].
- **Cisco**: SD-WAN Manager (Jun, Sep), ASA/FTD (Aug, Oct), Secure Email Gateway (Sep, Oct, Dec), Expressway (Nov) in KEV [1]. Talos (28 Oct) reports UAT-11473 exploiting CVE-2026-20127 to deploy the KeyDrift framework, which steals controller key material; its infrastructure overlaps considerably with Volt Typhoon's Silent Train relay network, but Talos does not say they are the same actor [27].
- **Others in KEV** [1]: SonicWall SMA1000 and SSLVPN MFA weakness (CVE-2026-19868, 6 Nov), Fortinet, Check Point, F5 BIG-IP APM, Zyxel, BeyondTrust Remote Support (16 Oct), Palo Alto PAN-OS (14 Oct, 10 Dec).
INFERENCE: security appliances that sit on the perimeter and hold credentials remain the single most reliable initial-access path; "patched" is no longer sufficient evidence of safety (Ivanti).

### 3.3 Major breaches and ransomware — confidence Medium–High
- **Volume** [4]: Q3 2026 record 2,830 leak-site victims (Jul 964, Aug 1,042, Sep 824). Qilin and The Gentlemen led; US 42% of victims; India entered the top-ten countries. Business services 34%. Payments: average payment fell 45% quarter on quarter to just over US$1M while median rose to US$400k (cited by Check Point to Coveware). Other trackers count differently (e.g., a 997-attack August record at Comparitech, search-level) — counts are not comparable across vendors.
- **Clop/PTC Windchill** [5]: custom Java web shell that decrypts the Windchill keystore and includes a class loader for follow-on code (ReliaQuest findings as reported); victim names listed on the leak site include large manufacturers (the press names Shell and Philips; companies' confirmation not verified here).
- **SharePoint** [1]: CVE-2026-45659 added 1 Jul; the KEV feed itself flags both this bug and the Windchill bug (CVE-2026-12569) as used in ransomware campaigns [1]. The Storm-2603 attribution comes from third-party research and was not confirmed by CISA (search-level).
- **CISA #StopRansomware advisories** [18]: Gunra (10 Aug), SafePay (20 Oct).
- **Healthcare**: breaches reported to HHS in October 2026 numbered 34 (500+ people each) and affected 10,116,362 individuals, led by iRhythm Technologies (8,179,772) and Central Ohio Primary Care Physicians (1,351,650); network-server incidents dominated with 27 (Paubox's tally of OCR data) [23]. I did not read the OCR portal itself, which is an interactive form. HIPAA Journal's H1 2026 count of 397 breaches is search-level (its page returned 403). Hospital outages in 2026 were only anecdotal in what I found.
- **Single-victim leads, unverified**: Manchester Airports Group reportedly refused to pay after an alleged 8.7M-customer data theft [4].

### 3.4 Nation-state and APT activity — confidence Medium
- **China** [6]: AA26-281A says activity enabled by Integrity Technology Group (consistent with Flax Typhoon / Ethereal Panda / Red Juliett) combined automated scanning, botnets, VPN infrastructure and living-off-the-land techniques across US critical-infrastructure sectors and organizations in Southeast Asia and Africa. CISA also warns about the distillation campaign [7].
- **Russia** [18]: router-hygiene advisory (13 Jul), Zimbra phishing (23 Jul), messaging-app targeting (26 Jun).
- **Iran**: advisory AA26-097A is from April (background). Reported water-utility PLC incidents in late July/August were not officially attributed (search-level) — I report them as unattributed.
- **North Korea** [17][10]: IT-worker laptop-farm actions (DOJ, 13 Oct) and the Binance theft.
- **Telecom**: I found no new 2026 carrier breach in reliable sources. A bipartisan House China Committee report (4 Aug) found China Mobile, China Telecom and China Unicom kept US equipment and network ties; September 2024 routing data showed a China Mobile International network in routes to Salt Typhoon servers at least 192 times, which the committee says does not definitively link the company to the campaign [22]. Lumen's Black Lotus Labs described Volt Typhoon's Silent Train relay network on 28–29 Oct [27].

### 3.5 Identity and SaaS token theft — confidence Medium
Microsoft's 13 Jul research maps a year of ShinyHunters-linked Salesforce intrusions to three paths, the first being vishing calls that get employees to approve malicious connected apps; the attackers walk in through OAuth trust rather than a platform flaw [26]. Microsoft's own page blocked my fetch, so I relied on The Hacker News write-up (opened); the other two paths (stolen vendor OAuth tokens, misconfigured guest access) come from a search summary of that article [20][26]. Anthropic's report separately describes a ShinyHunters-linked "smash-and-grab" case where AI sped up scanning and exploitation [15]. CISA published implementation guidance on protecting tokens and assertions on 15 Sep [18]. Specific 2026 victim counts and ransom figures I saw came from non-primary trackers and are excluded.

### 3.6 Supply-chain attacks — confidence Medium–High
Unit 42 [9] documents Mini Shai-Hulud waves attributed to TeamPCP across 2026, including the first worm to publish with valid SLSA Build Level 3 provenance (TanStack, May — background), a 1 Jun Red Hat namespace compromise, and a 14 Jul AsyncAPI compromise via a CI/CD process gap rather than a stolen account. It also warns copycats make attribution harder. Package counts differ by vendor; I give none. KEV additions for CI tooling include JetBrains TeamCity (10 Dec) [1].

### 3.7 AI-enabled attacks and security of AI agents — confidence Medium–High
- **Attacker use of AI**: CISA reports actors using LLM-driven "agentic offensive frameworks" (ARTEX, Cairn, PentAGI, HexStrike, Cyber Strike AI) to raise speed and scale without changing TTPs or targeted vulnerabilities [8]. Google GTIG reports a shift from prompting to agentic workflows in Q2 2026 and attacks on AI assets such as API keys, model weights and cloud compute [16]. Anthropic (vendor source) says offensive agent scaffolding spread across all actor classes and that sophistication no longer identifies the actor [15].
- **Distillation**: CISA alleges DeepSeek, Moonshot AI, Alibaba, MiniMax, StepFun and Z.AI extracted capabilities from US frontier models, likely with Chinese government awareness [7].
- **Security of AI tooling** [1]: KEV now lists LiteLLM (three entries), Langflow (three, including IBM's packaging), MONAI Label and F5 AI Guardrails. Individual MCP and agent-IDE CVEs I found (Context7, Kong MCP, Windsurf) come from vendor blogs and are not verified against NVD.

### 3.8 Crypto theft — confidence High (Binance), Medium (totals)
The 29 Oct Binance theft is the largest crypto theft on record: TRM puts it at about US$6.36B across ten blockchains, most within 20 minutes from 20:05 UTC, via compromise consistent with hot-wallet signing infrastructure and, on Ethereum, an EIP-7702 delegation sweeper; Elliptic says US$6.43B and verified US$2.85B frozen or seized; TRM says about US$2.4B remained with the attacker as of its analysis. Both attribute to TraderTraitor; Elliptic reports the FBI named the same group [10][11]. H1 2026 totals differ by firm (TRM about US$972M; CertiK about US$1.32B) — pick one methodology when quoting (search-level).

### 3.9 Law-enforcement takedowns — confidence High (headline), Medium (counts)
Europol's 12 Nov announcement covers the 9–11 Nov Endgame phase against Gootloader, CastleRAT and StealC with 6.4 million victim datasets secured [12]. The Record confirms 235 servers and 257 domains were disrupted and about 6.4 million stolen logins from more than 40,000 victims were recovered (Europol's headline says datasets). No arrests, cryptocurrency seizures or charges accompanied the action, and it was the second StealC takedown after June [12][21]. DOJ's 13 Oct North Korea IT-worker actions: an indictment in the Northern District of Ohio, two US arrests, searches in Texas, about 187 devices seized [17].

### 3.10 Regulation and policy — confidence Medium
- **US**: CISA 2015 information-sharing protections ran to 11 Dec under a stopgap [14]; a House defense bill carries a long renewal to 2035 (search-level), and the Senate committee chair has blocked other routes [14]. As of 9 Dec the House had passed a funding bill that reportedly carries the law to 19 Mar, the House defense bill (passed 216-212) has a 10-year renewal that the Senate version lacks, and I found no report of a final Senate vote [28]. Lapsed or renewed: unconfirmed.
- **EU**: Cyber Resilience Act Article 14 reporting began 11 Sep via ENISA's Single Reporting Platform; full product requirements follow in December 2027 [19]. ENISA's page (opened) confirms that manufacturers must notify actively exploited vulnerabilities and severe incidents through the platform from 11 Sep; I did not confirm the exact deadlines.
- **UK**: Cyber Security and Resilience Bill was in the Lords in 2026; current stage and whether it contains a ransomware-payment ban are unverified.
- **India**: DPDP Rules (notified Nov 2025) bind from about May 2027 and CERT-In's 6-hour reporting direction (2022) applies today; I found no new 2026 CERT-In direction. Background only.

### 3.11 Vendor and market moves — confidence High
CrowdStrike–Zscaler: all-stock, about US$43.9B, 1.135 CrowdStrike shares per Zscaler share (34% premium), close expected in the second half of CrowdStrike's fiscal 2028 [13]. Google–Wiz and Palo Alto–CyberArk closed earlier in 2026 (outside the window; secondary sources only).

### 3.12 Defensive trends — confidence Low–Medium
CISA published post-quantum guidance (3 Sep, 5 Nov), token-protection guidance (15 Sep), SBOM minimum elements (29 Jul) and a decoy-based detection note (16 Sep) [18]. FIDO's State of Passkeys 2026 (published May, so background) reports 5 billion passkeys in use and 68% of surveyed organizations deploying, piloting or rolling out passkeys for staff, yet 57% of those that have deployed still rely on phishable methods for primary daily sign-in; these are self-reported survey results (Sapio Research, April 2026; 11,000 adults and 1,400 decision-makers) [24]. NIST's HQC draft timing is unconfirmed.

### 3.13 SEC 8-K cybersecurity disclosures — confidence Medium
A full-text search of EDGAR for 8-K filings mentioning Item 1.05 (material cybersecurity incidents) from 1 Jun to 11 Dec returned 27 hits; twelve companies filed under Item 1.05. This is a partial sample from a text search, not a complete list [25]. Filers: iRhythm (15 Jun), 8x8 (23 Jun), River Financial (25 Jun, then four amendments in July), AdaptHealth and Navient (2 Jul), Amgen (31 Jul), Nutex Health (31 Aug), Park Dental Partners (1 Sep and 13 Oct), Boston Scientific (8 Sep), Astrana Health (23 Sep), AGCO (7 Dec) and International Bancshares (8 Dec). Seven of the twelve are healthcare companies. iRhythm also tops the October HHS-reported breaches (8,179,772 people) [23]; it is likely the same incident, which I did not confirm.

Access note: I made one EDGAR request using a generic browser User-Agent and it was accepted. I made no further requests, because SEC guidance asks automated tools to declare a contact User-Agent and I will not invent one.

## 4. What Reddit practitioners are focused on

I could not obtain any Reddit data. Real-browser captures of an r/sysadmin search returned a "blocked by network security" page three times (two of them with a visible browser), and the web-search tool refuses reddit.com. I will not present any Reddit sentiment, and I did not try to get around the block. This section is intentionally empty.

## 5. Emerging trends and things to watch in 2027 (INFERENCE)

1. **Time-to-exploit keeps shrinking**, driven by agentic scanning and exploitation; expect more perimeter bugs exploited before disclosure.
2. **Verification of "patched" will matter** — Ivanti's in-memory chain suggests more fileless edge compromises where vendor integrity tools miss.
3. **CI/CD and provenance** will be a main battleground; valid provenance is not proof of safe code.
4. **Signing-infrastructure and operator-device compromise** (Binance pattern) will outpace smart-contract bugs as the source of large crypto losses.
5. **Policy cliffs**: whether CISA 2015 is renewed, and how EU CRA reports and the CrowdStrike–Zscaler review play out.

## 6. Gaps and limitations

- **Reddit unavailable.** Three capture attempts (two with a visible browser) returned a "blocked by network security" page. The empty results are committed in the scraper-data repo as 2e6fb42, 7cc4676 and 2a0fc17, and the search tool also refuses the domain. Nothing was worked around.
- **CISA 2015 outcome unknown.** As of 9 Dec I found no report of a final Senate vote on a funding bill or the defense bill.
- **HHS data is second-hand.** The October figures are Paubox's tally of OCR data; I did not read the portal, and I have no November or full-year totals.
- **EDGAR sample is partial.** I stopped after one request, pending a declared contact User-Agent from you.
- **Telecom:** no new 2026 carrier breach found in reliable sources; blog claims about Salt Typhoon in 2026 were excluded.
- **Still search-level:** Microsoft's own blog post (403, corroborated by The Hacker News), HIPAA Journal's H1 count, Comparitech and CSIS pages (403), Talos's primary report (403, corroborated by two outlets), the 11 Aug date CISA flagged SharePoint as ransomware-used, the Storm-2603 attribution, Citrix and Windchill CVSS scores, EU CRA reporting deadlines, and the UK bill's stage.
- **Not covered:** India-specific incidents; OT, Iran and Russia events beyond CISA advisory titles; IOCs; vendor PSIRT pages.
- **Budget:** 23 of the 25 extra tool calls were used.

## 7. Source list

Published dates are the page's own date where I saw one. "Opened" = page text read.

1. CISA — Known Exploited Vulnerabilities Catalog (JSON feed, release 2026.12.10), accessed 11 Dec 2026, opened. https://www.cisa.gov/sites/default/files/feeds/known_exploited_vulnerabilities.json
2. Help Net Security — "Attackers chained three Ivanti zero-days to gain root on fully patched VPN appliances", 14 Oct 2026, opened. https://www.helpnetsecurity.com/2026/10/14/ivanti-zero-days-gain-root-patched-vpn-appliances/
3. Palo Alto Networks Unit 42 — "Threat Brief: NetScaler Zero Days CVE-2026-88771 and CVE-2026-88772 Exploited in the Wild" (updated 30 Sep 2026), opened. https://unit42.paloaltonetworks.com/netscaler-zero-days-exploited/
4. Help Net Security — "Ransomware gangs keep multiplying, even as fewer victims pay" (Check Point Q3 2026), 24 Nov 2026, opened. https://www.helpnetsecurity.com/2026/11/24/check-point-ransomware-attacks-q3-2026-report/
5. Security Affairs — "Cl0p Targets 40+ Organizations Through PTC Windchill Flaw", 21 Aug 2026, opened. https://securityaffairs.com/197587/cyber-crime/cl0p-targets-40-organizations-through-ptc-windchill-flaw.html
6. CISA — AA26-281A, "Chinese Government-linked Cyber Threat Actors Combine Automated and Hands-on Hacking Tools to Steal Sensitive Data", 8 Oct 2026, opened. https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-281a
7. CISA — AA26-251A, "China-Based Artificial Intelligence Companies Conducting Industrial-Scale Distillation Campaigns Against U.S. AI Companies", 8 Sep 2026, opened. https://www.cisa.gov/news-events/cybersecurity-advisories/aa26-251a
8. CISA — "Defending Against Malicious Use of Agentic Offensive Frameworks", 30 Nov 2026, opened. https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
9. Palo Alto Networks Unit 42 — "The npm Threat Landscape: Attack Surface and Mitigations" (updated 15 Jul 2026), opened. https://unit42.paloaltonetworks.com/monitoring-npm-supply-chain-attacks/
10. TRM Labs — "North Korea Steals USD 6.36 Billion From Binance in the Largest Hack in History", 30 Oct 2026, opened. https://www.trmlabs.com/resources/blog/north-korea-steals-usd-6-36-billion-from-binance-in-the-largest-hack-in-history
11. Elliptic — "The largest theft in history: North Korea behind the $6.4 billion Binance hack", opened. https://www.elliptic.co/insights/binance-largest-hack-in-history/
12. Europol — "6.4 million victim datasets secured in international operation against malware networks", 12 Nov 2026 (title opened; counts confirmed by [21]). https://www.europol.europa.eu/media-press/newsroom/news/64-million-victim-datasets-secured-in-international-operation-against-malware-networks
13. CNBC — "CrowdStrike to buy Zscaler in $44 billion deal as AI supercharges cyberattacks", 23 Nov 2026, opened; and Federal News Network, "CrowdStrike to acquire Zscaler in a $44 billion deal…", Nov 2026, opened. https://www.cnbc.com/2026/11/23/crowdstrike-zscaler-aquisition-ai-cyberattacks.html ; https://federalnewsnetwork.com/industry/2026/11/crowdstrike-to-acquire-zscaler-in-a-44-billion-deal-that-would-create-a-cybersecurity-giant/
14. Federal News Network — "CR extends cyber info sharing law through December", Sep 2026, opened; later items via [28]. https://federalnewsnetwork.com/cybersecurity/2026/09/cr-extends-cyber-info-sharing-law-through-december/
15. Anthropic — "Detecting and countering misuse of AI: September 2026", 10 Sep 2026, opened (vendor source). https://www-cdn.anthropic.com/e50be2e51e7695dc4b1366a37a245a597377d3b5/Anthropic-Detecting-and-countering-091026.pdf
16. Google Cloud / GTIG — "GTIG AI Threat Tracker: From Prompting to Autonomy", 9 Sep 2026, opened. https://cloud.google.com/blog/topics/threat-intelligence/from-prompting-to-autonomy-the-evolution-of-adversarial-ai
17. US Department of Justice — "Justice Department Announces Coordinated Actions to Combat North Korean Remote IT Worker Schemes", 13 Oct 2026, opened. https://www.justice.gov/opa/pr/justice-department-announces-coordinated-actions-combat-north-korean-remote-it-worker
18. CISA — Cybersecurity Alerts & Advisories index, pages 0–34 read 11 Dec 2026, opened (advisory titles and dates; individual advisories cited above by number). https://www.cisa.gov/news-events/cybersecurity-advisories
19. ENISA — Single Reporting Platform (CRA) page, opened (reporting from 11 Sep confirmed; deadlines not confirmed). https://www.enisa.europa.eu/cra-srp/
20. Microsoft Security Blog — "Defending SaaS-based applications against ShinyHunters OAuth abuse", 13 Jul 2026 (page blocked with 403; corroborated by [26]). https://www.microsoft.com/en-us/security/blog/2026/07/13/defending-saas-based-applications-against-shinyhunters-oauth-abuse/
21. The Record from Recorded Future News — "European authorities take down StealC malware servers for second time this year", 12 Nov 2026, opened. https://therecord.media/european-authorities-take-down-stealic-malware-second-time
22. Nextgov/FCW — "Chinese telecom firms kept footholds in US networks despite federal crackdowns, House probe finds", 4 Aug 2026, opened. https://www.nextgov.com/cybersecurity/2026/08/chinese-telecom-firms-kept-footholds-us-networks-despite-federal-crackdowns-house-probe-finds/415190/
23. Paubox — "HIPAA Breach Report for November 2026" (secondary tally of HHS data), 15 Nov 2026, opened. https://www.paubox.com/blog/hipaa-breach-report-for-november-2026
24. FIDO Alliance — "The State of Passkeys 2026: Global Consumer and Workforce", May 2026, opened (background). https://fidoalliance.org/wp-content/uploads/2026/05/The-State-of-Passkeys-Global-Consumer-and-Workforce-Report-1.pdf
25. US SEC — EDGAR full-text search, 8-K filings mentioning "Item 1.05", 1 Jun to 11 Dec 2026, queried 11 Dec 2026, opened (JSON, partial sample). https://efts.sec.gov/LATEST/search-index?q=%22Item%201.05%22&forms=8-K&dateRange=custom&startdt=2026-06-01&enddt=2026-12-11
26. The Hacker News — "Microsoft Maps Three Salesforce Attack Paths Tied to a Year of ShinyHunters Activity", Jul 2026, opened. https://thehackernews.com/2026/07/microsoft-maps-year-long-shinyhunters.html
27. Help Net Security — "Volt Typhoon targeted enterprise control planes via ever-changing Silent Train relay network", 29 Oct 2026, opened; The Hacker News — "Hackers Exploited Cisco SD-WAN Flaw to Plant Malware Built to Steal Encryption Keys", Oct 2026, opened. https://www.helpnetsecurity.com/2026/10/29/volt-typhoon-silent-train-relay-network/ ; https://thehackernews.com/2026/10/hackers-exploited-cisco-sd-wan-flaw-to.html
28. CyberScoop — report on the 11 Dec CISA 2015 sunset and defense-bill talks, Dec 2026, opened (https://cyberscoop.com/?p=91403); The Record — "Extension of CISA 2015 info-sharing protections passes as part of House's defense bill", 2026 (date not shown), opened (https://therecord.media/cisa-2015-extension-passes-house-ndaa). The House funding-bill detail is search-level.

## Revision log

- **2026-12-11, round 2:** a third Reddit attempt (visible browser) was blocked again, so section 4 is unchanged. Added healthcare totals (3.3), telecom (3.4), passkeys (3.12) and an SEC 8-K sample (3.13). Re-checked CISA 2015: still unconfirmed. Upgraded to opened sources: Europol counts via The Record, the ENISA page, Microsoft's SaaS research via The Hacker News, Talos UAT-11473 via two outlets, and ransomware flags read directly from the KEV feed. Gaps list rewritten. Used 23 of 25 extra tool calls.
- **2026-12-11, first version:** initial report.
