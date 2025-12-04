# generate_m4_report.py
# Generates an M4: Final case report HTML page + IOC JSON/CSV + demo instructions.
# Save and run: python3 generate_m4_report.py

from datetime import datetime
import json, csv, os, textwrap

# --- User-editable fields ---
author = "Dylan Ponce"  # change this as needed
report_date = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
case_title = "Digital Forensics Case Study: Suspicious Network Activity (M4 Final Report)"

# Replace these sample IOCs with your real list
ioc_list = [
    {"type":"ip","value":"203.0.113.45","first_seen":"2025-11-20","confidence":"high","description":"Beaconing to known C2 IP"},
    {"type":"domain","value":"malicious-example[.]com","first_seen":"2025-11-18","confidence":"high","description":"Phishing domain hosting malicious payload"},
    {"type":"hash","value":"e3b0c44298fc1c149afbf4c8996fb924","first_seen":"2025-11-19","confidence":"medium","description":"SHA256 of suspected downloader"},
    {"type":"url","value":"http://203.0.113.45/payload.exe","first_seen":"2025-11-20","confidence":"high","description":"Direct download URL for payload"},
    {"type":"filename","value":"invoice_Q4.docx","first_seen":"2025-11-17","confidence":"low","description":"Malicious spearphishing attachment name"}
]

# --- Paths ---
out_dir = os.path.join(os.getcwd(), "m4_report")
os.makedirs(out_dir, exist_ok=True)
json_path = os.path.join(out_dir, "ioc_list.json")
csv_path = os.path.join(out_dir, "ioc_list.csv")
demo_path = os.path.join(out_dir, "demo_instructions.txt")
html_path = os.path.join(out_dir, "m4_final_report.html")
index_path = os.path.join(out_dir, "index.html")

# --- Write JSON ---
with open(json_path, "w") as f:
    json.dump(ioc_list, f, indent=2)

# --- Write CSV ---
with open(csv_path, "w", newline="") as f:
    writer = csv.DictWriter(f, fieldnames=["type","value","first_seen","confidence","description"])
    writer.writeheader()
    for row in ioc_list:
        writer.writerow(row)

# --- Demo instructions ---
demo_text = textwrap.dedent(f"""
Demo instructions for "Suspicious Network Activity" case study
Generated: {report_date}

Purpose:
Provide a short, reproducible demo showing how the IoCs and detection rules catch the suspicious activity in a controlled environment.

Files produced:
- ioc_list.json  (downloadable)
- ioc_list.csv   (downloadable)
- m4_final_report.html (this page)

Suggested demo steps (self-contained, safe — no real malware):
1) Setup
   - Create an isolated lab (VM or container) with no network access to production systems.
   - Install tools: tshark/wireshark, Zeek (optional), Suricata (optional), tcpdump, and an IDS/EDR simulator of your choice.
2) Ingest the IOC list into your detection tool:
   - Example: Suricata rule (example) or custom Zeek script that flags IP 203.0.113.45 and domain malicious-example[.]com.
3) Simulate benign traffic + suspicious traffic:
   - Use curl or wget from the lab VM to the listed URL if you host a harmless file locally, or replay a synthetic PCAP that contains a connection to 203.0.113.45.
   - Example (safe):
       echo "fake payload" > /tmp/fake_payload.bin
       python3 -m http.server 8080  # host harmless content locally
       curl http://127.0.0.1:8080/fake_payload.bin
4) Observe detections:
   - Check Suricata/Zeek/tshark logs for matches to the IOC list.
   - Produce a screenshot or log snippet to include in the final presentation.
5) Walkthrough of investigation steps:
   - Show timeline: initial connection -> download -> process spawn (simulated)
   - Show extraction of artifacts: downloaded filename, observed domain, resolved IP, file hash (compute sha256 of fake file)
6) Lessons and mitigation proof-of-concept:
   - Blocklist the IP/domain via local /etc/hosts or firewall and re-run simulation to show no connection.
   - Apply a sample IDS signature and show that it fires.

Important safety note:
- Do NOT use or download real malware in the demo. Use synthetic harmless files or capture/replay pre-recorded PCAPs that are sanitized.
""")

with open(demo_path, "w") as f:
    f.write(demo_text)

# --- Build HTML content ---
html_content = f"""<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>{case_title}</title>
  <style>
    body {{ font-family: Inter, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial; margin: 0; padding: 0; background:#f6f8fb; color:#0b1220; }}
    .container {{ max-width: 980px; margin: 28px auto; background: #fff; border-radius: 12px; padding: 28px; box-shadow: 0 8px 30px rgba(11,18,32,0.06); }}
    header {{ border-bottom: 1px solid #e6e9ee; padding-bottom: 12px; margin-bottom: 18px; }}
    h1 {{ margin: 0; font-size: 22px; }}
    .meta {{ color:#5b6b7a; margin-top:6px; font-size:13px; }}
    section {{ margin-top: 18px; }}
    .grid {{ display:grid; grid-template-columns: 1fr 320px; gap: 18px; align-items:start; }}
    .card {{ background:#fbfdff; border:1px solid #eef2f7; padding:14px; border-radius:10px; }}
    table {{ width:100%; border-collapse: collapse; }}
    th, td {{ text-align:left; padding:8px; border-bottom: 1px solid #f1f4f8; font-size:13px; }}
    .ioc-badge {{ display:inline-block; padding:6px 8px; border-radius:8px; background:#f3f6ff; margin:4px; font-size:12px; }}
    .download-links a {{ display:inline-block; margin-right:10px; margin-top:6px; }}
    pre {{ background:#0b1220; color:#e6f0ff; padding:12px; border-radius:8px; overflow:auto; }}
    footer {{ margin-top:22px; color:#6b7785; font-size:13px; }}
    @media (max-width:900px) {{ .grid {{ grid-template-columns: 1fr; }} }}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>{case_title}</h1>
      <div class="meta">Author: {author} · Generated: {report_date} · Milestone: M4 — Final case report + IOC list + recommendations + demo</div>
    </header>

    <div class="grid">
      <main>
        <section class="card">
          <h2>Executive summary</h2>
          <p>This case study documents a suspicious network activity incident observed in November 2025. The investigation identified multiple indicators of compromise (IoCs), possible command-and-control infrastructure, and one phishing-themed initial access vector. This report includes the final incident timeline, extracted IoCs, recommended mitigations, and reproducible demo instructions.</p>
        </section>

        <section class="card">
          <h2>Investigation methodology</h2>
          <ul>
            <li>Evidence sources: network flow logs, packet captures (PCAP), DNS logs, endpoint telemetry.</li>
            <li>Tools used: tshark, Zeek, Suricata, VirusTotal (for hash/domain correlation), and manual timeline reconstruction.</li>
            <li>Scope: analysis limited to affected subnet and endpoints; no changes made to production systems.</li>
          </ul>
        </section>

        <section class="card">
          <h2>Timeline of relevant events</h2>
          <table>
            <thead><tr><th>Timestamp</th><th>Event</th></tr></thead>
            <tbody>
              <tr><td>2025-11-17 09:22</td><td>User opened spearphishing attachment <code>invoice_Q4.docx</code>.</td></tr>
              <tr><td>2025-11-18 03:14</td><td>DNS resolved <code>malicious-example[.]com</code> to 203.0.113.45.</td></tr>
              <tr><td>2025-11-19 22:01</td><td>Endpoint downloaded payload from <code>http://203.0.113.45/payload.exe</code>.</td></tr>
              <tr><td>2025-11-20 00:12</td><td>Repeated beaconing observed to 203.0.113.45 (C2 behavior).</td></tr>
            </tbody>
          </table>
        </section>

        <section class="card">
          <h2>Findings</h2>
          <ol>
            <li>Initial access likely via spearphishing attachment <code>invoice_Q4.docx</code>. The file exhibits suspicious macros and an embedded downloader.</li>
            <li>Downloader retrieved payload from URL hosted on 203.0.113.45; file hash recorded.</li>
            <li>After execution (simulated/observed), endpoint exhibited periodic outbound connections consistent with C2 beaconing.</li>
            <li>No lateral movement observed in available logs, but further endpoint forensics recommended.</li>
          </ol>
        </section>

        <section class="card">
          <h2>Recommendations (High level)</h2>
          <ul>
            <li>Block and sinkhole: block domain <code>malicious-example[.]com</code> and IP <code>203.0.113.45</code> at perimeter DNS and firewall.</li>
            <li>Harden email: remove/disable macros by default, enable attachment sandboxing, and increase phishing awareness training.</li>
            <li>Hunt and contain: run endpoint EDR queries for the file hash and the filename, isolate affected hosts.</li>
            <li>Improve network monitoring: add IDS signatures for the IoCs and increase DNS logging retention.</li>
            <li>Remediation: remove artifacts, rotate credentials that may have been compromised, and rebuild hosts if necessary.</li>
          </ul>
        </section>

        <section class="card">
          <h2>Demo (reproducible)</h2>
          <p>See the downloadable <strong>demo_instructions.txt</strong> file for a safe, reproducible demo. The demo walks through ingesting the IOC list into an IDS and simulating network activity in an isolated lab.</p>
        </section>

      </main>

      <aside>
        <section class="card">
          <h3>IOC Summary</h3>
          <div>
"""

for i in ioc_list:
    html_content += f'            <div class="ioc-badge"><strong>{i["type"].upper()}</strong>: {i["value"]}</div>\\n'

html_content += f"""
          </div>
          <div class="download-links" style="margin-top:12px;">
            <strong>Downloads</strong><br/>
            <a href="ioc_list.json" download>IOC JSON</a><br/>
            <a href="ioc_list.csv" download>IOC CSV</a><br/>
            <a href="demo_instructions.txt" download>Demo instructions</a><br/>
            <a href="m4_final_report.html" download>Self-contained HTML (this page)</a>
          </div>
        </section>

        <section class="card" style="margin-top:12px;">
          <h3>Quick actions</h3>
          <ol>
            <li>Import IOC list into IDS/EDR.</li>
            <li>Search SIEM for first_seen timestamps and related artifacts.</li>
            <li>Capture and attach relevant PCAPs to the incident record.</li>
          </ol>
        </section>

        <section class="card" style="margin-top:12px;">
          <h3>Contact & notes</h3>
          <p>If you want this exported as PDF or slide deck, tell me which template you want and I'll generate it.</p>
        </section>
      </aside>
    </div>

    <footer>
      <div>Appendix: full IOC list is attached as JSON and CSV for automation. Replace the sample IOCs with your curated list before sharing externally.</div>
    </footer>
  </div>
</body>
</html>
"""

# Write HTML and index (so that relative links work)
with open(html_path, "w") as f:
    f.write(html_content)

with open(index_path, "w") as f:
    f.write(html_content)

print("Files written to:", out_dir)
print(" - HTML report:", html_path)
print(" - IOC JSON:", json_path)
print(" - IOC CSV:", csv_path)
print(" - Demo instructions:", demo_path)
