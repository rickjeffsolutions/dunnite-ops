# DunniteOps
> ANFO mix logs and post-blast fume reports so your quarry doesn't fail a compliance audit and kill someone

DunniteOps is the only full-stack explosives inventory and blasting compliance platform built specifically for commercial quarry and demolition crews. It tracks detonator lot numbers, shot-hole patterns, ANFO mix ratios, and post-blast NOx monitoring in a single dashboard. If MSHA shows up tomorrow unannounced, you're ready today.

## Features
- Detonator lot tracking with chain-of-custody audit trail from receipt to detonation
- Shot-hole pattern designer supports up to 847 simultaneous hole configurations per blast event
- Post-blast NOx and CO fume monitoring with automated MSHA 30 CFR Part 57 report generation
- Real-time ANFO mix ratio logging synced directly from Orica's BlastIQ API integration
- Compliance dashboard with red/yellow/green status per site — no ambiguity, no excuses

## Supported Integrations
Orica BlastIQ, Dyno Nobel VBast, MSHA eMINES, NetSuite, Procore, QuantumBlast API, SafetySync, VaultBase, GeoTrace Cloud, Trimble Stratus, PowderTrack Pro, Salesforce Field Service

## Architecture
DunniteOps runs as a set of loosely coupled microservices deployed on AWS ECS, with each compliance domain — inventory, blast logs, fume monitoring — isolated behind its own service boundary. The primary datastore is MongoDB, which handles the transactional integrity of every shot record and detonator movement with exactly the rigor that implies. Redis backs the long-term historical fume archive because query speed on that dataset matters more than anything else. The frontend is a React dashboard that talks exclusively to an internal GraphQL gateway — nothing leaks out, nothing leaks in.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.