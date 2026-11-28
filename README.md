# Authentication Log Analyzer

## Overview
A lightweight Python security tool designed to parse authentication logs, extract source IP addresses from failed login attempts, and flag potential brute-force activity.

## Skills & Tools Demonstrated
* **Language:** Python 3 (`collections` standard library)
* **Security Concepts:** Log analysis, brute-force detection, indicator of compromise (IoC) extraction

## How It Works
1. Reads raw authentication log lines.
2. Filters events matching failed login signatures (`Failed password`).
3. Aggregates failed attempt counts by source IP address to highlight suspicious activity.
