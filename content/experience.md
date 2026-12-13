---
title: "Experience"
date: 2026-03-21T10:05:00Z
description: "Experience delivering high-throughput Go and payments systems across Banked, American Express, and contract work."
keywords: ["backend experience", "payments platform", "go engineer cv", "distributed systems"]
---

## Profile

Senior backend engineer specializing in Go-based distributed systems and payments infrastructure. I have led design and delivery of high-throughput platforms across multiple teams, with a focus on event-driven architecture and correctness under failure.

## Recent roles

### Betika (Contract) - Senior Software Engineer

**Remote | March 2026 to Present**

- Developed a Go-based double-entry wallet ledger and implemented the gRPC API for postings and reversals.
- Took end-of-day ledger snapshots into production on Kubernetes and built a ledger-backed GraphQL transaction history API.
- Redesigned payment event publishing to process customers in parallel while preserving order for each customer.
- Added Prometheus metrics, Grafana dashboards and GitOps-managed alerts for the wallet platform.

### Banked - Senior Backend Engineer, Payments

**Remote | November 2021 to February 2026**

- Led redesign of the core payments platform, decomposing a legacy monolith into event-driven Go microservices with clear ownership.
- Owned end-to-end rebuild of UK Open Banking payments, including architecture, migration strategy, and production rollout.
- Led a zero-impact production database migration for core payments data with validation, backfills, and rollback controls.
- Validated Google Cloud Pub/Sub ahead of adoption and drove the payments messaging migration using dual writes, staged consumer cutovers and replay.
- Built NATS service tooling adopted company-wide by eight teams: four payments teams, one platform team and three product teams. Also built reusable Helm abstractions.
- Acted as technical lead for payments infrastructure standards across Kubernetes, Terraform, CI/CD, and observability.
- Drove production integrations with Visa to deliver a UK VRP solution across internal and external teams.
- Enabled connectivity to 300+ European banks via multiple aggregators.

### American Express - Go Engineer, Loyalty Platform

**Remote | July 2021 to November 2021**

- Delivered migration of millions of customer records using event-driven microservices with strong replayability and correctness.
- Designed and implemented multi-zone Kafka deployments to improve availability and reduce blast radius during failures.
- Mentored and onboarded junior engineers, establishing Go best practices.

### American Express - Java Engineer, Business Travel Accounts

**Burgess Hill | June 2019 to July 2021**

- Modernized legacy COBOL batch processing by designing event-driven Java microservices.
- Engineered a scalable SFTP ingestion gateway using S3 and Kafka for high-volume enterprise data flows.
- Led rollout of Kafka dead-letter queue and replay tooling to improve incident recovery and debugging.

## Skills

- Languages: Go, Java, Kotlin, Rust
- Distributed systems: event-driven architecture, idempotency, replay, consistency
- Messaging: Kafka, NATS, Google Pub/Sub
- Cloud and platform: Kubernetes, Docker, Terraform, GKE
- Delivery: GitHub Actions, Helm, ArgoCD

## Education

- University of Brighton - BSc (Hons) Computer Science, 2:1 (2015 to 2019)

## Current availability

Open to backend contract opportunities. Short discovery calls are welcome.

Available for contract work: [charliehowes97@outlook.com](mailto:charliehowes97@outlook.com).
