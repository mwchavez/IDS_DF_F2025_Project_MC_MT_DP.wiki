"""
M2 Forensics Toolkit - Wireshark reconstruction & artifact extraction
Features:
- High-level helpers for analyzing PCAP files and extracting artifacts commonly used in DFIR:
  * DNS queries and responses
  * HTTP requests and responses (including file/object extraction)
  * TLS server names (SNI) and certificate info
  * TCP/UDP conversation summaries and beaconing detection
  * Export HTTP objects via tshark if available
- The script tries to use available libraries in this order: pyshark, scapy, tshark CLI.
- It is written defensively: if a component is not available it will gracefully report capabilities and suggest next steps.
Usage (programmatic):
    from m2_wireshark_tool import Analyzer
    a = Analyzer("evidence.pcap")
    a.summarize_conversations()
    a.extract_dns(outdir="artifacts/dns")
    a.extract_http_objects(outdir="artifacts/http")
Usage (CLI):
    python m2_wireshark_tool.py --pcap file.pcap capabilities
    python m2_wireshark_tool.py --pcap file.pcap summary
    python m2_wireshark_tool.py --pcap file.pcap extract-dns --out artifacts/dns
    python m2_wireshark_tool.py --pcap file.pcap extract-http --out artifacts/http
Notes:
- This tool is designed for teaching and small projects. For production, integrate with verified libraries,
  ensure legal/ethical handling, and use robust error checking.
"""
import os, sys, shutil, json, subprocess, hashlib, datetime
from pathlib import Path

def timestamp():
    import datetime as _dt
    return _dt.datetime.utcnow().isoformat() + "Z"

class CapabilityError(Exception):
    pass

class Analyzer:
    def __init__(self, pcap_path):
        self.pcap = Path(pcap_path)
        if not self.pcap.exists():
            raise FileNotFoundError(f"PCAP file not found: {self.pcap}")
        self.capabilities = {
            "pyshark": self._check_pyshark(),
            "scapy": self._check_scapy(),
            "tshark": self._check_tshark_cli(),
        }

    def _check_pyshark(self):
        try:
            import pyshark  # type: ignore
            return True
        except Exception:
            return False

    def _check_scapy(self):
        try:
            import scapy.all as scapy  # type: ignore
            return True
        except Exception:
            return False

    def _check_tshark_cli(self):
        from shutil import which
        return which("tshark") is not None

    def capabilities_report(self):
        return self.capabilities

    def summarize_conversations(self, top_n=20):
        """Produce a short summary of top conversations (by bytes) using tshark if available, else pyshark."""
        if self.capabilities["tshark"]:
            cmd = [
                "tshark", "-r", str(self.pcap),
                "-q", "-z", "conv,tcp"
            ]
            out = subprocess.run(cmd, capture_output=True, text=True)
            return out.stdout if out.returncode == 0 else out.stderr
        elif self.capabilities["pyshark"]:
            import pyshark
            cap = pyshark.FileCapture(str(self.pcap), keep_packets=False)
            conv = {}
            for pkt in cap:
                try:
                    if 'IP' in pkt and 'TCP' in pkt:
                        s = pkt.ip.src; d = pkt.ip.dst; sp = pkt.tcp.srcport; dp = pkt.tcp.dstport
                        key = (s,d,sp,dp)
                        conv[key] = conv.get(key, 0) + int(pkt.length)
                except Exception:
                    continue
            items = sorted(conv.items(), key=lambda x: x[1], reverse=True)[:top_n]
            return items
        else:
            raise CapabilityError("No tshark/pyshark available to summarize conversations. Install tshark or pyshark.")

    def extract_dns(self, outdir="artifacts/dns"):
        """Extract DNS queries/responses to JSON lines. Uses tshark if available, else pyshark/scapy"""
        outdir = Path(outdir)
        outdir.mkdir(parents=True, exist_ok=True)
        results = []
        if self.capabilities["tshark"]:
            cmd = ["tshark", "-r", str(self.pcap), "-Y", "dns", "-T", "json"]
            out = subprocess.run(cmd, capture_output=True, text=True)
            if out.returncode != 0:
                raise RuntimeError(out.stderr)
            data = json.loads(out.stdout)
            for pkt in data:
                rec = {"frame": pkt.get("_index"), "timestamp": pkt.get("_source",{}).get("layers",{}).get("frame",{}).get("frame.time_epoch")}
                rec["raw"] = pkt.get("_source",{})
                results.append(rec)
            fp = outdir / "dns_packets.json"
            with fp.open("w") as f:
                json.dump(results, f, indent=2)
            return fp
        elif self.capabilities["pyshark"]:
            import pyshark
            cap = pyshark.FileCapture(str(self.pcap), display_filter="dns")
            for pkt in cap:
                try:
                    rec = {"time": pkt.sniff_time.isoformat(), "query": getattr(pkt.dns, "qry_name", None), "type": getattr(pkt.dns, "type", None)}
                    results.append(rec)
                except Exception:
                    continue
            fp = outdir / "dns_packets.json"
            with fp.open("w") as f:
                json.dump(results, f, indent=2)
            return fp
        else:
            raise CapabilityError("No method available to extract DNS. Install tshark or pyshark.")

    def extract_tls_sni(self, outdir="artifacts/tls"):
        """Extract TLS server_name (SNI) fields from Client Hello to identify domains contacted over TLS."""
        outdir = Path(outdir); outdir.mkdir(parents=True, exist_ok=True)
        results = []
        if self.capabilities["tshark"]:
            cmd = ["tshark", "-r", str(self.pcap), "-Y", "tls.handshake.type == 1", "-T", "json"]
            out = subprocess.run(cmd, capture_output=True, text=True)
            if out.returncode != 0:
                raise RuntimeError(out.stderr)
            data = json.loads(out.stdout)
            for pkt in data:
                layers = pkt.get("_source",{}).get("layers",{})
                sni = None
                tls = layers.get("tls", {})
                if isinstance(tls, dict):
                    sni = tls.get("tls.handshake.extensions_server_name") or tls.get("tls.handshake.extensions_server_name.value")
                rec = {"frame": pkt.get("_index"), "sni": sni, "layers": tls}
                results.append(rec)
            fp = outdir / "tls_sni.json"
            with fp.open("w") as f:
                json.dump(results, f, indent=2)
            return fp
        elif self.capabilities["pyshark"]:
            import pyshark
            cap = pyshark.FileCapture(str(self.pcap), display_filter="ssl.handshake.extensions_server_name")
            for pkt in cap:
                try:
                    sni = pkt.ssl.handshake_extensions_server_name
                    results.append({"time": pkt.sniff_time.isoformat(), "sni": sni})
                except Exception:
                    continue
            fp = outdir / "tls_sni.json"
            with fp.open("w") as f:
                json.dump(results, f, indent=2)
            return fp
        else:
            raise CapabilityError("No method available to extract TLS SNI. Install tshark or pyshark.")

    def extract_http_objects(self, outdir="artifacts/http"):
        """
        Attempt to export HTTP objects (file downloads) from the pcap.
        - If tshark is present, use --export-objects http,<dir>
        - If pyshark, iterate packets and inspect http.file_data
        """
        outdir = Path(outdir); outdir.mkdir(parents=True, exist_ok=True)
        if self.capabilities["tshark"]:
            cmd = ["tshark", "-r", str(self.pcap), "--export-objects", f"http,{str(outdir)}"]
            out = subprocess.run(cmd, capture_output=True, text=True)
            if out.returncode != 0:
                raise RuntimeError(out.stderr or out.stdout)
            return outdir
        elif self.capabilities["pyshark"]:
            import pyshark
            cap = pyshark.FileCapture(str(self.pcap), display_filter="http")
            saved = []
            for i, pkt in enumerate(cap):
                try:
                    if hasattr(pkt.http, "file_data"):
                        data = bytes.fromhex(pkt.http.file_data.replace(":", "")) if ":" in pkt.http.file_data else bytes.fromhex(pkt.http.file_data)
                        fname = outdir / f"http_obj_{i}.bin"
                        with open(fname, "wb") as f:
                            f.write(data)
                        saved.append(str(fname))
                except Exception:
                    continue
            return saved
        else:
            raise CapabilityError("No method available to extract HTTP objects. Install tshark or pyshark.")

    def detect_beaconing(self, interval_seconds=60, threshold=5):
        """
        Simple beacon detection heuristic:
        - identify flows (src,dst,port) that have repeated packets at near-regular intervals
        - returns candidates
        """
        if self.capabilities["pyshark"]:
            import pyshark, statistics
            cap = pyshark.FileCapture(str(self.pcap), keep_packets=False)
            flows = {}
            for pkt in cap:
                try:
                    if 'IP' in pkt and hasattr(pkt, 'tcp'):
                        key = (pkt.ip.src, pkt.ip.dst, pkt.tcp.srcport, pkt.tcp.dstport)
                        flows.setdefault(key, []).append(pkt.sniff_time.timestamp())
                except Exception:
                    continue
            candidates = []
            for k, times in flows.items():
                if len(times) < threshold: continue
                diffs = [t2 - t1 for t1, t2 in zip(times, times[1:])]
                if not diffs: continue
                mean = statistics.mean(diffs)
                stdev = statistics.pstdev(diffs)
                if stdev < (0.2 * mean) and mean <= interval_seconds:
                    candidates.append({"flow": k, "count": len(times), "mean_interval": mean, "stdev": stdev})
            return candidates
        elif self.capabilities["tshark"]:
            cmd = ["tshark", "-r", str(self.pcap), "-T", "fields", "-e", "frame.time_epoch", "-e", "ip.src", "-e", "ip.dst", "-e", "tcp.srcport", "-e", "tcp.dstport", "-Y", "tcp"]
            out = subprocess.run(cmd, capture_output=True, text=True)
            if out.returncode != 0:
                raise RuntimeError(out.stderr)
            lines = [l for l in out.stdout.splitlines() if l.strip()]
            flows = {}
            for line in lines:
                parts = line.split("\t")
                if len(parts) < 5: continue
                t, s, d, sp, dp = parts[:5]
                key = (s,d,sp,dp)
                flows.setdefault(key, []).append(float(t))
            import statistics
            candidates = []
            for k, times in flows.items():
                if len(times) < threshold: continue
                diffs = [t2 - t1 for t1, t2 in zip(times, times[1:])]
                mean = statistics.mean(diffs)
                stdev = statistics.pstdev(diffs) if len(diffs) > 1 else 0.0
                if stdev < (0.2 * mean) and mean <= interval_seconds:
                    candidates.append({"flow": k, "count": len(times), "mean_interval": mean, "stdev": stdev})
            return candidates
        else:
            raise CapabilityError("No method available for beacon detection. Install pyshark or tshark.")

if __name__ == "__main__":
    import argparse, json
    parser = argparse.ArgumentParser(description="M2 Wireshark reconstruction & artifact extraction tool")
    parser.add_argument("--pcap", required=True, help="PCAP file to analyze")
    sub = parser.add_subparsers(dest="cmd", required=True)
    sub.add_parser("capabilities", help="Report available capabilities (pyshark/scapy/tshark)")
    sub.add_parser("summary", help="Summarize TCP conversations (requires tshark or pyshark)")
    sub.add_parser("extract-dns", help="Extract DNS packets to JSON")
    sub.add_parser("extract-tls-sni", help="Extract TLS SNI fields")
    sub.add_parser("extract-http", help="Extract HTTP objects (requires tshark or pyshark)")
    sub.add_parser("detect-beacons", help="Detect potential beaconing flows")

    args = parser.parse_args()
    analyzer = Analyzer(args.pcap)
    if args.cmd == "capabilities":
        print(json.dumps(analyzer.capabilities_report(), indent=2))
    elif args.cmd == "summary":
        print(analyzer.summarize_conversations())
    elif args.cmd == "extract-dns":
        print("Saved:", analyzer.extract_dns())
    elif args.cmd == "extract-tls-sni":
        print("Saved:", analyzer.extract_tls_sni())
    elif args.cmd == "extract-http":
        print("Saved:", analyzer.extract_http_objects())
    elif args.cmd == "detect-beacons":
        print(json.dumps(analyzer.detect_beaconing(), indent=2))
