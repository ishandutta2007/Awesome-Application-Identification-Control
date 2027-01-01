# Awesome-Application-Identification-Control

## Top Application Identification & Control Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Layer-7 Application Identification, Deep Packet Inspection (DPI), Next-Gen Firewall (NGFW) App Control & Shadow SaaS/AI Governance*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Application Identification & Control**. These tools classify network traffic at Layer 7 regardless of port, protocol, or encryption—enabling granular allow/block policies, bandwidth shaping, shadow IT/AI discovery, TLS SNI/QUIC inspection, and application-aware threat prevention across enterprise perimeters and cloud workloads.



**Examples** include Palo Alto Networks App-ID, Zscaler, Netskope, Cato Networks, Fortinet FortiGate, Cisco Secure Firewall, Check Point, Cloudflare Zero Trust, Forcepoint, and Barracuda (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-speed Layer-7 Deep Packet Inspection (DPI) engines, open-source NGFW/UTM firewalls, eBPF process-to-socket application enforcement, and TLS/protocol fingerprinting — ideal for network security engineers, firewall architects, SOC analysts, and NetDevOps teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global Application Identification & Control market (spanning Next-Generation Firewalls, Deep Packet Inspection, and Security Service Edge/CASB) is valued at over **$25B–$30B+ annually** and continues to grow rapidly with cloud-native and GenAI adoption. The sector is **moderately fragmented**, featuring a few dominant enterprise platform leaders alongside specialized SASE, CASB, and open-source DPI challengers.

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Cisco Secure Firewall (Application Visibility and Control - AVC)](https://cisco.com)** | Enterprise NGFW platform leveraging Snort 3 and OpenAppID to detect evasive Layer-7 applications, enforce granular access policies, and prioritize business-critical traffic. | ~$600+ (Firepower 1010 + license) | 30-day free trial (Threat Defense Virtual evaluation) | ~$53.8B rev |
| **[Palo Alto Networks App-ID (NGFW & Prisma Access)](https://paloaltonetworks.com)** | Industry-pioneering Layer-7 traffic classification engine combining protocol decoding, heuristics, and decryption to accurately identify and control thousands of enterprise, SaaS, and GenAI applications. | ~$90/user/yr (Prisma Access) | 30-day free trial (Prisma Access / VM-Series evaluation) | ~$8.0B rev |
| **[Netskope (Next Gen SWG & CASB)](https://netskope.com)** | Context-aware SaaS and web security platform decoding cloud application APIs and JSON payloads to enforce granular instance- and activity-level controls (e.g., block upload while allowing view). | ~$10/user/mo (CASB/SWG) | 30-day free trial (enterprise evaluation) | ~$7.5B valuation |
| **[Fortinet FortiGate (Application Control)](https://fortinet.com)** | High-performance Next-Generation Firewall and SASE suite powered by FortiGuard Application Control signatures to identify, throttle, or block thousands of network and cloud applications. | ~$499+ (FortiGate 40F + FortiGuard) | 15-day free trial (FortiGate-VM evaluation) | ~$5.3B rev |
| **[Cato Networks (Cato SASE Cloud)](https://catonetworks.com)** | Converged SASE platform integrating global SD-WAN with cloud-native NGFW, Deep Packet Inspection (DPI), CASB application control, and automated threat prevention. | ~$10/user/mo (SASE) | 30-day free trial (full SASE PoC) | ~$3.0B valuation |
| **[Check Point Quantum & Harmony SASE (Application Control)](https://checkpoint.com)** | Unified network and cloud security platform utilizing AppWiki intelligence to govern thousands of Web 2.0, SaaS, and generative AI applications with granular user-aware policies. | ~$8/user/mo (Harmony SASE) | 14-day free trial (Harmony SASE / Quantum evaluation) | ~$2.4B rev |
| **[Zscaler Internet Access (ZIA)](https://zscaler.com)** | Cloud-native Security Service Edge (SSE) platform providing inline SSL/TLS inspection, granular cloud application control, tenant restrictions, and shadow IT/AI risk scoring. | ~$5/user/mo (Business) | 14-day free trial (full ZIA features, enterprise evaluation) | ~$2.2B rev |
| **[Cloudflare Zero Trust (Gateway & CASB)](https://cloudflare.com)** | Global cloud Secure Web Gateway and CASB combining HTTP/DNS/network traffic filtering, tenant control, and shadow IT discovery across distributed teams. | $7/user/mo (Pay-as-you-go) | Up to 50 users free forever (Gateway, Access, Tunnel) | ~$1.7B rev |
| **[Forcepoint ONE](https://forcepoint.com)** | All-in-one cloud SSE platform uniting SWG, CASB, and ZTNA to classify cloud application usage, enforce contextual access policies, and prevent sensitive data exfiltration. | ~$12/user/mo (SSE) | 30-day free trial (enterprise SSE evaluation) | ~$700M est. rev |
| **[Barracuda CloudGen Firewall & SASE](https://barracuda.com)** | Distributed enterprise firewall and SD-WAN platform providing Layer-7 application profiling, SSL inspection, granular QoS traffic shaping, and cloud-hosted policy management. | ~$650+ (Hardware/VM + license) | 30-day free trial (CloudGen Firewall VM) | ~$600M est. rev |



## Open-Source GitHub Projects



- **[nDPI (ntop Deep Packet Inspection)](https://github.com)**  

  Industry-leading open-source Layer-7 Deep Packet Inspection library capable of identifying 400+ protocols, SaaS platforms, encrypted TLS/QUIC applications, and network risks in real time.



- **[Cisco OpenAppID (Snort 3)](https://github.com)**  

  Open-source, Lua-extensible application detection framework embedded in Snort 3 enabling security teams to write custom Layer-7 application detectors and inline IPS/firewall rules.



- **[OPNsense](https://github.com)**  

  Full-featured open-source FreeBSD-based firewall and routing platform supporting Layer-7 application control (via Sensei/Zenarmor plugins, Suricata, and Squid proxy) with a modern web UI.



- **[pfSense CE](https://github.com)**  

  Widely deployed open-source firewall and router software supporting Layer-7 protocol/application filtering via Suricata, Snort OpenAppID, pfBlockerNG, and transparent proxy inspection.



- **[Netify Agent (Netifyd)](https://github.com)**  

  Open-source Deep Packet Inspection daemon built on nDPI that classifies network flows into specific applications, protocols, and SaaS categories with JSON telemetry streaming.



- **[Suricata](https://github.com)**  

  High-performance multi-threaded open-source IDS/IPS and network security engine featuring native application-layer protocol parsers (HTTP/2, TLS, QUIC, SMB, DNS) and inline NFQUEUE blocking.



- **[Zeek](https://github.com)**  

  Extensible open-source network traffic analyzer transforming wire packets into structured application-layer transaction logs and JA4 TLS fingerprints for behavioral app identification.



- **[OpenSnitch](https://github.com)**  

  Open-source GNU/Linux application-level firewall inspired by Little Snitch that intercepts outbound socket connections by process binary, user, domain, and IP with interactive rule prompts.



- **[Portmaster (Safing)](https://github.com)**  

  Privacy-focused open-source application firewall and DNS/network monitor providing per-application connection visibility, tracker blocking, and granular outbound rules.



- **[Cilium & Tetragon](https://github.com)**  

  eBPF-powered cloud-native networking and security suite enforcing L3–L7 application-aware policies (HTTP, gRPC, Kafka, DNS) and process-level network egress control in Kubernetes.



- **[ntopng](https://github.com)**  

  High-speed open-source network traffic probe and web dashboard powered by nDPI for real-time Layer-7 application visibility, behavioral anomaly detection, and flow policing.



- **[IPFire](https://github.com)**  

  Hardened open-source Linux firewall distribution featuring stateful packet inspection, Suricata-based Layer-7 IPS, URL/application filtering, and Quality of Service (QoS) traffic shaping.



- **[Squid Proxy](https://github.com)**  

  Battle-tested open-source caching and forwarding HTTP/HTTPS web proxy supporting SSL Bump TLS inspection, SNI domain/application ACLs, and bandwidth management.



- **[mitmproxy](https://github.com)**  

  Interactive, scriptable open-source TLS-capable intercepting proxy enabling deep inspection, modification, and policy enforcement over HTTP/1, HTTP/2, HTTP/3, and WebSocket application traffic.



- **[JA4+ Network Fingerprinting (FoxIO)](https://github.com)**  

  Open-source suite of network fingerprinting standards (JA4, JA4S, JA4H, JA4L) for identifying client applications, TLS stacks, and anomalous encrypted traffic without decryption.



- **[nftables & iptables Layer-7 / GeoIP](https://github.com)**  

  Core Linux kernel packet filtering framework supporting stateful connection tracking, cgroup/process-aware socket matching, and user-space DPI verdict queues (`NFQUEUE`).



### Additional Strong Open-Source Options



- **[OpenWrt](https://github.com)** for embedded/router Linux firmware supporting `open-app-filter` (OAF) and `netifyd` for lightweight Layer-7 application blocking.

- **[OpenAppFilter (OAF)](https://github.com)** for kernel-module-based Layer-7 application identification and parental/enterprise app blocking on OpenWrt routers.

- **[LuLu (Objective-See)](https://github.com)** for a free, open-source macOS application firewall blocking unauthorized outbound network connections per process.

- **[GlassWire / Sniffnet](https://github.com)** for cross-platform open-source visual network monitoring identifying active protocols, services, and remote hosts.

- **[Pi-hole & AdGuard Home](https://github.com)** for DNS-level application, service, and SaaS domain blocking across entire networks with zero client agents.



**Frameworks for building custom systems**: Combine **nDPI** or **Snort 3 (OpenAppID)** (Layer-7 protocol & SaaS classification) with **OPNsense** or **Cilium** (inline firewall & L7 policy enforcement), **JA4+ Fingerprinting** (encrypted client identification), and **ntopng** (real-time application visibility & QoS) for an end-to-end open-source application identification and control stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.
