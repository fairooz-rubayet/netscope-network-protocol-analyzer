# Contributing

## Development setup

```bash
python -m pip install -e ".[test]"
python -m pytest -q
python -m netscope demo
g++ -std=c++17 -O2 -o pcapinfo cpp/pcapinfo.cpp && ./pcapinfo examples/example.pcap
```

Requires Python 3.9+ (tests also run on 3.12) and, for the C++ companion,
any C++17 compiler (CMake >= 3.16 optional if you prefer CMake).

## Guidelines

- Keep parsers tolerant: malformed input must be flagged per-packet, not
  crash the analyzer. Add a regression test with a crafted bad packet.
- The synthetic capture builder (`src/netscope/sample.py`) is the ground
  truth for demos and many tests — keep checksums correct when extending it.
- Keep the Python analyzer dependency-free (stdlib only) for offline use;
  `scapy` stays an optional extra for live capture.
- Update the README limitations section when behaviour changes; do not
  describe unimplemented formats (e.g. PCAPNG) as supported.
