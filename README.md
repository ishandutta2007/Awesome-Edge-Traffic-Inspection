<p align="center">
  <img src="assets/banner.svg" alt="Awesome Edge Traffic Inspection Banner — NDR, DPI, IDS/IPS, NetFlow & eBPF Observability" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Edge-Traffic-Inspection?style=flat-square&color=blue" alt="Last Commit" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Edge Traffic Inspection

> **Curated List of Top Edge Traffic Inspection, Network Detection & Response (NDR), Deep Packet Inspection (DPI), Intrusion Detection & Prevention (IDS/IPS), NetFlow/sFlow/IPFIX Analytics & eBPF Kernel Traffic Observability Tools**  
> *Last updated: December 2026*

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Edge Traffic Inspection** and **Real-Time Network Security Monitoring**. These tools analyze live network packets, L3–L7 protocol sessions, encrypted TLS handshakes (JA3/JA4 fingerprints), NetFlow/sFlow/IPFIX telemetry, and eBPF kernel socket flows at the network perimeter—detecting lateral movement, command-and-control (C2) beacons, volumetric DDoS attacks, data exfiltration, and anomalous edge traffic in real time.

Whether you are a **SecOps engineer**, **network security architect**, **threat hunter**, or **NOC/SRE team**, this curated guide helps you evaluate both enterprise NDR/SIEM platforms and self-hosted open-source packet inspection engines.

---

## 📑 Table of Contents

- [🌐 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 🌐 Sector Overview & Market Dynamics

The global **Network Detection and Response (NDR)** market is valued at approximately **$4.1B–$4.34B in 2026** (up from ~$3.8B–$4.1B in 2025), while the broader **Deep Packet Inspection (DPI)** and packet-processing market spans **$5.7B–$6.6B** for core software/security DPI and **$41B–$48B** when including carrier-grade hardware and 5G infrastructure. The sector is **moderately concentrated and actively consolidating**: major platform giants (Cisco, Palo Alto Networks, Microsoft, Datadog) are bundling NDR into broader XDR/SASE suites, while specialized pure-play and eBPF-native innovators compete on encrypted-traffic AI analytics and zero-overhead kernel telemetry.

---

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco Secure Network Analytics (formerly Stealthwatch)](https://cisco.com)** | Enterprise network visibility and security analytics platform leveraging NetFlow, IPFIX, and encrypted traffic analytics (ETA) to detect malware and policy violations without decryption. | Custom quote (Flow Rate Licenses based on flows/sec + Management Console & Flow Collectors) | **90-day grace period** on Management Console for on-prem evaluation; DevNet sandbox / partner-led PoC | **$63.3B** FY2026 revenue (Cisco) |
| **[Splunk Enterprise Security & Splunk Stream](https://splunk.com)** | Enterprise SIEM and wire-data capture platform ingesting full packet metadata, NetFlow, and IDS alerts for security analytics, threat hunting, and compliance auditing. | **~$1,800–$2,000+/year** (1 GB/day base platform) + ES add-on multiplier | **60-day free trial** for Splunk Enterprise (no credit card); ES requires sales-led PoC | **~$4.3B** ARR at acquisition (Cisco: **$63.3B** FY2026 rev; $28B acquisition) |
| **[Datadog Cloud Network Monitoring (CNM) & Cloud SIEM](https://datadoghq.com)** | Cloud-native network observability platform mapping pod-to-pod, service-to-service, and cross-region traffic flows alongside DNS health and automated threat detection rules. | **$5/host/month** (list price for CNM; volume/enterprise discounts available) | **14-day free trial** with full platform access (Infrastructure, APM, CNM) | **$3.43B** FY2025 revenue (~$4.52B 2026 est.) |
| **[Cloudflare Magic Network Monitoring & Prism](https://cloudflare.com)** | Edge network visibility and traffic inspection suite ingesting NetFlow, sFlow, and Anycast edge telemetry to detect volumetric DDoS attacks, anomalous routing shifts, and edge threats in real time. | **Free** core Network Flow tier; Enterprise add-on pricing via custom quote | **Free forever** core Network Flow tier (NetFlow/sFlow ingestion, top protocols/ports/TCP flags via dashboard) | **$2.17B** FY2025 revenue (~$2.73B TTM 2026) |
| **[Darktrace / Network](https://darktrace.com)** | Self-learning behavioral AI cyber defense platform continuously inspecting internal and edge network traffic to detect zero-day threats and autonomously interrupt malicious connections. | **$50,000+/year** (mid-to-large enterprise annual subscription based on connected devices/endpoints) | **30-day PoC trial** (appliance/virtual sensor passively monitoring live traffic) | **~$545M** (£484M) annual revenue; **$5.3B** acquisition valuation |
| **[Sumo Logic (Cloud SIEM)](https://sumologic.com)** | Cloud-native log and network telemetry analytics service correlating VPC Flow Logs, firewall events, and edge proxy streams into prioritized security insights. | Custom credit-based quote (Essentials & Enterprise Suite / Cloud SIEM; Flex credit ingestion) | **30-day free trial** (1 GB/day, up to 20 users); converts to **Free tier** (3 users, 7-day retention, 90-day inactivity limit) | **~$250M–$300M+** est. revenue; **$1.7B** acquisition valuation |
| **[ExtraHop RevealX](https://extrahop.com)** | Cloud-native Network Detection and Response (NDR) platform performing real-time wire-data decryption, L2–L7 protocol analysis, and behavioral anomaly detection at multi-gigabit speeds. | Custom enterprise quote (scaled by Gbps throughput, data retention, and sensor type) | **Guided interactive demo / PoC trial** (requestable via website or CrowdStrike Marketplace) | **~$200M** ARR; **$900M** acquisition valuation |
| **[Vectra AI](https://vectra.ai)** | AI-driven Attack Signal Intelligence and NDR solution monitoring network, hybrid cloud, and identity traffic to surface active cyberattack progressions and lateral movement. | Custom enterprise quote (scaled by telemetry volume, modules, and SaaS vs. on-prem) | **45-day trial / PoC** (for targeted modules like Identity) or guided test drive | **~$120M–$180M** est. revenue; **$1.2B** private valuation |
| **[Corelight](https://corelight.com)** | Enterprise Open NDR platform built on Zeek and Suricata delivering high-speed packet sensors, enriched network evidence logs, and encrypted traffic insights. | Custom annual subscription (scaled by Gbps throughput and hardware/virtual/cloud sensors) | **Sales-led PoC / live custom demo** (no self-serve free tier; open-source Zeek/Suricata available separately) | **~$98M** est. revenue; **$900M** private valuation |
| **[Kentik](https://kentik.com)** | Network observability platform unifying NetFlow/sFlow/IPFIX, BGP routing tables, SNMP, and synthetic tests to inspect edge peering traffic, DDoS vectors, and CDN performance. | **$2,000/month** (Pro Plan, billed annually); Premier Plan via custom quote | **30-day free trial** of Kentik Network Intelligence Platform | **~$25M–$47M** est. ARR; **~$370M+** pre-acquisition valuation (acquired by Infoblox) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Netdata (`netdata/netdata`)](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, zero-configuration open-source monitoring agent featuring eBPF socket/connection tracking, softIRQ packet-drop diagnostics, and per-second interface throughput graphs.

- **[Cilium & Hubble (`cilium/cilium`)](https://github.com/cilium/cilium)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/cilium?style=social&color=white)](https://github.com/cilium/cilium/stargazers)  
  CNCF eBPF-based networking, observability, and security platform (with Hubble) providing deep L3/L4/L7 visibility into Kubernetes pod, DNS, HTTP, and gRPC traffic flows with zero sidecars.

- **[CrowdSec (`crowdsecurity/crowdsec`)](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Modern, collaborative open-source Intrusion Prevention System (IPS) analyzing edge proxy, firewall, and service logs to block malicious IPs across Linux, Cloudflare, and NGINX.

- **[Wireshark & TShark (`wireshark/wireshark`)](https://github.com/wireshark/wireshark)** [![GitHub_Stars](https://img.shields.io/github/stars/wireshark/wireshark?style=social&color=white)](https://github.com/wireshark/wireshark/stargazers)  
  World's foremost open-source network protocol analyzer for interactive and CLI deep packet inspection across thousands of wire and wireless protocols.

- **[ntopng (`ntop/ntopng`)](https://github.com/ntop/ntopng)** [![GitHub_Stars](https://img.shields.io/github/stars/ntop/ntopng?style=social&color=white)](https://github.com/ntop/ntopng/stargazers)  
  High-speed open-source web-based network traffic probe and flow analyzer providing real-time L7 application visibility, behavioral security checks, and historical traffic charts.

- **[Zeek (`zeek/zeek`)](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Flagship open-source network security monitor (NSM) that passively inspects live wire traffic and outputs rich, structured protocol logs (HTTP, DNS, TLS/JA4, SMB, SSH, Conn) for threat hunting.

- **[Coroot (`coroot/coroot`)](https://github.com/coroot/coroot)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF observability tool automatically mapping real-time service-to-service network traffic, cross-AZ bandwidth, and latency anomalies without code instrumentation.

- **[Arkime (`arkime/arkime`)](https://github.com/arkime/arkime)** [![GitHub_Stars](https://img.shields.io/github/stars/arkime/arkime?style=social&color=white)](https://github.com/arkime/arkime/stargazers)  
  Large-scale, open-source indexed packet capture (PCAP) and search system enabling SecOps teams to store, search, and export full network sessions via an intuitive web interface.

- **[Suricata (`OISF/suricata`)](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring engine featuring hardware acceleration, Lua scripting, and full EVE JSON output.

- **[Tetragon (`cilium/tetragon`)](https://github.com/cilium/tetragon)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  CNCF open-source eBPF-based Security Observability and Runtime Enforcement engine inspecting kernel-level socket connections, process executions, and file access in real time.

- **[Security Onion (`Security-Onion-Solutions/securityonion`)](https://github.com/Security-Onion-Solutions/securityonion)** [![GitHub_Stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers)  
  All-in-one open-source Linux platform for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Wazuh, and Elastic/OpenSearch.

- **[nDPI (`ntop/nDPI`)](https://github.com/ntop/nDPI)** [![GitHub_Stars](https://img.shields.io/github/stars/ntop/nDPI?style=social&color=white)](https://github.com/ntop/nDPI/stargazers)  
  Leading open-source Deep Packet Inspection (DPI) library written in C capable of identifying 400+ network protocols and encrypted applications (QUIC, TLS, WireGuard, BitTorrent) on the fly.

- **[DPDK (`DPDK/dpdk`)](https://github.com/DPDK/dpdk)** [![GitHub_Stars](https://img.shields.io/github/stars/DPDK/dpdk?style=social&color=white)](https://github.com/DPDK/dpdk/stargazers)  
  Open-source kernel-bypass packet processing libraries enabling Suricata, Zeek, and custom DPI probes to inspect 100Gbps+ line-rate traffic.

- **[Snort 3 (`snort3/snort3`)](https://github.com/snort3/snort3)** [![GitHub_Stars](https://img.shields.io/github/stars/snort3/snort3?style=social&color=white)](https://github.com/snort3/snort3/stargazers)  
  Industry-standard open-source Intrusion Detection and Prevention System featuring a multi-threaded architecture, deep packet inspection rules, and inline traffic blocking.

- **[tcpdump (`the-tcpdump-group/tcpdump`)](https://github.com/the-tcpdump-group/tcpdump)** [![GitHub_Stars](https://img.shields.io/github/stars/the-tcpdump-group/tcpdump?style=social&color=white)](https://github.com/the-tcpdump-group/tcpdump/stargazers)  
  Foundational, ubiquitous open-source command-line packet analyzer and capture library used on virtually every Linux/BSD edge router and server for raw traffic diagnostics.

- **[Retina (`microsoft/retina`)](https://github.com/microsoft/retina)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/retina?style=social&color=white)](https://github.com/microsoft/retina/stargazers)  
  Cloud-native, eBPF-powered open-source distributed network observability platform for Kubernetes capturing packet drops, TCP retransmissions, DNS errors, and flow metrics.

- **[Akvorado (`akvorado/akvorado`)](https://github.com/akvorado/akvorado)** [![GitHub_Stars](https://img.shields.io/github/stars/akvorado/akvorado?style=social&color=white)](https://github.com/akvorado/akvorado/stargazers)  
  Modern, high-throughput open-source flow collector, enricher, and visualizer written in Go and backed by ClickHouse and Kafka for inspecting NetFlow, IPFIX, and sFlow edge traffic.

- **[Kismet (`kismetwireless/kismet`)](https://github.com/kismetwireless/kismet)** [![GitHub_Stars](https://img.shields.io/github/stars/kismetwireless/kismet?style=social&color=white)](https://github.com/kismetwireless/kismet/stargazers)  
  Open-source wireless network and device detector, sniffer, wardriving tool, and WIDS (Wireless Intrusion Detection System) supporting Wi-Fi, Bluetooth, SDR, and Zigbee traffic.

- **[pmacct (`pmacct/pmacct`)](https://github.com/pmacct/pmacct)** [![GitHub_Stars](https://img.shields.io/github/stars/pmacct/pmacct?style=social&color=white)](https://github.com/pmacct/pmacct/stargazers)  
  Versatile open-source network telemetry collector supporting NetFlow, IPFIX, sFlow, BGP, BMP, and streaming telemetry for edge routing and ISP traffic accounting.

- **[nfdump (`phaag/nfdump`)](https://github.com/phaag/nfdump)** [![GitHub_Stars](https://img.shields.io/github/stars/phaag/nfdump?style=social&color=white)](https://github.com/phaag/nfdump/stargazers)  
  Fast, lightweight open-source NetFlow/sFlow/IPFIX collector and analysis toolset for capturing, filtering, and aggregating high-volume edge flow records.

- **[XDP-Tools (`xdp-project/xdp-tools`)](https://github.com/xdp-project/xdp-tools)** [![GitHub_Stars](https://img.shields.io/github/stars/xdp-project/xdp-tools?style=social&color=white)](https://github.com/xdp-project/xdp-tools/stargazers)  
  Open-source utilities and libraries for building eXpress Data Path (XDP) eBPF programs that inspect and drop malicious packets directly in the NIC driver.

- **[GoFlow2 (`netsampler/goflow2`)](https://github.com/netsampler/goflow2)** [![GitHub_Stars](https://img.shields.io/github/stars/netsampler/goflow2?style=social&color=white)](https://github.com/netsampler/goflow2/stargazers)  
  High-performance, scalable NetFlow/IPFIX/sFlow collector written in Go (originally by Cloudflare) outputting structured Protobuf/JSON messages to Kafka.

- **[RITA (`activecm/rita`)](https://github.com/activecm/rita)** [![GitHub_Stars](https://img.shields.io/github/stars/activecm/rita?style=social&color=white)](https://github.com/activecm/rita/stargazers)  
  Open-source threat-hunting framework written in Go that ingests Zeek network logs to detect C2 beaconing, DNS tunneling, and long-connection exfiltration patterns.

- **[Malcolm (`idaholab/Malcolm`)](https://github.com/idaholab/Malcolm)** [![GitHub_Stars](https://img.shields.io/github/stars/idaholab/Malcolm?style=social&color=white)](https://github.com/idaholab/Malcolm/stargazers)  
  Powerful, easily deployable open-source network traffic analysis tool suite combining Zeek, Suricata, Arkime, and OpenSearch Dashboards for full-packet & flow forensics.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Traffic-Inspection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Traffic-Inspection&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Edge Traffic Inspection**! 🙏  
If you find this curated list helpful for your SecOps, NDR, or network observability workflows:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools via Pull Request
- 📢 **Share** it with your security and networking teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!
