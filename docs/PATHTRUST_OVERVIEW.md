# PathTrust Overview

## What PathTrust Is
PathTrust is a network path integrity monitor focused on detecting signs of interception, manipulation, and trust degradation between an endpoint and selected internet targets.

It is designed for practical operators who need a clear answer to one question:
"Can I still trust the path from this device to these destinations?"

## What PathTrust Watches
PathTrust continuously or on-demand evaluates multiple trust signals, including:
- DNS behavior and answer consistency
- TLS certificate and issuer characteristics
- Route/path behavior and visibility
- Local gateway and ARP integrity indicators
- Proxy-related indicators
- Certificate store change signals

## What It Can Do
- Run one-time scans against configured destinations
- Run in continuous monitor mode
- Aggregate and score observations into severity-based outcomes
- Correlate multiple weak/strong indicators into a clearer risk picture
- Provide operator-friendly status and findings
- Produce evidence artifacts for escalation and incident triage
- Support baseline/drift workflows to compare current behavior against known-good snapshots

## Operational Value
PathTrust helps teams:
- Detect unexpected path changes quickly
- Separate likely local-path issues from broader upstream-path concerns
- Validate whether remediation improved conditions
- Escalate with structured, evidence-backed context

## Typical Workflow
1. Configure trusted targets
2. Start monitor mode (or run a manual scan)
3. Review severity and findings
4. Validate/remediate where appropriate
5. Export evidence and escalate persistent anomalies

## What PathTrust Is Not
- Not a VPN
- Not a replacement for endpoint detection or SIEM platforms
- Not a guarantee that all interception is preventable

PathTrust improves detection, confidence, and response quality for path-integrity events.

## Public Repository Scope
This repository is documentation-only and intentionally contains no source code.
