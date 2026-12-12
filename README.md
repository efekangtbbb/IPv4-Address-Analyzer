# IPv4-Address-Analyzer

A simple C console tool that analyzes IPv4 addresses to identify address class (A, B, C, or Loopback), default subnet mask, and Private vs. Public scope.

## Features
- Validates IPv4 format and `0–255` octet ranges
- Identifies Loopback (`127.x.x.x`) and standard Class A, B, and C ranges
- Displays default subnet masks (`255.0.0.0`, `255.255.0.0`, `255.255.255.0`)
- Checks RFC 1918 private IP ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) vs. public IP ranges

## Compile and Run
```bash
gcc ip_analyzer.c -o ip_analyzer
./ip_analyzer
