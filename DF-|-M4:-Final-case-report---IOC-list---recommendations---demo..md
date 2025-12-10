## DF | User Story 9 – Final Report
Summary

Produces a complete forensic report summarizing the investigation, evidence analysis, findings, timeline, and conclusions. This report will serve as the final deliverable for the case and must be polished, defensible, and presentation-ready.

Work Performed

    Reviewed all findings from Milestone 1 and Milestone 2.

    Compiled all evidence summaries, reconstructed sessions, timelines, and analytical conclusions.

    Ensured each section was supported by documented evidence and screenshots.

    Drafted narrative sections explaining what happened, how it happened, and the impact.

    Prepare the report for submission according to course or project requirements.

Acceptance Criteria

    A complete final report exists and includes findings, timeline, analysis, and conclusions.

    Report is internally consistent and supported by evidence.

    Document is clearly organized, readable, and suitable for presentation.

    Stored in the repo/Wiki at a documented path.

## DF | Issue 25 – Draft the Report Structure
Summary

Create the full outline of the final forensic report, defining section headers and document organization before writing detailed content.

Work Performed

    Reviewed common forensic reporting templates and standards.

    Defined major sections (eg, Executive Summary, Scope, Methodology, Evidence, Timeline, Findings, Conclusion, IOCs, Recommendations).

    Created a structured document template with all major headers and placeholders.

    Stored the outline in /Reportsand linked it in the Wiki.

Acceptance Criteria

    Report skeleton/outline is complete and documented.

    All major sections relevant to the investigation are included.

    Outline is clear and ready for detailed content to be filled in.

    Stored in the repo with a consistent filename (eg, final_report_draft.md).

## DF | Issue 26 – Fill in the Findings and Timeline Sections Using Evidence from Milestone 2
Summary

Populate the “Findings” and “Timeline” sections of the forensic report using reconstructed sessions, timestamps, and suspicious activity identified during Milestone 2.

Work Performed

    Reviewed notes, screenshots, and logs from Milestone 2 work.

    Added clear descriptions of each significant event, including context and supporting evidence.

    Generated a chronological timeline of attacker activity, using standardized timestamps.

    Summarized conclusions drawn from PCAP analysis, log data, and user activity.

    Integrated these written findings into the report template.

Acceptance Criteria

    Findings section contains detailed, evidence-supported observations.

    Timeline section includes accurate timestamps and event descriptions.

    All entries reference specific evidence sources (PCAP, logs, screenshots).

    Sections are well-written and ready for final review.

## DF | Issue 27 – Review and Tighten Report for Clarity
Summary

Perform a comprehensive quality review of the drafted forensic report to ensure clarity, accuracy, readability, and professional tone.

Work Performed

    Reviewed entire report for grammar, clarity, and flow.

    Ensured all claims are supported by screenshots, logs, or PCAP evidence.

    Streamlined wording, removed redundant statements, and clarified ambiguous points.

    Ensured formatting consistency (headings, tables, spacing, figure labels).

    Incorporated feedback from peers or instructors (if applicable).

Acceptance Criteria

    Report is polished, professional, and free of major grammatical or structural issues.

    All technical details are accurate and properly cited/referenced.

    Narrative flows logically and is easy to follow.

    Document is ready for final submission or presentation.

## DF | User Story 10 – IOC List + Recommendations + Demo
Summary

Compile all Indicators of Compromise (IOCs) identified during the investigation and convert them into actionable recommendations. Prepare a demonstration or walkthrough to explain findings.

Work Performed

    Aggregated artifacts from all analysis phases (IPs, domains, file hashes, paths, user activity indicators).

    Developed security recommendations based on observed attack techniques.

    Prepare a demonstration script or outline for presenting the IOC list and recommended mitigations.

    Ensured outputs align with final report findings.

Acceptance Criteria

    IOC list, recommendations, and demo outline are complete and documented.

    Items are accurate, relevant, and directly derived from evidence.

    Materials are ready to be inserted into the final report and presentation.

## DF | Issue 28 – Compile an IOC List
Summary

Identify and document all Indicators of Compromise observed across logs, PCAPs, reconstructed TCP streams, suspicious events, and host artifacts.

Work Performed

    Reviewed all investigation notes and extracted relevant IOCs (IPs, domains, URLs, hashes, filenames, registry paths, etc.).

    Verified each IOC against evidence to ensure accuracy.

    Standardized entries using common IOC formats (STIX-like or simple tables).

    Added IOC list to a dedicated section in the report and Wiki.

Acceptance Criteria

    IOC list is complete, accurate, and formatted consistently.

    Each IOC links back to the evidence source where it was observed.

    IOC list is ready for inclusion in final report and presentation.

## DF | Issue 29 – Write Practical Recommendations
Summary

Provide actionable remediation and prevention recommendations based on the attacker's behavior, IOCs, and weaknesses identified during analysis.

Work Performed

    Mapped identified attacker behavior to MITER ATT&CK techniques (when applicable).

    Drafted recommendations (eg, firewall rules, patching, password policies, segmentation, monitoring improvements).

    Ensured each recommendation directly ties back to observed weaknesses or indicators.

    Added the recommendations to the report and Wiki.

Acceptance Criteria

    Recommendations are specific, actionable, and prioritized.

    Each recommendation addresses a weakness or IOC identified in the investigation.

    Section is ready for final report integration and presentation use.