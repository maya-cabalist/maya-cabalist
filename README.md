# maya-cabalist

![Nix](https://img.shields.io/badge/Nix-5277C3?style=for-the-badge&logo=nixos&logoColor=white) ![Go](https://img.shields.io/badge/go-%2300ADD8.svg?style=for-the-badge&logo=go&logoColor=white) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54) ![Typst](https://img.shields.io/badge/Typst-239DAD?style=for-the-badge&logo=typst&logoColor=white) (and more.)

![NixOS](https://img.shields.io/badge/NixOS-5277C3?style=for-the-badge&logo=nixos&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white) ![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=for-the-badge&logo=keycloak&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white) ![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=for-the-badge&logo=clickhouse&logoColor=black)

![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white) ![Mantine](https://img.shields.io/badge/Mantine-339AF0?style=for-the-badge&logo=mantine&logoColor=white) ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

Hi! I'm **maya** (main account undisclosed, see Proof). I write code and do **information security**, and right now I build a **regulated fintech platform on fully declarative NixOS infrastructure**.

## 👋 Intro

- 🏢 **Co-founder & CTO at [e8n](https://github.com/e8n-limited)** (trading as [cabalist](https://cabalist.com)), where I own engineering.
- 🌱 I run distributed cloud services in my free time, for a variety of groups.
- 👯 Active in the industry.

## Skills

- **Nix / NixOS:** flakes, NixOS modules and option namespaces, nixos-containers (systemd-nspawn), NixOS VM tests, deploy-rs with magic rollback, secrets management, remote builders, devenv
- **Infra / ops:** multi-host fleet management, virtualization, caddy, Tailscale with ACLs as code applied by CI, Prometheus / Alertmanager / Grafana, OpenTelemetry → Uptrace on ClickHouse, pgBackRest, Borg, high-availability PostgreSQL, LUKS management
- **Security / compliance:** application security and secure systems design, systems hardening, strong controls, zero trust, vulnerability management, legal knowledge (e.g. GDPR, EU financial regulation).
- **Backend:** Go, gRPC + grpc-gateway, protobuf, DDD / hexagonal architecture, PostgreSQL, Redis, Keycloak, LLM internal harness, external provider integration.
- **Frontend:** React 19, TypeScript, Vite, Mantine, TanStack Query, Tailwind, Vitest, Playwright, Vercel edge middleware
- **Docs as code:** Typst, sops-encrypted sections
- **(Relevant) Languages:** Go, Nix & NixOS, TypeScript, Python, Typst

## Work @ [e8n](https://github.com/e8n-Limited) (trading as [Cabalist](https://cabalist.com))

e8n matches prospective clients (individuals and businesses) with regulated financial service providers, then carries both sides through onboarding. All of the repositories below are private. I'm the lead author of each one.

| Project | What it is |
|---|---|
| **backend** *(private)* | Go platform with 31 gRPC services, each served as both gRPC and REST from a single protobuf definition. It features an LLM orchestrator with strong failover, an in-house fail-closed upload sanitiser (CDR), a matching engine and regulatory controls (consent, erasure tombstones, CRD VI perimeter, P2B ledger) that run in the same code paths as matching. |
| **infra-stack** *(private)* | NixOS fleet flake that replaced an rsync'd docker-compose stack, written during a productionisation sprint in September 2026. Each host's SSH key is its sops/age identity, so there is no key to hand out. SSH only answers on the tailnet, and the tailnet ACL is versioned in Nix and applied by CI. It also includes a Caddy edge, Tang LUKS unlock with alerting, and a Prometheus/Grafana "overseer" watched by an off-host dead-man's switch. Fully backed up. |
| **infra-environments** *(private)* | One definition per environment (`local`, `demo`, `dev`, `prod`). Each environment runs as isolated nixos-containers on point-to-point veths, with secrets decrypted on the host, so containers hold no keys. The same stack boots natively in a QEMU VM with `nix run .#vm-<env>`. |
| **webapp** *(private)* | React 19 + TypeScript + Vite + Mantine client. An API-drift checker compares the hand-maintained types against the backend's OpenAPI spec. It also has Playwright end-to-end tests. |
| **wiki** *(private)* | Typst docs as code: security, data-protection and DPIA policies, the risk register, architecture and flow diagrams, etc. |

## Proof

This links this account to my primary account.
`reveal.txt` will not be shared unless relevant.

- `SHA3-512(reveal.txt)= d7401b9f26a3f7385bc8e26177cebf4c040f0f3a42fff3c0bca6824fbf45345334e66c83105b0abe6fabe28cc662c8e8be2baeada226a24cdfe8a9e1070fc41d`
- `SHA2-512(reveal.txt)= 2839a717b5253aca85136055e20e5cb438ccfbfd2f721e4548ccf6fbd3e2353178788a3909b51a3fcdd7560441a9fda8b15335c9d8bf028dd1fdb69678ffdd2f`
