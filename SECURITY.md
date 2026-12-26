# Security policy

## Intended use and threat model

NetScope analyzes PCAP files you own or are explicitly authorised to
inspect. **Authorised use only** — live capture is an optional `scapy`
extra and additionally requires the privileges noted in the README.

Robustness expectations for untrusted input (PCAP files from anywhere):

- Malformed or truncated frames are flagged per-packet (`malformed`,
  `errors`) instead of aborting analysis or crashing the process.
- The classic-PCAP reader validates the global header and record lengths
  before slicing packet data.
- No network access is needed or performed by the offline analyzer.

Known limits (see README): classic PCAP only (no PCAPNG), IP/TCP/UDP
checksums are parsed but not verified, no fragment/TCP-stream
reassembly, no TLS decryption.

## Reporting a vulnerability

Do not open a public issue with exploit/affected-file details. Use
GitHub's private vulnerability reporting on this repository if available,
or contact the maintainer through the GitHub profile. Include the input
file (or a minimal reproducer), expected vs actual behaviour, and impact.
Reports are handled on a best-effort basis.
