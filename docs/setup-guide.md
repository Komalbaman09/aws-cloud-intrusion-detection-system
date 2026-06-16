# Setup Guide

## Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

## Install Suricata

```bash
sudo apt install suricata -y
```

## Verify

```bash
suricata --version
```

## Test Configuration

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml -v
```

## Start IDS

```bash
sudo suricata -i ens5
```

## Generate Traffic

```bash
ping 8.8.8.8 -c 5
```

## View Alerts

```bash
sudo cat /var/log/suricata/fast.log
```
