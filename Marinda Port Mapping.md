# Marinda Port Mapping

| Port | Type | Description |
|------|------|-------------|
| 2000 | PCAP, WDCAP-LOG | Retrieval from capture machine (hourly) |
| 2100 | ARCHIVE | Archival from loki to thor (hourly) |
| 2200 | ARCHIVE | Archival from thor to nersc (nightly) |
| 3000 | CORSARO, REPORT | Pcap for corsaro processing (hourly) |
| 3100 | REPORT | Pcap for low-priority corsaro-report processing (ad-hoc) |
| 4000 | WDCAP-LOG | Log files for processing (hourly) |
| 9000 | LOCK | Files that are currently being processed |
| 9100 | DONE | Files that have been processed |
| 9999 | ERROR | Error tuples |