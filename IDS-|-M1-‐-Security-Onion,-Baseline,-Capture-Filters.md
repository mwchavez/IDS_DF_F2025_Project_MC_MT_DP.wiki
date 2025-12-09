
## Issue: IDS-2 – Configure network interface(s) to see mirrored/tapped lab traffic 

Summary 
Configure Security Onion sensor to monitor a dedicated lab network and verify it can see traffic from a test VM. 

Work performed 

    Confirmed Security Onion sensor interface is bond0 (read-only) in SOC: 
    Configuration → sensor → interface → monitoring/zeek/suricata all set to bond0. 

    In VMware, attached Security Onion’s second NIC to a custom virtual network (VMnet2). 

    Created a Kali Linux VM and attached its second NIC to the same VMnet2. 

    Assigned Kali’s eth1 a static IP on an internal lab subnet (10.10.10.5/24). 

    Verified packets from Kali on the lab VLAN appear on the SO sensor interface using: 
    sudo tcpdump -ni bond0 host 10.10.10.5. 

Acceptance criteria 

     

    Sensor interface is clearly documented (bond0). 

     

    Sensor NIC is connected to a dedicated lab network in VMware. 

     

Test host on the same lab network can generate traffic that appears on bond0 in tcpdump. 


## Issue: IDS-3 – Verify packet capture with a simple test and confirm packets appear in SO 

Summary 
Generate simple test traffic in the lab and verify it is captured and processed by Security Onion (Zeek + Suricata). 

Work performed 

    From Kali (10.10.10.5 on eth1), generated ICMP and TCP traffic toward the lab subnet: 

    ping -c 5 10.10.10.100 

    sudo ping -b -c 5 10.10.10.255 

    nc -vz 10.10.10.100 80 / 443. 

    On Security Onion, confirmed packets from 10.10.10.5 on the sensor interface: 
    sudo tcpdump -ni bond0 host 10.10.10.5. 

    Verified the same traffic was processed by: 

    Zeek: zeek.conn entries visible in SOC → Hunt using the query 10.10.10.5. 

    Suricata: events/alerts visible in SOC → Hunt using the same IP filter. 

    Confirmed IDS pipeline end-to-end: capture → parse (Zeek/Suricata) → index → search (Hunt). 

Acceptance criteria 

    Sensor interface sees packets from lab host in tcpdump. 

    Zeek conn logs present for test traffic (visible in Hunt). 

    Suricata events present for test traffic (visible in Hunt). 

     

Screenshots captured and stored in repo/Wiki for documentation. 