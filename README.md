# Microsoft-Sentinel-PaloAlto-Prisma
# Microsoft Sentinel Content for Palo Alto Networks Prisma Access

This repository provides **ready-to-use KQL content for Microsoft Sentinel** — including reusable **functions** (parsers/enrichers) and **scheduled analytic rules** — tailored for **Palo Alto Networks Prisma Access** logs. It’s designed to help SOC teams stand up effective detections quickly, reduce false positives, and standardise hunting across Prisma Access telemetry.

## What’s Inside
- **KQL Functions**: Lightweight parsers and helper functions to shape Prisma Access events for analysis and rule logic.  
- **Analytic Rules**: JSON rule templates that detect risky patterns across access, auth, and threat activity (e.g., abnormal connection patterns, policy/deny spikes, repeated failures, and other SOC-relevant signals).  
- **Hunting & Examples** *(optional)*: Example queries that demonstrate how to pivot on the functions and fields used by the rules.

## Prerequisites
- **Prisma Access → Microsoft Sentinel integration over HTTPS** with logs forwarded into your **Log Analytics workspace**.  
  Follow Palo Alto’s guide to deploy the decompress/ingest web app and enable HTTPS log forwarding to Sentinel:  
  [Set up HTTPS log forwarding to Microsoft Sentinel](https://docs.paloaltonetworks.com/prisma-access/integration/microsoft-integrations-with-prisma-access/set-up-https-log-forwarding-to-microsoft-sentinel)

## How to Use
1. Ensure Prisma Access logs are flowing to Sentinel (per the integration guide above).  
2. Import the **functions** into your workspace (via **Logs → Functions**)
3. Import the **analytic rules**
4. Review rule thresholds and entity mappings to fit your environment, then enable the rules you need.

## Notes
- Rules are written to be **transparent and editable** — tune filters/thresholds for your tenant, naming conventions, and data volumes.  
