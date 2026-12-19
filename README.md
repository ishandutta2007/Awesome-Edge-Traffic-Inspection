# Awesome-Edge-Traffic-Inspection

# Top Edge Traffic Inspection Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Network Detection & Response (NDR), Deep Packet Inspection (DPI), Intrusion Detection & Prevention (IDS/IPS), NetFlow/sFlow/IPFIX Analytics & eBPF Kernel Traffic Observability*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Traffic Inspection**. These tools analyze live network packets, L3–L7 protocol sessions, encrypted TLS handshakes (JA3/JA4 fingerprints), NetFlow/sFlow/IPFIX telemetry, and kernel socket flows at the network perimeter—detecting lateral movement, command-and-control (C2) beacons, volumetric DDoS attacks, data exfiltration, and anomalous edge traffic in real time.

**Examples** include Cloudflare Magic Network Monitoring / Prism, Datadog Cloud Network Monitoring, Splunk, ExtraHop, Vectra AI, Darktrace, Corelight, Cisco Secure Network Analytics (Stealthwatch), Kentik, and Sumo Logic (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-speed network security monitors and IDS/IPS engines (Zeek, Suricata, Snort), deep packet inspection libraries (nDPI, Arkime), NetFlow/sFlow collectors (Akvorado, Elastiflow, pmacct, ntopng), and zero-overhead eBPF traffic inspectors (Cilium Hubble, Tetragon, Retina) — ideal for SecOps engineers, network security architects, threat hunters, and NOC/SRE teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Magic Network Monitoring & Prism](https://cloudflare.com)**  
  Edge network visibility and traffic inspection suite ingesting NetFlow, sFlow, and Anycast edge telemetry to detect volumetric DDoS attacks, anomalous routing shifts, and edge threats in real time.

- **[Datadog Cloud Network Monitoring (CNM) & Cloud SIEM](https://datadoghq.com)**  
  Cloud-native network observability platform mapping pod-to-pod, service-to-service, and cross-region traffic flows alongside DNS health and automated threat detection rules.

- **[Splunk Enterprise Security & Splunk Stream](https://splunk.com)**  
  Enterprise SIEM and wire-data capture platform ingesting full packet metadata, NetFlow, and IDS alerts for security analytics, threat hunting, and compliance auditing.

- **[ExtraHop RevealX](https://extrahop.com)**  
  Cloud-native Network Detection and Response (NDR) platform performing real-time wire-data decryption, L2–L7 protocol analysis, and behavioral anomaly detection at multi-gigabit speeds.

- **[Vectra AI](https://vectra.ai)**  
  AI-driven Attack Signal Intelligence and NDR solution monitoring network, hybrid cloud, and identity traffic to surface active cyberattack progressions and lateral movement.

- **[Darktrace / Network](https://darktrace.com)**  
  Self-learning behavioral AI cyber defense platform continuously inspecting internal and edge network traffic to detect zero-day threats and autonomously interrupt malicious connections.

- **[Corelight](https://corelight.com)**  
  Enterprise Open NDR platform built on Zeek and Suricata delivering high-speed packet sensors, enriched network evidence logs, and encrypted traffic insights.

- **[Cisco Secure Network Analytics (formerly Stealthwatch)](https://cisco.com)**  
  Enterprise network visibility and security analytics platform leveraging NetFlow, IPFIX, and encrypted traffic analytics (ETA) to detect malware and policy violations without decryption.

- **[Kentik](https://kentik.com)**  
  Network observability platform unifying NetFlow/sFlow/IPFIX, BGP routing tables, SNMP, and synthetic tests to inspect edge peering traffic, DDoS vectors, and CDN performance.

- **[Sumo Logic (Cloud SIEM)](https://sumologic.com)**  
  Cloud-native log and network telemetry analytics service correlating VPC Flow Logs, firewall events, and edge proxy streams into prioritized security insights.

## Open-Source GitHub Projects

- **[Zeek (formerly Bro)](https://github.com)**  
  Flagship open-source network security monitor (NSM) that passively inspects live wire traffic and outputs rich, structured protocol logs (HTTP, DNS, TLS/JA4, SMB, SSH, Conn) for threat hunting.

- **[Suricata](https://github.com)**  
  High-performance, multi-threaded open-source Network IDS, IPS, and Network Security Monitoring engine featuring hardware acceleration, Lua scripting, and full EVE JSON output.

- **[Snort 3 (Cisco)](https://github.com)**  
  Industry-standard open-source Intrusion Detection and Prevention System featuring a multi-threaded architecture, deep packet inspection rules, and inline traffic blocking.

- **[Arkime (formerly Moloch)](https://github.com)**  
  Large-scale, open-source indexed packet capture (PCAP) and search system enabling SecOps teams to store, search, and export full network sessions via an intuitive web interface.

- **[ntopng](https://github.com)**  
  High-speed open-source web-based network traffic probe and flow analyzer providing real-time L7 application visibility, behavioral security checks, and historical traffic charts.

- **[nDPI (`ntop/nDPI`)](https://github.com)**  
  Leading open-source Deep Packet Inspection (DPI) library written in C capable of identifying 400+ network protocols and encrypted applications (QUIC, TLS, WireGuard, BitTorrent) on the fly.

- **[Akvorado](https://github.com)**  
  Modern, high-throughput open-source flow collector, enricher, and visualizer written in Go and backed by ClickHouse and Kafka for inspecting NetFlow, IPFIX, and sFlow edge traffic.

- **[pmacct](https://github.com)**  
  Versatile, carrier-grade open-source passive network monitoring suite collecting, aggregating, and exporting NetFlow, IPFIX, sFlow, BGP, and BMP telemetry into Kafka, SQL, or time-series stores.

- **[Malcolm (Idaho National Laboratory / CISA)](https://github.com)**  
  Comprehensive, turnkey open-source network traffic analysis suite bundling Zeek, Suricata, Arkime, OpenSearch, and CyberChef for inspecting PCAPs and live SPAN/TAP interfaces.

- **[Security Onion](https://github.com)**  
  All-in-one open-source Linux platform for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Wazuh, and Elastic/OpenSearch.

- **[Cilium Hubble](https://github.com)**  
  CNCF eBPF-based network and security observability platform providing deep L3/L4/L7 visibility into Kubernetes pod, DNS, HTTP, and gRPC traffic flows with zero sidecars.

- **[Tetragon (Cilium)](https://github.com)**  
  CNCF open-source eBPF-based Security Observability and Runtime Enforcement engine inspecting kernel-level socket connections, process executions, and file access in real time.

- **[Retina (Microsoft)](https://github.com)**  
  Cloud-native, eBPF-powered open-source distributed network observability platform for Kubernetes capturing packet drops, TCP retransmissions, DNS errors, and flow metrics.

- **[Coroot](https://github.com)**  
  Open-source eBPF observability tool automatically mapping real-time service-to-service network traffic, cross-AZ bandwidth, and latency anomalies without code instrumentation.

- **[CrowdSec](https://github.com)**  
  Modern, collaborative open-source Intrusion Prevention System (IPS) analyzing edge proxy, firewall, and service logs to block malicious IPs across Linux, Cloudflare, and NGINX.

- **[Wireshark & TShark](https://github.com)**  
  World's foremost open-source network protocol analyzer for interactive and CLI deep packet inspection across thousands of wire and wireless protocols.

- **[tcpdump & libpcap](https://github.com)**  
  Foundational, ubiquitous open-source command-line packet analyzer and capture library used on virtually every Linux/BSD edge router and server for raw traffic diagnostics.

- **[Kismet](https://github.com)**  
  Open-source wireless network and device detector, sniffer, wardriving tool, and WIDS (Wireless Intrusion Detection System) supporting Wi-Fi, Bluetooth, SDR, and Zigbee traffic.

- **[Netdata](https://github.com)**  
  Real-time, zero-configuration open-source monitoring agent featuring eBPF socket/connection tracking, softIRQ packet-drop diagnostics, and per-second interface throughput graphs.

- **[RITA (Real Intelligence Threat Analytics)](https://github.com)**  
  Open-source threat-hunting framework written in Go that ingests Zeek network logs to detect C2 beaconing, DNS tunneling, and long-connection exfiltration patterns.

### Additional Strong Open-Source Options

- **[GoFlow2 (Cloudflare)](https://github.com)** — High-performance, scalable NetFlow/IPFIX/sFlow collector written in Go by Cloudflare outputting structured Protobuf/JSON messages to Kafka.
- **[DPDK (Data Plane Development Kit)](https://github.com)** — Open-source kernel-bypass packet processing libraries enabling Suricata, Zeek, and custom DPI probes to inspect 100Gbps+ line-rate traffic.
- **[XDP-Tools (`xdp-project/xdp-tools`)](https://github.com)** — Open-source utilities and libraries for building eXpress Data Path (XDP) eBPF programs that inspect and drop malicious packets directly in the NIC driver.
