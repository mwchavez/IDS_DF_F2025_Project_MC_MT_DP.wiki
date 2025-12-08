Issue: IDS-2 – Configure network interface(s) to see mirrored/tapped lab traffic 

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
