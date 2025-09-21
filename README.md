# Hybrid Multi-Engine IDS Ensemble for Defense-in-Depth

This project evaluates a collaborative IDS framework combining:
- Snort 3 (signature-based)
- Suricata (signature + multithreading)
- Zeek (anomaly/policy)
- Wazuh (host-based IDS)

## Repo Layout
- `configs/` — IDS configurations
- `scripts/` — parsers, correlation, metrics
- `pcaps/` — datasets (ignored)
- `results/` — metrics, logs (ignored)
- `docs/` — notes, methods
- `paper/` — manuscript drafts

## Day 1 Status
- ✅ WSL2 + Ubuntu installed
- ✅ Environment updated
- ✅ Repo scaffolded
- ✅ Python venv ready
