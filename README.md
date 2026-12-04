# WK2-PM-FINAL-PENETRATION-TESTING-REPORT
FOOTPRINTING AND NETWORKSCANNING PHASES
WK2-PM-FINAL-PENETRATION-TESTING-REPORT

FOOTPRINTING AND NETWORK SCANNING PHASES

Pentester Name :okeke emmanuel

Date: 17 August 2026

Modules completed

W2-PM1 (Multiple Kali Tools)

W2-PM5 (Zenmap Scanning)

Client/Target

Networkwalks (secured written permission already)

My own local LAN Network

Permission secured from client?

Yes

Liability Disclaimer
I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purpose only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

Introduction
This report documents the reconnaissance (footprinting) and network scanning activities conducted as part of Week 2 of the Cybersecurity & Ethical Hacking internship program at Networkwalks.The assessment covers two primary activities:

Footprinting of the authorized target domain networkwalks.com using multiple Kali Linux tools. Network discovery of the author’s local LAN using Zenmap (Nmap GUI).

The objective was to demonstrate the progression from passive/public information gathering to active host discovery, while documenting findings, potential risks, and recommended mitigations.All commands were executed in a controlled lab environment. Each step includes the tool used, observed results, and an assessment of the information’s value from an attacker’s perspective.

Tools Used
Tools and Purpose

Kali Linux & Windows

Operating systems used for reconnaissance activities

WHOIS

Find domain registration details (owner, dates, name servers).

whatweb

Fingerprint web technologies (server, CMS, plugins, IP).

nslookup

Resolve the domain name to its IP address using DNS.

curl -I

Read the HTTP response headers of the website.

wafw00f

Detect whether a Web Application Firewall protects the site.

dnsrecon

Enumerate all DNS records (NS, MX, SPF, TXT, SRV).

Zenmap (Nmap GUI)

Scan the local subnet to find live hosts, IPs and MAC addresses.

Windows CMD

Local IP and MAC address identification

Activities Performed 4.1 Footprinting & Reconnaissance (networkwalks.com)
Reconnaissance was performed against the authorized domain using six Kali Linux tools. The following information was collected:

WHOIS : Retrieved domain registration details and identified the authoritative name servers.

WhatWeb : Identified the technology stack, including WordPress 7.0.4 and WP Download Manager 3.3.58, along with additional server and plugin information.

nslookup: Resolved the domain to the IP address 192.232.216.135.

curl -I : Retrieved HTTP response headers and revealed the WordPress REST API endpoint /wp-json/.

wafw00f : Detected the presence of a Web Application Firewall: ModSecurity (SpiderLabs).

dnsrecon : Enumerated DNS records, including name servers, mail servers (MX), SPF/TXT records, service records (SRV), and DNS software information

4.2 Network Scanning with Zenmap (Local LAN)

Network discovery was performed on my local network using Zenmap.

The local IP address and subnet were identified using the Windows ipconfig command. A Ping Scan was executed against the local subnet to discover live hosts. Four live hosts were identified 10.0.0.1 10.0.0.4 10.0.0.19 10.0.0.5

Corresponding MAC addresses were collected. A network topology map was generated in Zenmap and exported to PDF.

Risk Analysis / Impact

The findings below are based solely on information-gathering and host-discovery activities. No exploitation or vulnerability validation was performed.

Web technology and version information exposed

Evidence: WhatWeb identified WordPress and WP Download Manager Potential Impact: Facilitates targeted research and potential identification of known issues Risk Level: Medium

Public IP address of the web server identified
Evidence: nslookup resolved the domain to 192.232.216.135 Potential Impact: Provides network location information for further mapping Risk Level: Low

Technical information disclosed via HTTP headers
Evidence: curl revealed HTTP headers and the /wp-json/ endpoint Potential Impact: Assists technology fingerprinting and further enumeration Risk Level: Low

WAF technology identified
Evidence: wafw00f detected ModSecurity (SpiderLabs) Potential Impact: Reveals aspects of the security architecture Risk Level: Low

DNS infrastructure details exposed
Evidence: dnsrecon returned NS, MX, SPF/TXT, and SRV records Potential Impact: Helps build a broader view of the organization’s infrastructure Risk Level: Medium

Multiple live hosts visible on local network
Evidence: Zenmap discovered four active hosts Potential Impact: Unknown or unauthorized devices may exist on the network Risk Level: Medium

Risk Level Key: Critical | Medium | Low

These observations represent information disclosure and visibility issues rather than confirmed vulnerabilities. Additional authorized testing would be required to determine whether any of the identified information can be leveraged for exploitation.

Recommendations
Based on the findings, the following recommendations are provided:

Minimize Public Technology Disclosure

Regularly review the amount of technology and version information exposed by the website and associated services.

Maintain Software Updates

Ensure CMS platforms, plugins, and related components are kept up to date and monitored against current security advisories.

Review HTTP Response Headers

Configure the web server to reduce unnecessary technical information in HTTP headers where feasible.

Audit DNS Records Periodically

Review public DNS records to ensure only necessary services and information are exposed.

Maintain and Tune the WAF

Keep ModSecurity (or equivalent) enabled, properly configured, and regularly updated.

Conduct Regular Internal Network Discovery

Perform authorized internal scans to maintain an accurate inventory of active devices.

Investigate Unknown Devices

Any unexpected host discovered during network scanning should be investigated and verified.

Maintain Accurate Network Documentation

Keep network topology diagrams and device inventories current.

Always Obtain Proper Authorization

Reconnaissance and scanning activities must only be performed against systems and networks for which explicit permission has been granted.

Conclusion
During Week 2 of the Cybersecurity & Ethical Hacking internship, footprinting and network scanning activities were successfully completed.

The footprinting phase demonstrated how publicly available information about a domain can be systematically collected using standard Kali Linux tools. The network scanning phase showed how live hosts, IP addresses, and MAC addresses can be discovered on a local network, along with the generation of a network topology map. These exercises reinforced that thorough information gathering is a critical foundation of any security assessment. Clear documentation of methodology, findings, risk, and recommendations is essential for producing useful security reports.

All activities were conducted strictly within the authorized scope of the educational program.

Evidence
WHOIS output

<img width="636" height="453" alt="image" src="https://github.com/user-attachments/assets/b1e78307-a4f1-4f45-9dc2-61fcee0bfc45" />
<img width="615" height="463" alt="image" src="https://github.com/user-attachments/assets/12e1b05f-5983-4dbb-ad03-23accc1853f8" />
<img width="631" height="457" alt="image" src="https://github.com/user-attachments/assets/ed329afd-f90d-4929-839b-294ac2c31ba8" />
WhatWeb results
<img width="619" height="460" alt="image" src="https://github.com/user-attachments/assets/b36a5f5f-92d5-4868-bd9b-a2dcf743f517" />
nslookup resolution
<img width="629" height="447" alt="image" src="https://github.com/user-attachments/assets/d0caf3a7-4d91-49d5-95f4-dfe717b165cb" />
curl HTTP headers
<img width="634" height="196" alt="image" src="https://github.com/user-attachments/assets/a6cb1fca-841b-4c24-8f87-1a4100335bbb" />
wafw00f detection
<img width="636" height="360" alt="image" src="https://github.com/user-attachments/assets/f067926c-f926-40af-bb1a-cd9b434de24b" />
dnsrecon enumeration
<img width="615" height="350" alt="image" src="https://github.com/user-attachments/assets/095d0c8e-06da-465d-b939-15f2f27d8f17" />
<img width="628" height="351" alt="image" src="https://github.com/user-attachments/assets/2be68b2e-0723-4bec-bed1-307910faa2b4" />
<img width="628" height="350" alt="image" src="https://github.com/user-attachments/assets/1904b061-873e-4c46-ac7f-dcf6bbcefe39" />
<img width="628" height="350" alt="image" src="https://github.com/user-attachments/assets/2322b374-ee40-46ae-a821-be0b47f612b1" />
Zenmap scan results
<img width="940" height="461" alt="image" src="https://github.com/user-attachments/assets/06d2c2b2-46b9-4455-8c9f-dabe5b963dbf" />
-END-
