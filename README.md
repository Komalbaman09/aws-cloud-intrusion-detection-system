# Cloud Intrusion Detection System (IDS)

## Overview

Cloud-based IDS built using AWS EC2 and Suricata.

## Tools Used

- AWS EC2
- Ubuntu Linux
- Suricata IDS

## Features

- ICMP Detection
- Port Scan Detection
- Alert Logging
- Threat Monitoring

## Custom Rules

### ICMP Detection

```text
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)
```

### Port Scan Detection

```text
alert tcp any any -> any any (msg:"Possible Port Scan"; flags:S; sid:1000002; rev:1;)
```

## Results

Successfully detected:
- ICMP Ping Activity
- TCP SYN Port Scan Activity
