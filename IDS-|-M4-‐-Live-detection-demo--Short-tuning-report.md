## Issue: IDS-25 – Design attack scenario plan for showcase (no live traffic)

Summary: 
Originally, this issue required designing a short attack script for a live demo. Because live traffic cannot be sent through Security Onion on the presentation network, the scope was changed to designing a conceptual attack plan that ties together the existing captures, alerts, and logs used in the showcase.

Work performed

    Documented the constraint: presentation will be on a Wi-Fi network where mirroring/tapping lab traffic into Security Onion is not possible.

    Re-scoped the issue from “run live script” to “design a clear attack narrative” that can be shown via existing captures and screenshots.

    Selected one primary scenario for the showcase (e.g., port scan + simple web probe against a lab host) that:

    Matches the Suricata rule pack and Zeek logs built in M2/M3.

    Already has alerts and logs captured from earlier lab runs.

    Wrote a short attack plan describing:

    Tools and commands used previously (nmap, curl/Nikto, etc.).

    Expected Suricata alert(s) and corresponding Zeek logs.

    Stored this plan in the repo/Wiki as the “demo scenario description” to accompany the slides.

Acceptance criteria

    Constraints of “no live traffic during presentation” are clearly documented.

    At least one attack scenario is fully described (tools, commands, expected alerts/logs).

    Scenario description is stored in the repo/Wiki and referenced by the showcase materials.


<img width="1913" height="861" alt="hunt-initial-logs" src="https://github.com/user-attachments/assets/3e95630c-7f11-48d7-a6c1-c385a1af71c6" />


## Issue: IDS-26 – Rehearse showcase flow using captured data and runbook

Summary: 
Original intent was to rehearse a live demo (run attack, show alert, pivot in Zeek). With no live traffic allowed, this issue covers rehearsing the showcase flow using saved alerts, Zeek logs, and the hunt runbook.

Work performed

    Defined a presentation flow that mirrors the runbook steps without sending new traffic:

    Start from Suricata alerts (screenshots/logs) for the chosen scenario.

    Pivot into Zeek conn/dns/http/ssl views using saved Hunt screenshots.

    Show how the runbook leads to a decision and documentation.

    Gathered and ordered the necessary artifacts:

    Suricata alert screenshots for the demo scenario.

    Zeek Hunt screenshots (conn, dns, http, ssl) for the same IPs/time.

    Excerpts from the runbook and tuning summary.

    Did at least one full verbal walkthrough:

    Practiced explaining the scenario, the alert, the Zeek pivots, and the conclusion.

    Timed the walkthrough to make sure it fits in the allotted showcase time.

    Adjusted the narrative where things felt confusing or too detailed, emphasizing clarity over raw technical depth.

Acceptance criteria

    A clear, step-by-step showcase flow exists that walks from “attack scenario” → “alert” → “Zeek pivots” → “conclusion.”

    All screenshots and artifacts needed for the walkthrough are prepared and in the correct order.

    The presenter can complete the walkthrough comfortably within the allotted time.

## Issue: IDS-27 – Create demo slides (architecture, rule pack, tuning summary, screenshots)

Summary: 
Build a compact slide deck that visually explains the IDS lab architecture, Suricata rule pack, tuning results, and example alerts/logs used in the showcase.

Work performed

    Created a slide deck (PowerPoint/Google Slides) with the following structure:

    Slide 1 – Overview & architecture: high-level diagram of Kali → monitored network → Security Onion (Suricata + Zeek + SOC).

    Slide 2 – Rule pack & scenarios: list of key Suricata rules in the “lab rule pack” and the attack scenarios they cover.

    Slide 3 – Tuning summary: before/after metrics on noisy rules, plus a short explanation of suppress/threshold changes.

    Slide 4 – Example detection path: Suricata alert screenshot and Zeek Hunt screenshots (conn/dns/http) showing the same activity.

    Slide 5 – Runbook & next steps: brief mention of the hunt runbook and future work ideas.

    Ensured screenshots were readable (cropped, zoomed where needed) and captioned with short explanations.

    Verified that slide order matches the planned showcase narrative from IDS-26.

    Saved the final deck in the repo (or a linked folder) and referenced it from the README/Wiki.

Acceptance criteria

    Slide deck contains 3–5 focused slides covering architecture, rule pack, tuning summary, and example detection.

    Slides use actual lab artifacts (real alert/log screenshots) rather than placeholders.

    Deck is stored in the project repo or a clearly linked location.

## Issue: IDS-28 – Collect final metrics (alerts per day, top rules, example true/false positives)

Summary: 
Gather final detection and tuning metrics from Security Onion to show how the IDS behaves after configuration and tuning (alert volume, top rules, and examples of true vs. false positives).

Work performed

    Chose a representative time window after M2/M3 tuning (e.g., last N days of lab activity).

    Collected alert statistics from SOC for that period, including:

    Total alerts per day.

    Top Suricata signatures by count (top 5–10).

    Breakdown of tuned SIDs vs. untuned SIDs.

    For at least a few high-volume rules, manually reviewed sample alerts to classify:

    Example “true positive” (real scan/attack traffic in the lab).

    Example “false positive” or low-value alert (benign lab behavior).

    Summarized metrics in a small table or bullet list, such as:

    “Average X alerts/day; after tuning, noisy rule SID 12345 dropped from 200/day to 20/day.”

    “Top rules now mostly correspond to lab scenarios instead of background noise.”

    Collected any supporting screenshots (top signatures view, alerts over time) for use in the slides and report.

Acceptance criteria

    Final metrics include alerts per day and a list of top Suricata signatures for the chosen window.

    At least one example true positive and one example false positive are documented.

    Metrics are stored in the repo/Wiki and referenced by the tuning report and slides.

<img width="1460" height="720" alt="Alerts from Malicious PCAP" src="https://github.com/user-attachments/assets/463b9acc-d621-424e-97d9-249a18b0dff3" />


## Issue: IDS-29 – Write 2–3 page tuning summary (what was adjusted, why, and what changed)

Summary: 
Produce a 2–3 page written report that explains the tuning work: which rules were changed, the reasoning behind each change, and the impact on metrics and analyst workload.

Work performed

    Outlined the report with the following sections:

    Introduction: brief recap of the IDS lab goals and the need for tuning.

    Baseline: description of initial alert noise (from M2) and top noisy rules.

    Tuning actions: detailed description of each change (suppression, thresholding, rule enabling/disabling) and why it was made.

    Results: comparison of metrics before vs. after tuning (alerts/day, top rules, noise reduction).

    Analyst impact: subjective improvement in triage (fewer junk alerts, clearer signal).

    Wrote 2–3 pages of content (equivalent in the Wiki or a PDF/Markdown doc) using data and screenshots from IDS-22 to IDS-24 and IDS-28.

    Included references to concrete SIDs, example alerts, and Zeek pivots to show that detection quality remained intact.

    Reviewed the report for clarity and ensured it can stand alone as a tuning case study for the project.

    Saved the tuning summary as a version-controlled file in the repo (e.g., docs/IDS_tuning_summary_M4.md or a PDF).

Acceptance criteria

    A 2–3 page tuning summary document exists and is stored in the repo.

    Report clearly lists which rules were adjusted, the rationale, and the before/after metrics.

    Document explains both quantitative (metrics) and qualitative (analyst experience) impact of tuning.