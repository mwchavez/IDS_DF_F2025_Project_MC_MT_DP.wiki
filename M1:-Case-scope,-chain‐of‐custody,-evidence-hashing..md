# Retry: create the script and run a demo again.
from pathlib import Path
import hashlib, json, datetime, getpass, os, argparse, uuid
from pprint import pprint

SCRIPT_PATH = Path("/mnt/data/m1_case_tool.py")

script_code = r'''"""
M1 Forensics Toolkit
Features:
- Create a case (metadata & scope)
- Ingest evidence files (compute SHA-256, store metadata)
- Record chain-of-custody (CoC) entries with timestamps and actor, action, location
- Export case bundle to JSON for archival
Usage (programmatic or CLI):
    python m1_case_tool.py init --case-id CASE123 --owner "Acme IR Team" --scope "Phishing->DoS incident"
    python m1_case_tool.py ingest --case-id CASE123 --file /path/to/evidence.bin --collector "Alice"
    python m1_case_tool.py coc --case-id CASE123 --evidence-id <evidence-id> --actor "Bob" --action "transferred to lab" --location "Forensics Lab 1"
    python m1_case_tool.py export --case-id CASE123 --out /path/to/export.json
This is intentionally self-contained and simple for teaching and small projects.
"""

import json, hashlib, datetime, getpass, uuid, os
from pathlib import Path

DATA_DIR = Path(os.environ.get("M1_FORensics_DATA", "/mnt/data/m1_forensics_data"))
DATA_DIR.mkdir(parents=True, exist_ok=True)

def timestamp():
    return datetime.datetime.utcnow().strftime("%Y-%m-%dT%H:%M:%SZ")

def sha256_of_file(path, chunk_size=65536):
    h = hashlib.sha256()
    with open(path, "rb") as f:
        while True:
            chunk = f.read(chunk_size)
            if not chunk:
                break
            h.update(chunk)
    return h.hexdigest()

class Evidence:
    def __init__(self, filepath, collector=None, note=None):
        self.filepath = str(Path(filepath).resolve())
        self.filename = Path(self.filepath).name
        self.size = Path(self.filepath).stat().st_size if Path(self.filepath).exists() else None
        self.hash_sha256 = sha256_of_file(self.filepath) if Path(self.filepath).exists() else None
        self.ingested_at = timestamp()
        self.collector = collector or getpass.getuser()
        self.note = note or ""
        self.id = str(uuid.uuid4())
        self.coc = []  # chain of custody entries for this evidence

    def to_dict(self):
        return {
            "id": self.id,
            "filename": self.filename,
            "filepath": self.filepath,
            "size": self.size,
            "sha256": self.hash_sha256,
            "ingested_at": self.ingested_at,
            "collector": self.collector,
            "note": self.note,
            "chain_of_custody": self.coc
        }

    def add_coc_entry(self, actor, action, location=None, note=None):
        entry = {
            "entry_id": str(uuid.uuid4()),
            "timestamp": timestamp(),
            "actor": actor,
            "action": action,
            "location": location or "",
            "note": note or ""
        }
        # create a small integrity hash for the entry
        content = f"{entry['entry_id']}|{entry['timestamp']}|{entry['actor']}|{entry['action']}|{entry['location']}|{entry['note']}"
        entry["entry_hash"] = hashlib.sha256(content.encode("utf-8")).hexdigest()
        # link to evidence snapshot hash for extra traceability
        entry["evidence_sha256_snapshot"] = self.hash_sha256
        self.coc.append(entry)
        return entry


class Case:
    def __init__(self, case_id, owner=None, scope=None, description=None):
        self.case_id = case_id
        self.owner = owner or getpass.getuser()
        self.scope = scope or ""
        self.description = description or ""
        self.created_at = timestamp()
        self.evidence = {}  # evidence_id -> Evidence
        self.incident_summary = ""
        self.case_file = DATA_DIR / f"{self.case_id}.json"

    def ingest_evidence(self, filepath, collector=None, note=None):
        ev = Evidence(filepath, collector=collector, note=note)
        # initial coc entry: collected/ingested
        ev.add_coc_entry(actor=ev.collector, action="collected/ingested", location="", note="Initial ingestion")
        self.evidence[ev.id] = ev
        self._persist()
        return ev

    def find_evidence_by_filename(self, filename):
        for ev in self.evidence.values():
            if ev.filename == filename:
                return ev
        return None

    def add_coc(self, evidence_id, actor, action, location=None, note=None):
        ev = self.evidence.get(evidence_id)
        if not ev:
            raise KeyError(f"Evidence ID {evidence_id} not found in case {self.case_id}")
        entry = ev.add_coc_entry(actor=actor, action=action, location=location, note=note)
        self._persist()
        return entry

    def export(self, outpath=None):
        data = {
            "case_id": self.case_id,
            "owner": self.owner,
            "scope": self.scope,
            "description": self.description,
            "created_at": self.created_at,
            "incident_summary": self.incident_summary,
            "evidence": {eid: ev.to_dict() for eid, ev in self.evidence.items()}
        }
        outpath = Path(outpath) if outpath else self.case_file
        outpath.parent.mkdir(parents=True, exist_ok=True)
        with open(outpath, "w") as f:
            json.dump(data, f, indent=2)
        return outpath

    def _persist(self):
        # Save a quick snapshot to DATA_DIR as the "case file"
        self.export(self.case_file)

    @classmethod
    def load(cls, case_id):
        path = DATA_DIR / f"{case_id}.json"
        if not path.exists():
            raise FileNotFoundError(f"Case file {path} does not exist.")
        with open(path, "r") as f:
            data = json.load(f)
        c = cls(case_id=data["case_id"], owner=data.get("owner"), scope=data.get("scope"), description=data.get("description"))
        c.created_at = data.get("created_at", c.created_at)
        c.incident_summary = data.get("incident_summary", "")
        for eid, ed in data.get("evidence", {}).items():
            ev = Evidence(ed["filepath"], collector=ed.get("collector"), note=ed.get("note"))
            ev.id = ed["id"]
            ev.ingested_at = ed.get("ingested_at")
            ev.hash_sha256 = ed.get("sha256")
            ev.size = ed.get("size")
            ev.coc = ed.get("chain_of_custody", [])
            c.evidence[ev.id] = ev
        return c

# If run as a script, provide a basic CLI
if __name__ == "__main__":
    import argparse, sys
    parser = argparse.ArgumentParser(description="M1 Forensics Case & Evidence Tool")
    sub = parser.add_subparsers(dest="cmd", required=True)

    p_init = sub.add_parser("init", help="Initialize a new case")
    p_init.add_argument("--case-id", required=True)
    p_init.add_argument("--owner", required=False)
    p_init.add_argument("--scope", required=False)
    p_init.add_argument("--description", required=False)

    p_ingest = sub.add_parser("ingest", help="Ingest an evidence file into a case")
    p_ingest.add_argument("--case-id", required=True)
    p_ingest.add_argument("--file", required=True)
    p_ingest.add_argument("--collector", required=False)
    p_ingest.add_argument("--note", required=False)

    p_coc = sub.add_parser("coc", help="Add a chain-of-custody entry for an evidence item")
    p_coc.add_argument("--case-id", required=True)
    p_coc.add_argument("--evidence-id", required=True)
    p_coc.add_argument("--actor", required=True)
    p_coc.add_argument("--action", required=True)
    p_coc.add_argument("--location", required=False)
    p_coc.add_argument("--note", required=False)

    p_export = sub.add_parser("export", help="Export case JSON")
    p_export.add_argument("--case-id", required=True)
    p_export.add_argument("--out", required=False)

    args = parser.parse_args()
    if args.cmd == "init":
        c = Case(case_id=args.case_id, owner=args.owner, scope=args.scope, description=args.description)
        c._persist()
        print(f"Initialized case {c.case_id} -> {c.case_file}")
    elif args.cmd == "ingest":
        c = Case.load(args.case_id)
        ev = c.ingest_evidence(args.file, collector=args.collector, note=args.note)
        print("Ingested evidence:")
        print(json.dumps(ev.to_dict(), indent=2))
    elif args.cmd == "coc":
        c = Case.load(args.case_id)
        entry = c.add_coc(args.evidence_id, actor=args.actor, action=args.action, location=args.location, note=args.note)
        print("Added CoC entry:")
        print(json.dumps(entry, indent=2))
    elif args.cmd == "export":
        c = Case.load(args.case_id)
        out = c.export(args.out)
        print(f"Exported case to {out}")
'''

# Write the script file
with open(SCRIPT_PATH, "w") as f:
    f.write(script_code)

# Now run a demo: create data dir, sample file, then run the script via runpy
DEMO_DIR = Path("/mnt/data/m1_demo")
DEMO_DIR.mkdir(parents=True, exist_ok=True)

sample_file = DEMO_DIR / "sample_evidence.txt"
sample_file.write_text("This is a sample evidence file for M1 demonstration.\nDo not use in production.\n")

# Execute the script by importing via run_path to get Case class
import runpy
module = runpy.run_path(str(SCRIPT_PATH))

Case = module['Case']
case = Case(case_id="CASE-M1-0001", owner="Falcon Ridge SOC", scope="Phishing -> DoS incident", description="M1 milestone demonstration case")
ev = case.ingest_evidence(str(sample_file), collector="investigator.alice", note="Captured from suspect workstation during triage")
entry = case.add_coc(ev.id, actor="investigator.bob", action="transferred to secure lab", location="Forensics Lab 1", note="Received for imaging")
export_path = case.export()

# Save a small demo summary
summary = {
    "script_path": str(SCRIPT_PATH),
    "case_file": str(export_path),
    "evidence_id": ev.id,
    "evidence_sha256": ev.hash_sha256,
    "last_coc": entry
}
summary_path = DEMO_DIR / "demo_summary.json"
with open(summary_path, "w") as f:
    json.dump(summary, f, indent=2)

summary_path, SCRIPT_PATH, export_path, ev.id, ev.hash_sha256, entry
