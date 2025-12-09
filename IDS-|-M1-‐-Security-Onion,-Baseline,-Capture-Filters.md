## Issue: IDS-1 – Deploy Security Onion and confirm SOC access

Summary
Stand up a Security Onion VM in VMware, complete initial setup, and verify the SOC web interface is reachable from the management network.

Work performed

* Downloaded the Security Onion ISO and created a new VMware VM with at least two NICs (one for management, one reserved for monitoring).

* Configured the management NIC for NAT/Bridged networking so it could reach the internet for updates and be reachable from Kali/host.

* Booted from the ISO and ran through the setup wizard: selected the appropriate standalone/sensor deployment, set a static management IP, gateway, DNS, and hostname, and created the initial admin account.

* Allowed access to SOC from the management workstation using so-allow / SOC configuration.

* From the host or Kali, browsed to https://<SO-management-IP> and confirmed the SOC login page loaded successfully.

* Logged in with the admin account and verified the main Security Onion dashboard loaded and showed system status without errors.

Acceptance criteria

* Security Onion VM boots successfully with a documented static management IP.

* SOC web interface is reachable from the management workstation via HTTPS.

* Admin user can log in and view the main Security Onion dashboard without errors.

## Issue: IDS-2 – Configure network interface(s) to see mirrored/tapped lab traffic

Summary
Configure Security Onion sensor to monitor a dedicated lab network and verify it can see traffic from a test VM.

Work performed

* Confirmed Security Onion sensor interface is bond0 (read-only) in SOC: Configuration → sensor → interface → monitoring/zeek/suricata all set to bond0.

* In VMware, attached Security Onion’s second NIC to a custom virtual network (VMnet2) dedicated to lab monitoring.

* Created a Kali Linux VM and attached its second NIC to the same VMnet2.

* Assigned Kali’s eth1 a static IP on an internal lab subnet (10.10.10.5/24).

* Verified packets from Kali on the lab VLAN appear on the SO sensor interface using:
* sudo tcpdump -ni bond0 host 10.10.10.5

Acceptance criteria

* Sensor interface is clearly documented (bond0).

* Sensor NIC is connected to a dedicated lab network in VMware.

* Test host on the same lab network can generate traffic that appears on bond0 in tcpdump.

## Issue: IDS-3 – Verify packet capture with a simple test and confirm packets appear in SO

Summary
Generate simple test traffic in the lab and verify it is captured and processed by Security Onion (Zeek + Suricata).

Work performed

* From Kali (10.10.10.5 on eth1), generated ICMP and TCP traffic toward the lab subnet:

* ping -c 5 10.10.10.100

* sudo ping -b -c 5 10.10.10.255

* nc -vz 10.10.10.100 80 / 443

* On Security Onion, confirmed packets from 10.10.10.5 on the sensor interface with:
* sudo tcpdump -ni bond0 host 10.10.10.5

* Verified the same traffic was processed by:

* Zeek: conn entries visible in SOC → Hunt using the query 10.10.10.5.

* Suricata: events/alerts visible in SOC → Hunt using the same IP filter.

* Confirmed IDS pipeline end-to-end: capture → parse (Zeek/Suricata) → index → search (Hunt).

* Captured screenshots of Hunt/alerts views and stored them with the lab documentation.

Acceptance criteria

* Sensor interface sees packets from lab host in tcpdump.

* Zeek conn logs present for test traffic (visible in Hunt).

* Suricata events present for test traffic (visible in Hunt).

* Screenshots captured and stored in repo/Wiki for documentation.

## Issue: IDS-4 – Capture baseline network traffic with packet_monitor.sh

Summary
Create a simple Bash script on Kali to capture a baseline of network traffic with tshark and save it to a structured log file for later comparison.

Work performed

* On Kali, created packet_monitor.sh in the IDS lab working directory.

* Implemented automatic detection of the primary network interface (e.g., parsing ip route to get the default route interface) instead of hard-coding eth0/ens33.

* Used tshark in the script to capture exactly 100 packets from the detected interface.

* Configured tshark output to include: Timestamp, SourceIP, DestIP, Protocol, and PacketLength.

* Script writes a header line (Timestamp SourceIP DestIP Protocol PacketLength) and then appends the tshark output to baseline_conn.log.

* Ran packet_monitor.sh and generated baseline_conn.log in the lab directory.

* Opened baseline_conn.log and verified it contained the header plus 100 rows of packet data with the expected fields.

* Added packet_monitor.sh and baseline_conn.log to the repo for documentation and reuse.

Acceptance criteria

* packet_monitor.sh exists in the repo and runs without errors on Kali.

* Script auto-detects the active network interface (no hard-coded interface names).

* baseline_conn.log is created with a header row and exactly 100 packet entries.

* Each entry clearly shows Timestamp, SourceIP, DestIP, Protocol, and PacketLength.

## Issue: IDS-5 – Define and document baseline capture filters

Summary
Design and test baseline capture filters (BPF expressions) for the lab network and document their usage for tcpdump/tshark and future SO tuning.

Work performed

* Identified key lab subnets and hosts (Kali, Security Onion management, lab VLAN ranges) to determine which traffic is relevant.

* Drafted initial BPF capture filters for common use cases, such as:

* net 10.10.10.0/24

* net 10.10.10.0/24 and not port 53 and not port 22

* icmp or port 80 or port 443

* Tested each filter on Kali using tcpdump/tshark to verify:

* Filter syntax was valid.

* Captured packets matched the intended traffic (lab subnet, ICMP, HTTP/HTTPS, etc.).

* Captured short filtered traces and spot-checked them to ensure they did not include obvious unrelated noise.

* Documented the final baseline filters and example commands in the repo/Wiki, including a short description of when to use each filter.

Acceptance criteria

* At least 2–3 BPF capture filters are defined, tested, and documented.

* Example tcpdump/tshark commands for each filter are included in the documentation.

* Filters reliably include relevant lab traffic while excluding clearly unwanted noise.

* Baseline capture filter set is available in the repo/Wiki for reuse in later IDS tasks.