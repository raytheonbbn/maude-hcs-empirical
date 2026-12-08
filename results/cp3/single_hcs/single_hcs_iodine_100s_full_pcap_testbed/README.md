# CP3 Iodine: 100-second trial with full packet capture

Run `experiment-20261110T200744Z`, collected November 10, 2026: one successful
HCS-only trial with two Iodine clients, no TGens, maximum startup delay 120
seconds, conversation duration 100 seconds, and analysis window 100 seconds.
This export supersedes the earlier 96-byte capture export for commit.

Open [the report](analysis/index.html) for 90 feature cases and ECDF plots
(15 features, six vantages, one sample per case). No control arm was run:
statuses remain `CaseStatus.PENDING`; KS values, p-values and decisions are
null. One sample describes only this trial.

The capture spans 512.643 seconds. Analysis uses the first 100 seconds from
`capture_metadata.start_epoch`, including startup. It is not aligned to the
first IRC message and need not include the entire conversation given the
120-second maximum start delay. Ten-second bins are diagnostic, not separate
trial samples. TCP rates use bytes/second, frame sizes use wire bytes, DNS
sizes use UDP payload bytes, and interarrival times use seconds.

## Included full captures

[Download the PCAP ZIP](full_pcaps_20261110T200744Z.zip). It contains all 23
capture files, capture metadata and the network map, preserving archive paths:

- `archive/`: 11 original router PCAPs.
- `pcaps/`: 11 editcap-converted captures with `_trimmed` filenames. The runner
  uses editcap without packet-length or time-range trimming arguments.
- `gorilla_server/logs/gorilla.pcap`: the additional service capture.

Both the run manifest and capture metadata confirm `full_pcap: true`;
metadata records tcpdump `snaplen: 0`. The original router PCAP headers record
an effective snap length of 262144 bytes. Every packet in all 11 originals
has captured length equal to original length (zero truncated packets).
`pcap_manifest.json` records member sizes, hashes and per-router checks.
The ZIP was integrity-tested and each member compared by hash to the source.

The six analysis vantages are IXP, server, MinIO, Mastodon, DNS and the sole
Iodine client network (`cl[1]`). Interfaces and mappings are in provenance.

## Collection notes and provenance

Ansible ignored errors fetching logs for the absent `reverse_proxy` container
and generating MinIO baseline CDFs without a `minio_monitor`. Collection
completed, and the separate confidentiality analyzer passed its capture
coverage and interface checks.

Included inputs are the source and executable YAMLs, preparation specification,
collection manifest, capture metadata, and four frozen IRC/loss profiles.
Provenance records source archive/analyzer hashes and model export mappings.
The original complete collection archive, remote logs and private inventory
remain in the orchestrator run. `files.sha256` covers every exported file
other than itself.

To reproduce from `maude-hcs-exp` with Python 3.12, confidentiality dependencies
and Wireshark tools installed:

```sh
python3.12 -m orchestrator confidentiality analyze \
  --spec orchestrator-results/experiment-20261110T200744Z/confidentiality-spec.json \
  --test-run orchestrator-results/experiment-20261110T200744Z \
  --output orchestrator-results/experiment-20261110T200744Z/confidentiality \
  --bin-size 10
```

The export adds documentation and provenance notes; case values and plots
are unchanged from the generated analysis.
