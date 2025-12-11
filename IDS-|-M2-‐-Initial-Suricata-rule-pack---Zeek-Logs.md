## Issue: IDS-10 – Identify lab attack scenarios and map existing Suricata rules

Summary: 
Identify a small set of repeatable lab attack scenarios (port scan, brute force, HTTP attack, etc.) and map each scenario to at least one existing Suricata rule/signature that should fire.

Work performed

    Reviewed the lab environment and picked 3–5 realistic attack scenarios to re-run during the semester, for example:

    TCP port scan against the Security Onion/Kali targets (nmap).

    SSH brute force attempt against a Linux host (hydra/medusa or simple scripted SSH attempts).

    HTTP attack or suspicious request (e.g., Nikto scan, basic SQLi string in a URL, or generic web scanner).

    Simple DNS tunneling-style behavior or suspicious DNS queries (e.g., long/odd domain names).

    In Security Onion, searched the Suricata ruleset (ET/Open, local.rules, etc.) for signatures that match each scenario, using keywords like “SCAN,” “SSH brute force,” “SQL injection,” “Nikto,” “DNS TUNNEL,” etc.

    For each scenario, recorded:

    Scenario name and tool/command used (e.g., “Full TCP connect scan via nmap -sT”).

    At least one Suricata rule SID, rule name/message, and classification that should trigger.

    Created a “scenario-to-rule” mapping table in the repo/Wiki so each lab run knows which alerts to expect.

Acceptance criteria

    At least 3 distinct lab attack scenarios are clearly defined and documented.

    Each scenario has at least one Suricata rule mapped to it (SID + rule name).

    Scenario-to-rule mapping is stored in the repo/Wiki for reuse in later tasks.

## Issue: IDS-11 – Enable/disable or adjust Suricata rules to create a focused “lab rule pack”

Summary: 
Tune the Suricata ruleset so that a focused subset (“lab rule pack”) is enabled for the chosen lab scenarios, while unnecessary/noisy signatures are disabled.

Work performed

    Exported or noted the SIDs identified in IDS-10 that correspond to the chosen lab attack scenarios.

    In Security Onion’s rules management (SOC → Configuration → rules or equivalent), ensured all scenario-relevant SIDs were enabled.

    Identified obviously irrelevant or noisy signatures for this lab (e.g., signatures for protocols or services not present in the environment) and disabled them to reduce noise.

    For any signatures that were too chatty but still useful, adjusted them where supported by Security Onion, for example:

    Narrowed target ports or IP ranges to the lab subnet.

    Enabled thresholding/suppression for overly frequent alerts.

    Documented the final “lab rule pack” as a list of:

    Enabled core SIDs per scenario.

    Any disabled/modified SIDs and the reasoning.

    Saved a snapshot/export of the lab rule pack configuration (or screenshots of the SOC rules page) in the repo/Wiki.

Acceptance criteria

    A clearly defined “lab rule pack” exists with a known set of enabled Suricata SIDs.

    All SIDs needed for the chosen scenarios are enabled.

    Obvious non-lab / noisy signatures are disabled or tuned down.

    Lab rule pack configuration is documented and can be re-applied if Security Onion is rebuilt.

## Issue: IDS-12 – Trigger each scenario once and confirm at least one relevant alert per scenario

Summary: 
Execute each defined lab attack scenario and verify that at least one Suricata alert from the lab rule pack fires per scenario.

Work performed

    From Kali or another test host, executed each scenario once using the previously documented commands, for example:

    nmap TCP scan against the lab target.

    SSH brute force/spray against a known-open SSH service (limited to lab accounts).

    HTTP scanner or crafted HTTP request hitting a simple web service in the lab.

    Suspicious DNS queries if included as a scenario.

    Confirmed that packets for each scenario reached the Security Onion sensor using tcpdump/tshark on bond0.

    In SOC, opened the Suricata alerts/events view and filtered by:

    Scenario source IP (e.g., Kali 10.10.10.x).

    Relevant SIDs or rule names for that scenario.

    Verified that at least one Suricata alert fired for each scenario and that the alert matched the correct rule (SID, message, classification).

    Captured screenshots showing one example alert per scenario and stored them in the repo/Wiki.

Acceptance criteria

    Each defined lab scenario produces at least one Suricata alert tied to the expected rule(s).

    Alerts are visible in SOC with correct SID, source/destination IPs, ports, and timestamps.

    Screenshots/log samples of one alert per scenario are stored in the repo/Wiki.

<img width="1915" height="965" alt="M2_port_scan" src="https://github.com/user-attachments/assets/38824d25-ee6c-4693-b11c-1f51d85dae88" />

<img width="1915" height="965" alt="ssh_brutescan" src="https://github.com/user-attachments/assets/9de57222-5a40-460d-aa43-88d168e7f50c" />

<img width="1915" height="965" alt="HTTP_Attack" src="https://github.com/user-attachments/assets/98d14495-4cbd-48fd-8f3e-82dd4ab96b0e" />


## Issue: IDS-13 – Enable Zeek in Security Onion for core protocols (conn, DNS, HTTP, SSL/TLS)

Summary: 
Ensure Zeek is enabled and configured in Security Onion so that core protocol logs (conn.log, dns.log, http.log, ssl/tls.log) are being produced from lab traffic.

Work performed

    In SOC → Configuration → grid/sensor, verified that Zeek is enabled on the monitoring interface (bond0) for the sensor node.

    Confirmed that the Zeek configuration includes the standard logging scripts/policies for:

    Connection logging (conn).

    DNS logging (dns).

    HTTP logging (http).

    SSL/TLS logging (ssl/tls).

    Verified Zeek services were running and healthy via Security Onion’s service status panel or the underlying systemctl/so-* commands.

    Generated a small amount of lab traffic for each protocol (pings, DNS lookups, HTTP/HTTPS requests) to ensure logs would be created.

    Checked the Zeek log directory (or SOC → Hunt) to confirm files/indices for conn, dns, http, and ssl/tls were being updated.

Acceptance criteria

    Zeek is enabled on the monitoring interface in Security Onion.

    conn, dns, http, and ssl/tls Zeek logs are being generated for active lab traffic.

    Sensor/Zeek service status shows no critical errors.

## Issue: IDS-14 – Generate sample HTTP, DNS, and TLS traffic and confirm logs exist for each

Summary: 
Create sample HTTP, DNS, and TLS traffic from the lab host(s) and verify that corresponding Zeek logs (http.log, dns.log, ssl/tls.log) contain entries for that traffic.

Work performed

    From Kali or another test VM on the monitored network:

    Performed DNS lookups using dig/nslookup or normal browser activity.

    Generated HTTP traffic via curl or a web browser to HTTP endpoints.

    Generated HTTPS/TLS traffic by visiting HTTPS sites or using curl with https:// URLs.

    In SOC → Hunt, queried for the lab source IP (e.g., 10.10.10.x) and filtered by:

    log_type = dns to confirm DNS queries/responses were present.

    log_type = http to confirm HTTP requests/responses were present.

    log_type = ssl or tls to confirm TLS handshake/metadata logs were present.

    Cross-checked timestamps and domains/URLs between what was executed from Kali and what appeared in the Zeek logs.

    Captured representative screenshots for each log type (dns/http/ssl) showing the lab IP and traffic details.

Acceptance criteria

    DNS lab activity appears in dns.log (and in SOC → Hunt with log_type = dns).

    HTTP lab activity appears in http.log (and in SOC → Hunt with log_type = http).

    TLS/HTTPS lab activity appears in ssl/tls logs (and in SOC → Hunt with appropriate log_type).

    Screenshots of each log type are stored in the repo/Wiki as evidence.

## Issue: IDS-15 – Create a quick reference doc explaining which Zeek logs to check for common alert types

Summary: 
Produce a short reference document mapping common Suricata alert types or investigation questions to the relevant Zeek logs (conn, dns, http, ssl/tls, etc.).

Work performed

    Reviewed the Suricata lab rule pack and typical alert categories (e.g., port scan, SSH brute force, HTTP attack, DNS anomaly, TLS-related alerts).

    For each alert type, identified which Zeek logs are most useful to pivot into, for example:

    Port scan / unusual connections → conn.log (and possibly weird.log).

    HTTP-based attacks or scans → http.log + conn.log.

    DNS-related alerts → dns.log + conn.log.

    TLS/HTTPS-related alerts → ssl/tls.log + conn.log.

    Drafted a concise “pivot table” style document listing:

    Alert type or example Suricata signature.

    Primary Zeek log(s) to review.

    Key fields to look at (e.g., id.orig_h, id.resp_h, uri, host, query, answer, ssl.server_name).

    Included one mini example for each alert type showing how an analyst would go from a Suricata alert in SOC to Zeek logs in Hunt.

    Saved the quick reference doc in the repo/Wiki and linked it from the IDS documentation section.

Acceptance criteria

    A quick reference document exists mapping common alert types to specific Zeek log types.

    For each alert type, the document lists primary log(s) and key fields to check.

    The document is stored in the repo/Wiki and easily discoverable from the IDS docs.

## Issue: IDS-16 – Draft a validation checklist for IDS M2

Summary: 
Create a practical validation checklist that walks through verifying Suricata alerts and Zeek logs for the lab scenarios end-to-end.

Work performed

    Identified the key validation steps that prove M2 is working, including:

    Running each chosen lab scenario (port scan, brute force, HTTP attack, etc.).

    Confirming a Suricata alert for each scenario.

    Confirming matching Zeek conn/http/dns/ssl entries for the same activity.

    Wrote a step-by-step checklist, for example:

    Step 1: Start Security Onion and Kali; confirm SOC is reachable.

    Step 2: Run Scenario A (port scan) with the documented nmap command.

    Step 3: In SOC, confirm at least one Suricata alert with SID X/Y for Scenario A.

    Step 4: In Hunt, confirm conn/http/dns log entries for the same src/dst IP and time window.

    Step 5: Repeat for Scenarios B, C, etc.

    Included checkbox-style items and spaces where screenshots/logs should be saved or referenced.

    Saved the initial draft as validation_checklist_M2.md (or similar) in the project docs.

Acceptance criteria

    A written validation checklist exists covering all M2 scenarios and logging requirements.

    Checklist includes both Suricata and Zeek validation steps for each scenario.

    File is stored in the repo and ready for a full test run.

## Issue: IDS-17 – Run through the checklist on a fresh day and fix any missing steps or screenshots

Summary: 
Execute the M2 validation checklist from start to finish on a fresh day and refine it based on what actually happens (missing steps, unclear instructions, missing evidence).

Work performed

    Powered on Security Onion and Kali as if starting from scratch and followed the validation checklist line by line.

    Ran each lab scenario exactly as written, verifying Suricata alerts and Zeek logs at each step.

    Noted any places where:

    A command was ambiguous or missing options.

    A screenshot or log sample was referenced but not yet captured.

    Timing or filtering instructions in SOC/Hunt were unclear.

    Updated the checklist to clarify commands (full syntax), add missing steps (e.g., “wait 1–2 minutes for logs to index”), and specify exact SOC filters to use.

    Captured any missing screenshots and saved them to the repo/Wiki, linking them from the checklist where appropriate.

Acceptance criteria

    Checklist has been fully executed at least once from a “fresh day” start.

    All ambiguous or missing instructions identified during the run have been corrected.

    All referenced screenshots/log samples now exist and are linked from the checklist.

## Issue: IDS-18 – Store the checklist in the project repo and link it in the main README

Summary: 
Finalize the validation checklist as an official project artifact by storing it in the repo and linking it prominently from the main README.

Work performed

    Confirmed the latest version of the M2 validation checklist (updated in IDS-17) was saved under a logical docs path (e.g., docs/IDS_M2_validation_checklist.md or Wiki page).

    Added the checklist file to version control (git add/commit) with an appropriate commit message.

    Edited the main project README to include:

    A short description of the IDS M2 validation checklist (what it proves).

    A direct link to the checklist file or Wiki page.

    Verified the link from the README worked in the GitHub web UI and that anyone browsing the repo could easily find and follow the checklist.

Acceptance criteria

    The M2 validation checklist is stored in the repo under version control.

    The main README contains a clear link to the checklist with a brief explanation.

    A new team member could navigate from the README to the checklist and run it without extra guidance.