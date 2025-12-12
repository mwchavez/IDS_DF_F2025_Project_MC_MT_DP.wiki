## DF | Issue 1 – Read the Case Brief and List Primary Investigative Questions
Summary

Review the case brief provided by the instructor to understand the incident background, entities involved, potential crimes, and relevant digital evidence. Identify the core investigative questions that will guide the forensic process and shape the scope of subsequent tasks.

Work Performed

    Read the full case brief and noted key events, timeline details, and suspected activities.

    Extracted relevant people, systems, and data sources mentioned in the case.

    Identified uncertainties or gaps that require further inquiry.

    Developed a list of primary investigative questions needed to perform effective analysis (eg, “What systems were accessed?”, “What data was exfiltrated?”, “What malware or tools were used?”).

    Documented the questions in the repo/Wiki for reference throughout the investigation.

Acceptance Criteria

    A clearly documented list of investigative questions is created and accessible in the repo/Wiki.

    Questions reflect the critical forensic objectives for the case.

    Questions align with the information provided in the case brief and support building the investigation scope.

## DF | Issue 2 – Identify All Provided Evidence Sources / Mark Which Are In Scope
Summary

Catalog all evidence sources provided for the forensic case (disk images, memory dumps, logs, PCAPs, documents, etc.) and determine which sources are relevant (in scope) for the investigation.

Work Performed

    Reviewed all files provided in the evidence package.

    Categorized each piece of evidence by type (eg, E01 disk image, .pcap capture, Windows event logs).

    Evaluated relevance based on the case brief and investigative questions.

    Marked each source as in scope or out of scope .

    Documented the evidence inventory in the repo/Wiki for traceability.

Acceptance Criteria

    A complete evidence inventory is documented.

    Each evidence source is labeled with type, filename, and scope status.

    All scope decisions align logically with the case requirements and investigative goals.

## DF | Issue 3 – Draft a Scope Statement
Summary

Develop a formal scope statement that defines what the investigation will cover, what evidence will be examined, and what questions will be answered. This provides statement structure and prevents overreach during forensic analysis.

Work Performed

    Reviewed investigative questions and evidence-in-scope list.

    Identified boundaries and constraints (eg, systems not included, timeframe limitations, analysis depth).

    Drafted a clear scope statement that outlines objectives, deliverables, responsibilities, and assumptions.

    Ensured the statement aligns with standard digital forensics methodology.

    Published the scope statement in the repo/Wiki.

Acceptance Criteria

    A finalized scope statement is documented and clearly defines investigation boundaries.

    Statement aligns with evidence availability, case brief, and investigative questions.

    Provides sufficient clarity for all team members to follow.

## DF | Issue 4 – Create a Chain-of-Custody Template
Summary

Create a reusable chain-of-custody (CoC) form to document the handling, transfer, and storage of all forensic evidence throughout the investigation.
Template used below:
<img width="1224" height="645" alt="COC" src="https://github.com/user-attachments/assets/297f41a2-9ce1-4eee-8f98-4162b3291927" />

Work Performed

    Reviewed standard digital forensic CoC requirements.

    Designed a template including fields such as evidence ID, description, acquisition details, handler information, transfer timestamps, and storage location.

    Ensured the template supports both physical and digital evidence.

    Formatted the template into a clean Markdown or PDF for repo/Wiki use.

Acceptance Criteria

    A complete chain-of-custody template is created and stored in the repo/Wiki.

    Template includes all necessary documentation fields for legal and procedural compliance.

    Format is clear, readable, and ready for immediate use in the investigation.

## DF | Issue 5 – Organize the Documents and Put Them in an Organized Manner
Summary

Create an organized and navigable structure for all case documentation, evidence notes, processed outputs, and templates to ensure the project remains clear and accessible.

Work Performed

    Reviewed all existing case files, documentation, and outputs.

    Created a folder structure appropriate for digital forensics work (eg, /Evidence, /Analysis, /Reports, /Templates).

    Renamed inconsistent files and applied standard naming conventions.

    Updated the Wiki to reflect location/path of important documents.

    Ensured sensitive evidence is stored separately or with appropriate designation.

Acceptance Criteria

    All project documents are organized in a consistent folder structure.

    Files are named appropriately and are easy to locate.

    Wiki or README includes a file-structure overview.

    No duplicate or misplaced documentation remains.

## DF | Issue 6 – Find the Malware Packet We Want to Use
Summary

Identify and confirm the correct malware-related packet capture (PCAP) or evidence file required for the forensic portion of the case involving network traffic or malicious activity.

Work Performed

    Reviewed all network-related evidence provided (PCAP files, IDS alerts, captured logs).

    Matched filenames and timestamps to events described in the case brief.

    Verified which PCAP contains the relevant malware traffic.

    Recorded file hash and metadata for evidence integrity.

    Documented the selected malware packet source in the repo/Wiki.

Acceptance Criteria

    Correct malware PCAP or data source is identified and validated.

    All relevant metadata (size, hash, timestamp) is documented.

    The chosen file aligns with the forensic objectives and case timeline.

## DF | Issue 7 – Gather Proper Documentation Regarding Incident Scope
Summary

Collect all documentation required to support the stated incident scope, including policies, timelines, evidence references, system descriptions, and investigative objectives.

Work Performed

    Reviewed the scope statement and identified necessary supporting documentation.

    Gathered references such as incident reports, timelines, system inventories, network maps, and logs.

    Ensured documentation aligns with and supports the scope of the investigation.

    Organized documents into the proper repository structure.

    Updated Wiki pages and linked all relevant files.

Acceptance Criteria

    All documentation relevant to the investigation scope is gathered and stored.

    Documentation is traceable and supports the scope statement.

    No missing materials that would prevent analysts from proceeding to analysis.