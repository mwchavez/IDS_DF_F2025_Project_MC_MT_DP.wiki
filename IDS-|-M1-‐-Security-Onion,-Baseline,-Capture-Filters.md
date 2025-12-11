## Issue: IDS-1 – Create Security Onion VM/host with required OS, RAM, and disk 

Summary: 
Create a Security Onion VM/host in VMware with the required resources, complete the installer, and ensure the system is ready to act as an IDS sensor. 

Work performed 

    Downloaded the correct Security Onion ISO release for the lab. 

    Created a new VMware VM and allocated appropriate resources (CPU, RAM, disk) based on Security Onion recommendations. 

    Added at least two virtual NICs: one for management, one reserved for future monitoring/mirrored traffic. 

    Booted from the ISO and ran the Security Onion installer to completion (disk layout, OS install). 

    Performed initial post-install boot to ensure the system starts cleanly with no critical errors on console. 

    Documented VM settings (vCPUs, RAM, disk size, network adapter types) in the repo/Wiki for future reference. 

Acceptance criteria 

    Security Onion VM/host is successfully created in VMware and boots without errors. 

    VM has the required CPU, RAM, and disk resources configured and documented. 

    Management and monitoring NICs are present and visible to the OS. 

 

## Issue: IDS-2 – Configure network interface(s) to see mirrored/tapped lab traffic 

Summary: 
Configure Security Onion sensor to monitor a dedicated lab network and verify it can see traffic from a test VM. 

Work performed 

    Confirmed Security Onion sensor interface is bond0 (read-only) in SOC: Configuration → sensor → interface → monitoring/zeek/suricata all set to bond0. 

    In VMware, attached Security Onion’s second NIC to a custom virtual network (VMnet2) dedicated to lab monitoring. 

    Created a Kali Linux VM and attached its second NIC to the same VMnet2. 

    Assigned Kali’s eth1 a static IP on an internal lab subnet (10.10.10.5/24). 

    Verified packets from Kali on the lab VLAN appear on the SO sensor interface using: 
    sudo tcpdump -ni bond0 host 10.10.10.5 

Acceptance criteria 

    Sensor interface is clearly documented (bond0). 

    Sensor NIC is connected to a dedicated lab network in VMware. 

    Test host on the same lab network can generate traffic that appears on bond0 in tcpdump. 

<img width="1107" height="487" alt="bond0proof" src="https://github.com/user-attachments/assets/21bf34fb-f90c-47cd-bb4d-598217727262" />


## Issue: IDS-3 – Verify packet capture with a simple test (ping, curl) and confirm packets appear in SO 

Summary: 
Generate simple test traffic in the lab and verify it is captured and processed by Security Onion (Zeek + Suricata). 

Work performed 

    From Kali (10.10.10.5 on eth1), generated ICMP and TCP traffic toward the lab subnet, for example: 

    ping -c 5 10.10.10.100 

    sudo ping -b -c 5 10.10.10.255 

    nc -vz 10.10.10.100 80 / 443 (or equivalent curl/HTTP requests) 

    On Security Onion, confirmed packets from 10.10.10.5 on the sensor interface with: 
    sudo tcpdump -ni bond0 host 10.10.10.5 

    Verified the same traffic was processed by: 

    Zeek: conn entries visible in SOC → Hunt using the query 10.10.10.5. 

    Suricata: events/alerts visible in SOC → Hunt using the same IP filter (if any relevant signatures fire). 

    Confirmed IDS pipeline end-to-end: capture → parse (Zeek/Suricata) → index → search (Hunt). 

    Captured screenshots of Hunt/alerts views and stored them with the lab documentation. 

Acceptance criteria 

    Sensor interface sees packets from lab host in tcpdump. 

    Zeek conn logs present for test traffic (visible in Hunt). 

    Suricata events present for test traffic when applicable (visible in Hunt). 

    Screenshots captured and stored in repo/Wiki for documentation. 

 
![tcpdump proof](https://github.com/user-attachments/assets/512afd63-5c74-4006-abe0-84f0ca2fd629)



## Issue: IDS-4 – Capture 10–15 minutes of normal lab traffic during “quiet” time 

Summary: 
Capture a 10–15 minute baseline of normal lab traffic during a relatively quiet period and save it for later analysis. 

Work performed 

    Selected a “quiet” window where no intentional scans or attack traffic were being generated. 

    On the monitoring interface (bond0), started a capture for 10–15 minutes using tcpdump/tshark (or packet_monitor.sh adjusted for duration) to collect typical background traffic. 

    Saved the capture to a baseline file (for example, baseline_10min.pcap or an extended baseline_conn.log). 

    Verified the capture duration and packet count using tools like capinfos, tshark -r, or tcpdump -r. 

    Confirmed that the file contained a mix of normal lab traffic (DNS, web, management, etc.) and no intentional attack traffic. 

    Stored the baseline capture file in the repo or a documented path referenced by the Wiki. 

Acceptance criteria 

    Baseline capture file exists and covers approximately 10–15 minutes of normal lab traffic. 

    File is readable by Wireshark/tshark and associated tools. 

    Capture contains only expected “normal” lab behavior (no lab attack exercises). 

    Location and filename of the baseline capture are documented in the repo/Wiki. 

 

## Issue: IDS-5 – Summarize top talkers, ports, and protocols from baseline capture 

Summary: 
Analyze the baseline capture to identify top source/destination IPs, ports, and protocols, and record the findings. 

Work performed 

    Loaded the baseline 10–15 minute capture into Wireshark/tshark or used Zeek logs generated during the same window. 

    Calculated or exported statistics for: 

    Top source IP addresses (top talkers). 

    Top destination IPs or key services. 

    Top TCP/UDP ports by connection count or byte volume. 

    Protocol distribution (e.g., DNS, HTTP/HTTPS, ICMP, SMB). 

    Summarized findings in a short write-up or table (e.g., “Top 5 talkers,” “Top 5 ports,” “Protocol breakdown by percentage”). 

    Noted any unusual but still benign patterns (e.g., heavy DNS from one host, periodic management traffic). 

    Stored the summary alongside the baseline capture file in the repo/Wiki. 

Acceptance criteria 

    A written summary of baseline traffic exists describing top talkers, ports, and protocols. 

    Summary clearly references the specific baseline capture file and time window. 

    Any notable but benign traffic patterns are documented for future comparison. 

 

## Issue: IDS-6 – Write a one-page baseline doc (“what normal looks like”) and store it in the repo/Wiki 

Summary: 
Create a one-page narrative baseline document that explains what “normal” lab traffic looks like, using data from the baseline capture and summary. 

Work performed 

    Combined information from the baseline capture (IDS-4) and the statistical summary (IDS-5). 

    Wrote a one-page document (approximately a screenful in the Wiki) describing: 

    Typical daily/weekly traffic patterns in the lab. 

    Which hosts are usually the top talkers and why. 

    Common services and ports in use (DNS, HTTP/HTTPS, etc.). 

    Expected protocol mix and rough volume (light, moderate, heavy). 

    Included example observations such as “Lab Kali usually talks to SO on these ports…” or “Most background noise is DNS and broadcast traffic on X subnet.” 

    Added a short section on “how we’ll use this baseline” to detect anomalies later (e.g., spikes, new hosts, new ports). 

    Saved the document as baseline.md or a dedicated Wiki page linked from the IDS Milestone 1 section. 

Acceptance criteria 

    A single, cohesive baseline document exists in the repo/Wiki (about one page of content). 

    Document references the baseline capture and summarizes top talkers/ports/protocols in plain language. 

    Document clearly explains what “normal” looks like in this lab environment for future comparison. 

 

## Issue: IDS-7 – Draft initial capture filters (e.g., target subnets, exclude noisy broadcast ranges) 

Summary: 
Create an initial set of capture filters to focus on relevant lab traffic while excluding obvious noise, based on the established baseline. 

Work performed 

    Reviewed the baseline document and identified which hosts/subnets and protocols are most important to monitor. 

    Identified “noise” traffic types that are usually not helpful for higher-level analysis (e.g., ARP, some broadcast/multicast, routine management chatter). 

    Drafted an initial set of Berkeley Packet Filter (BPF) expressions, such as: 

    net 10.10.10.0/24 to focus on the lab subnet. 

    net 10.10.10.0/24 and not arp and not broadcast to reduce L2 noise. 

    (port 80 or port 443 or port 22) and net 10.10.10.0/24 to focus on key services. 

    Wrote down the intended use case for each filter (e.g., “HTTP/HTTPS focus,” “general lab subnet minus noise”). 

    Stored the draft filter list in the repo/Wiki (e.g., filters.md under the IDS docs). 

Acceptance criteria 

    A list of initial capture filters (BPF expressions) is drafted and stored in the repo/Wiki. 

    Each filter includes a brief description of its purpose and when to use it. 

    Filters are aligned with what the baseline says is important, and explicitly try to reduce obvious noise. 

 

## Issue: IDS-8 – Test each filter and ensure important traffic is still captured 

Summary: 
Validate each draft capture filter to confirm that it still captures important lab traffic while successfully excluding targeted noise. 

Work performed 

    For each draft filter from IDS-7, ran test captures with tcpdump/tshark on the monitoring interface using that filter. 

    During each test, generated normal lab traffic that should be included (e.g., DNS, HTTP/HTTPS, SSH from Kali to SO or other lab hosts). 

    Stopped each capture after a short window and inspected the pcap/log to verify: 

    Expected “important” traffic (from the baseline) was present. 

    Unwanted noise (e.g., ARP floods, broadcast traffic) was reduced or removed as intended. 

    Adjusted filters if they were too narrow (dropping useful traffic) or too broad (still capturing too much noise) and re-tested as needed. 

    Documented test results, including any filter revisions, in the repo/Wiki. 

Acceptance criteria 

    Every draft capture filter has been tested at least once against real lab traffic. 

    Filters successfully capture key traffic types identified in the baseline. 

    Unwanted noisy traffic is reduced/filtered out where intended. 

    Any filter changes made after testing are documented alongside the final filter definitions. 

 

## Issue: IDS-9 – Document final capture filters, where they are configured, and how to change them 

Summary: 
Finalize the capture filter set and document where filters are configured (both on the CLI and in Security Onion) and how to safely modify them. 

Work performed 

    Reviewed the tested filters from IDS-8 and selected a final set for routine use (e.g., default capture filter, HTTP/HTTPS-focused filter, troubleshooting filter). 

    Documented where capture filters live in the environment, such as: 

    Command-line usage examples for tcpdump/tshark on Kali or SO. 

    Any Security Onion configuration fields (e.g., sensor .yaml or SOC settings) where BPF filters can be applied. 

    Wrote step-by-step instructions for: 

    Applying a specific filter to a new capture. 

    Updating or replacing a filter in Security Onion configuration. 

    Rolling back changes if a new filter causes issues. 

    Noted any precautions (e.g., “don’t make capture filters too restrictive on production sensors; you may miss important events”). 

    Stored the final filter list and operational guidance in the repo/Wiki and linked it from the M1 section. 

Acceptance criteria 

    Final capture filters are clearly documented, including full BPF expressions. 

    Documentation states exactly where filters are configured and how to change them. 

    Instructions exist for safely updating filters and rolling back if needed. 

    Team members can use the Wiki to apply or modify capture filters without guessing. 

 