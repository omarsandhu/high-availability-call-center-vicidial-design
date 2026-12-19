# Projects of Networking: High-Availability Call Center / Vicidial

## Overview

This project documents a networking lab/design for a call-center environment using Vicidial. The goal is to explore how the network and supporting services can remain available through component failures while separating administrative, server, voice, and agent traffic.

**Current status:** This repository contains an initial design brief only. No topology has been deployed or tested, and no production configuration is provided.

## Conceptual areas to develop

- Redundant WAN and edge connectivity, with documented failover behavior.
- Firewalling and separate network segments for management, servers, voice, and agent workstations.
- Resilient Vicidial application and database services, with backup and recovery planning.
- SIP trunk/provider connectivity and monitoring for service health.
- Observability, change tracking, and repeatable lab validation.

These are design topics, not a claim that the components are implemented. The final architecture should be adapted to the chosen lab environment and service-provider requirements.

## Planned project materials

- Logical network diagram and traffic-flow notes.
- Example addressing and segmentation plan using reserved, non-production ranges.
- Lab bill of materials and deployment notes.
- Backup, restore, and failover test procedures with recorded results.

## Security and privacy

Use synthetic call records and test accounts only. Never publish credentials, public IPs exposing a lab, customer/agent personal information, or provider secrets. Restrict management access, keep systems patched, use least privilege, protect backups, and validate signaling/media security where supported. Any real deployment must be reviewed for local telecom, privacy, consent, and retention requirements.
