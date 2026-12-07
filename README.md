# Finch

![Status](https://img.shields.io/badge/status-production-green) ![Stack](https://img.shields.io/badge/stack-Fastify%20%2B%20Next.js%2015-blue) ![Agents](https://img.shields.io/badge/agents-Linux%20%7C%20Windows-lightgrey)

**Finch** is HexaRelay's CMDB and RMM (Remote Monitoring & Management) platform — a full-stack solution for managing IT fleets with AI-driven security automation.

## Overview

Finch combines asset inventory, real-time monitoring, and automated CVE remediation into a single platform. It is designed for managed service providers and IT teams that need visibility and control over heterogeneous fleets (Windows workstations, Linux servers, macOS endpoints).

The platform's signature feature is **ThreatWatch** — a fully automated pipeline that detects CVEs affecting the monitored fleet, generates verified remediation scripts using Claude AI, routes them through a human approval gate, and deploys them directly to affected machines.

## Key Features

- **Host agents** — lightweight binaries (Linux/Windows/macOS) that report inventory, execute remediation jobs, and relay status back to the platform. Binaries are code-signed (Azure Code Signing).
- **ThreatWatch pipeline** — end-to-end CVE automation:
  1. NVD API sync → component matching against live inventory
  2. Haiku triage (verdict: `real` / `false_positive` / `insufficient_data`)
  3. Sonnet fix generation with real OS and software context from the agent inventory
  4. Human approval via Telegram (mandatory — Finch never self-approves)
  5. Deployment via local relay → host agent → execution
- **Live monitoring** — real-time CPU, RAM, disk, and process metrics via WebSocket
- **Software inventory** — automatic package enumeration (apt, dpkg, winget, chocolatey)
- **Multi-tenant** — each client has an isolated relay, isolated data, and scoped API tokens
- **Ticket system** — anomaly detection triggers structured tickets with severity, evidence, and AI-generated root-cause analysis

## Architecture (High Level)

```
Finch Dashboard (Next.js 15)
        │
Finch API (Fastify + PostgreSQL)
        │
        ├──► Local relay (per client, Node.js)
        │         └──► Host agents (Linux / Windows / macOS)
        │
        └──► Léon integration (CVE pipeline, ticket AI, copilot)
```

Each client site runs a **local relay** that buffers communication between the cloud platform and on-site agents. This architecture tolerates intermittent connectivity and limits the attack surface exposed to the internet.

## Stack

| Layer | Technology |
|---|---|
| Backend API | Fastify (Node.js), TypeScript |
| Frontend | Next.js 15, React, Tailwind CSS |
| Database | PostgreSQL + Drizzle ORM |
| Agents | Node.js (Linux/macOS), PowerShell wrapper (Windows) |
| AI | Claude Haiku (triage), Claude Sonnet (fix generation) |
| Auth | WebAuthn + TOTP, scoped API tokens |

## Status

Finch is **in production**, actively monitoring fleets across multiple client organisations in France. It is not open-source; this repository documents its architecture and capabilities.

---
Built by [HexaRelay](https://hexarelay.fr) — Intelligent systems engineering, France.
