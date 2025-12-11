## Issue: IDS-19 – Outline the hunt runbook

Summary: 
Create a structured hunt runbook outline with sections for triage, pivoting in Zeek, enrichment, decision-making, and documentation.

Work performed

    Created a dedicated document/page in the repo/Wiki for the Hunt Runbook (e.g., IDS_M2_Runbook+Info).

    Defined a standard flow for every hunt and broke it into clear sections:

    Triage: how to spot interesting alerts/events in SOC and decide what to investigate.

    Pivoting in Zeek: how to move from an alert (IP, port, hostname, SID) into Zeek logs (conn, dns, http, ssl, etc.).

    Enrichment: how to add context (WHOIS, basic threat intel, internal asset info, known-good/known-bad hosts).

    Decision: guidance on deciding if activity is benign, suspicious, or clearly malicious.

    Documentation: what to record (screenshots, timestamps, queries used, final verdict).

    Added a short description under each section explaining its purpose and how it fits into the overall hunt lifecycle.

    Linked the runbook outline from the IDS Wiki/README so it’s easy to find.

Acceptance criteria

    A hunt runbook document exists in the repo/Wiki.

    The runbook includes at least the sections: triage, pivoting in Zeek, enrichment, decision, and documentation.

    Each section contains a short description of what the analyst should do at that stage.

## Issue: IDS-20 – Add at least two example “hunt paths”

Summary: 
Document at least two concrete hunt paths that walk through triage and pivots (e.g., suspicious DNS → Zeek dns.log → conn.log → HTTP log).

Work performed

    Chose at least two realistic investigation starting points based on previous lab activity, such as:

    Hunt Path 1: Suspicious DNS alert → Zeek dns.log → conn.log → http.log.

    Hunt Path 2: Suricata HTTP attack alert → Zeek http.log → conn.log → dns.log (to see related lookups).

    For each hunt path, documented step-by-step actions, including:

    Where to start in SOC (Alerts or Hunt).

    Exact filters or fields to use for triage (e.g., src_ip, dst_ip, signature, time window).

    Which Zeek log types to pivot into and what fields to pivot on (id.orig_h, id.resp_h, uri, host, query, etc.).

    How to interpret what is found (e.g., repeated suspicious domains, strange URIs, unusual connection patterns).

    Included timing/sequence notes such as “start with latest 15 minutes” or “expand time window ±5 minutes around alert.”

    Added each hunt path as a subsection in the runbook with clear headings like “Hunt Path: Suspicious DNS” so they can be reused.

Acceptance criteria

    The runbook contains at least two fully written hunt paths.

    Each hunt path clearly shows a start point (alert/log) and the sequence of Zeek pivots to follow.

    Hunt paths reference specific log types and fields, not just general guidance.

## Issue: IDS-21 – Test the runbook using an old attack capture and record triage time

Summary: 
Validate the hunt runbook by applying it to an older attack capture and measure how long it takes to triage from first alert to final decision.

Work performed

    Selected a previously captured attack scenario (e.g., one of the M2 lab scenarios with Suricata alerts and Zeek logs already present).

    From a “cold start,” opened SOC and followed the runbook exactly:

    Used the triage section to identify the starting alert.

    Followed one of the documented hunt paths to pivot through Zeek logs.

    Used enrichment and decision sections to reach a conclusion (benign/suspicious/malicious).

    Started a timer at the first triage step and stopped it once a confident decision was reached for that scenario.

    Recorded:

    Total triage time.

    Any confusing steps, missing details, or bottlenecks in the runbook.

    Updated the runbook to clarify or streamline steps that slowed down triage (e.g., more precise filters, better ordering of pivots).

    Documented the final measured triage time and notes in the runbook or a small “metrics” subsection.

Acceptance criteria

    The hunt runbook has been executed end-to-end against at least one old attack capture.

    Total triage time from first alert to decision is recorded.

    Any issues found during testing are reflected in an updated version of the runbook.

## Issue: IDS-22 – Review alerts from M2 and identify top 3 noisy rules or frequent false positives

Summary: 
Analyze the Suricata alert data from M2 runs and identify the top three noisy rules or frequent false positives that should be tuned.

Work performed

    Opened SOC and reviewed Suricata alerts over a representative time range that included the M2 lab activity plus normal traffic.

    Used alert views or dashboards to sort/group by:

    Signature (rule) name or SID.

    Alert count per signature.

    Source/destination IP patterns.

    Flagged rules that:

    Fired very frequently on clearly benign lab traffic.

    Did not add useful signal for the scenarios being tested.

    Selected the top three candidate rules for tuning and documented for each:

    SID and rule name/message.

    Typical source/destination IPs involved.

    Why it is considered noisy (e.g., constant hits on known-good host, triggers on routine browsing).

    Added this analysis to the IDS docs (e.g., “Noisy Rules for Tuning” section).

Acceptance criteria

    A list of the top three noisy or frequently false-positive Suricata rules is documented.

    Each noisy rule entry includes SID, name, and a short explanation of why it’s noisy in this lab.

    This list is stored in the repo/Wiki as input for tuning in IDS-23.

## Issue: IDS-23 – Add suppress or threshold options for at least two rules

Summary: 
Apply tuning (suppression or thresholding) to reduce noise from at least two of the identified rules while preserving useful detection.

Work performed

    Chose at least two of the noisy rules from IDS-22 as tuning candidates.

    For each rule, decided on the best tuning approach:

    Suppress: ignore alerts when the rule fires on a known-good host or internal scanner IP.

    Threshold: limit how often alerts can fire over a given time period (e.g., only alert once per N seconds per source/destination).

    Edited the appropriate Suricata/Security Onion tuning configuration (e.g., threshold.config or suppression section) to add:

    Suppress entries for specific benign IPs or networks.

    Threshold entries keyed by SID and optionally src/dst IP to control frequency.

    Ran the Security Onion rule/tuning update process and confirmed Suricata reloaded without errors.

    Documented each tuning change with:

    Original rule SID and name.

    Exact suppress/threshold line added.

    Intended effect (e.g., “no alerts from known lab scanner 10.10.10.X for SID 12345”).

Acceptance criteria

    At least two noisy rules have concrete tuning applied (suppress and/or threshold).

    Suricata successfully reloads with the new tuning configuration and no syntax errors.

    Tuning entries (and their rationale) are clearly documented in the repo/Wiki.

## Issue: IDS-24 – Re-run traffic and compare metrics before vs. after tuning

Summary: 
Re-run representative lab traffic and compare alert volume and perceived noise before vs. after Suricata tuning to show measurable improvement.

Work performed

    Re-ran one or more of the M2 lab scenarios and some normal browsing/usage in the lab after applying tuning from IDS-23.

    Collected alert metrics for a comparable time window before tuning (from earlier M2 runs), including:

    Total Suricata alert count.

    Alert count per tuned SID.

    Collected the same metrics after tuning over a similar time frame and traffic pattern.

    Compared before/after metrics to show:

    Reduced total alert volume from tuned rules.

    Fewer obvious false-positive alerts in SOC (subjective “noise” reduction).

    Noted if detection for truly suspicious activity still occurred (ensuring tuning didn’t blind the sensor).

    Summarized results in a short “tuning impact” write-up or table (e.g., “SID 12345: 200 alerts → 15 alerts; all remaining correspond to real scans”).

Acceptance criteria

    Alert metrics from before and after tuning are documented and comparable.

    Tuned rules generate fewer noisy alerts while still detecting relevant scenarios.

    A brief summary of tuning impact (numbers plus subjective noise reduction) is stored in the repo/Wiki.