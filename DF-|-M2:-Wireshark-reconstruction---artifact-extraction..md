## DF | Issue 10 – Open PCAP in Wireshark and Identify Top Talkers & Key Protocols
Summary

Analyze the provided PCAP file in Wireshark to determine which hosts are generating the most traffic and which protocols dominate the capture. Establish a baseline understanding of network behavior before deep forensic analysis.

Work Performed

    Loaded the assigned PCAP file in Wireshark.

    Used Statistics → Endpoints and Statistics → Conversations to identify top talkers by IP address.

    Used Statistics → Protocol Hierarchy to determine the most active protocols (eg, HTTP, DNS, SMB, TLS).

    Noticed unusual traffic patterns such as large data transfers, repeated requests, or uncommon protocols.

    Documented all findings in the repo/Wiki with supporting tables or summaries.

Acceptance Criteria

    PCAP is successfully opened and analyzed in Wireshark.

    Top talkers are clearly identified and documented.

    Major protocols are enumerated and described.

    Observations provide useful context for identifying suspicious activity in later tasks.

## DF | Issue 11 – Use “Follow TCP Stream” to Reconstruct 2–3 Conversations
Summary

Identify significant TCP-based communications from the PCAP and reconstruct full sessions using Wireshark's Follow TCP Stream feature to understand intent, commands, or payloads exchanged between hosts.

Work Performed

    Reviewed TCP conversations via Statistics → Conversations → TCP .

    Selected at least two or three interesting or suspicious streams based on volume, endpoints, ports, or protocol behavior.

    Used Follow TCP Stream to reconstruct the readable conversation content.

    Recorded stream details (source/destination, ports, timestamps, behavior).

    Documented reconstructed conversations in the repo/Wiki.

Acceptance Criteria

    At least two reconstructed TCP streams are captured and summarized.

    Reconstructed data clearly displays communication direction and content.

    Each stream includes context on why it was chosen (eg, suspicious port, large transfer).

    Findings support upcoming deeper analysis and event timeline construction.

## DF | Issue 12 – Capture Annotated Screenshots or Notes for Each Reconstructed Session
Summary

Produces annotated screenshots or detailed notes for every reconstructed TCP session to support reporting, presentations, and evidence documentation.

Work Performed

    Captured screenshots of the Follow TCP Stream windows for each selected session.

    Added text annotations explaining what is visible (eg, commands issued, credentials, exfiltrated data).

    Redacted sensitive data when necessary while retaining investigative clarity.

    Stored screenshots in /Analysis/Screenshotsor an equivalent folder.

    Linked screenshots in the Wiki with accompanying explanations.

Acceptance Criteria

    Each reconstructed session has an accompanying screenshot or detailed note.

    Annotations clearly highlight relevant artifacts within the stream.

    Screenshots are stored in an organized location with consistent filenames.

    Notes/screenshots are suitable for use in a final forensic report or class presentation.

## DF | Issue 16 – Note Key Timestamps for Suspicious Events
Summary

Identify and document critical timestamps associated with suspicious behavior found within the PCAP or logs to prepare for timeline generation.

Work Performed

    Reviewed PCAP traffic for anomalies (eg, failed logins, beaconing, file transfers, command execution).

    Noted timestamps from packet details and Wireshark's expert information.

    Cross-referenced timestamps with any available host-based logs (if provided).

    Logged timestamps in a standardized format (UTC preferred) for consistency.

    Compiled a timestamp list in the Wiki to support timeline and reporting tasks.

Acceptance Criteria

    A list of suspicious or notable timestamps is created and documented.

    Each timestamp has a short explanation of the associated activity.

    Timestamps are formatted and recorded consistently.

    Collected timestamps directly support timeline construction and event interpretation.

## DF | Issue 18 – Highlight Three “Anchor Events” in the Timeline for Presentation Reference
Summary

Select three major events from the investigation timeline that serve as “anchor points” — pivotal moments that explain the attacker's actions, progression, or impact. These anchor events will be critical for the final presentation.

Work Performed

    Reviewed all timestamps and reconstructed sessions identified earlier.

    Selected three significant events (eg, initial compromise, privilege escalation, lateral movement, data exfiltration).

    Verified accuracy and supporting evidence for each anchor event.

    Write clear descriptions explaining why each event is significant.

    Added anchor events to the project timeline section of the Wiki.

Acceptance Criteria

    Three major anchor events are clearly selected and documented.

    Each anchor event includes:

    Timestamp

    Evidence source

    Description of activity

    Explanation of relevance

    Anchor events integrate logically into the overall timeline.

    Events are presentation-ready for storytelling and analysis.