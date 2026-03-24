# CloudSecure Graph

> **AWS-first cloud security correlation platform for code, cloud, IAM, and activity signals.**

CloudSecure Graph is a practical CNAPP-style security platform that goes beyond raw scanner output.  
It ingests security findings from multiple sources, normalizes them into a unified data model, syncs real AWS assets and identities, links insecure Terraform objects to deployed cloud resources, correlates code findings with live cloud posture, and ranks the most dangerous chains as **attack paths**.

Instead of showing hundreds of isolated alerts, CloudSecure Graph answers the more valuable questions:

- **Which real AWS asset is this finding about?**
- **Did this insecure Terraform object create this risky cloud resource?**
- **Does the same resource also have live cloud posture issues?**
- **Which connected combination of risks matters most right now?**
- **What should be fixed first?**

---

## Table of Contents

- [Why this project exists](#why-this-project-exists)
- [What CloudSecure Graph does](#what-cloudsecure-graph-does)
- [Key features](#key-features)
- [Architecture](#architecture)
- [End-to-end pipeline](#end-to-end-pipeline)
- [How findings are normalized](#how-findings-are-normalized)
- [How code-to-cloud matching works](#how-code-to-cloud-matching-works)
- [How finding correlation works](#how-finding-correlation-works)
- [How risk is prioritized](#how-risk-is-prioritized)
- [How severity is assigned](#how-severity-is-assigned)
- [Dashboard](#dashboard)
- [Repository structure](#repository-structure)
- [Tech stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Detailed runbook](#detailed-runbook)
- [API surface](#api-surface)
- [Demo scenario](#demo-scenario)
- [Data model](#data-model)
- [Security and cost notes](#security-and-cost-notes)
- [Current status](#current-status)
- [Roadmap](#roadmap)
- [Why this project stands out](#why-this-project-stands-out)
- [License](#license)

---

## Why this project exists

Most student cloud security projects stop at one of these levels:

- run a scanner and show a report
- collect findings in a table
- build a dashboard without real correlation
- create architecture diagrams without working data flow

CloudSecure Graph was built to go further.

The core design principle is:

> **Scanners produce evidence. The platform produces context.**

That context is created by combining:

- **IaC findings** from Terraform scanners
- **live cloud findings** from AWS posture scanning
- **custom IAM privilege-escalation findings**
- **real AWS assets and identities**
- **AWS control-plane activity events**
- **code-to-cloud matching**
- **finding correlations**
- **ranked attack paths**

The result is a platform that behaves more like a real security product than a scanner wrapper.

---

## What CloudSecure Graph does

CloudSecure Graph is an **AWS-first security correlation platform** that:

1. scans Terraform code for misconfigurations  
2. scans the live AWS environment for posture issues  
3. analyzes IAM permissions for privilege-escalation paths  
4. captures risky AWS control-plane activity  
5. normalizes all signals into one shared `Finding` model  
6. syncs real AWS assets and identities into PostgreSQL  
7. matches Terraform findings to real deployed AWS resources  
8. correlates IaC and cloud findings on the same asset  
9. computes **ranked attack paths** with risk scores, evidence, and remediation  
10. displays everything in a single analyst dashboard

---

## Key features

### Multi-source finding ingestion
- Checkov for Terraform/IaC misconfigurations
- Trivy Config for Terraform/IaC misconfigurations
- Trivy Secrets for secret exposure detection
- Prowler for live AWS posture findings
- Custom IAM parser for AWS privilege-escalation logic
- Runtime monitor for near-real-time AWS control-plane events

### Unified finding model
All sources are normalized into a single schema so the platform can reason across them consistently.

### Real AWS inventory awareness
The platform syncs:
- S3 buckets
- security groups
- IAM roles
- identity metadata
- asset tags and properties

### Code-to-cloud matching
IaC findings are linked to real AWS resources using:
1. exact `iac_address` tag match  
2. `tf_resource_type` + `tf_resource_name` match  
3. fuzzy fallback as a last resort

### Cross-layer correlation
CloudSecure Graph correlates:
- code findings
- live cloud findings
- matched real assets

This allows the platform to prove that an insecure Terraform object corresponds to an insecure real AWS resource.

### Attack path engine
Instead of stopping at “these findings are related,” the platform produces:
- ranked attack paths
- risk scores
- severity
- evidence
- remediation guidance

### Runtime activity monitoring
AWS-native monitoring pipeline:
- CloudTrail
- EventBridge
- Lambda
- S3 alerts bucket
- local sync worker
- normalized runtime findings in the same platform

### Analyst dashboard
Streamlit dashboard with:
- Overview
- Findings
- Assets
- Identities
- Matches
- Correlations
- Attack Paths
- Runtime Alerts

---

## Architecture

```mermaid
flowchart LR
    subgraph Code["Infrastructure as Code"]
        TF["Terraform AWS Demo Lab"]
        CK["Checkov"]
        TV["Trivy Config / Secrets"]
    end

    subgraph Cloud["Live AWS Environment"]
        AWS["AWS Account / Demo Lab"]
        PR["Prowler"]
        CT["CloudTrail"]
        EB["EventBridge"]
        LM["Lambda"]
        S3A["Runtime Alerts S3 Bucket"]
    end

    subgraph Core["CloudSecure Graph Core"]
        API["FastAPI Backend"]
        PG["PostgreSQL"]
        NORM["Adapters + Normalizer"]
        SYNC["AWS Sync Worker"]
        MATCH["Matcher"]
        CORR["Correlator"]
        PATH["Attack Path Engine"]
        IAM["Custom IAM Parser"]
        RTS["Runtime Alert Sync"]
    end

    subgraph UI["Dashboard"]
        ST["Streamlit Dashboard"]
    end

    TF --> CK
    TF --> TV
    CK -->|JSON| API
    TV -->|JSON| API

    AWS --> PR
    PR -->|OCSF JSON| API

    AWS --> SYNC
    SYNC --> PG

    IAM -->|Normalized Findings| API

    CT --> EB --> LM --> S3A
    S3A --> RTS --> API

    API --> NORM --> PG
    PG --> MATCH --> PG
    PG --> CORR --> PG
    PG --> PATH --> PG

    ST --> API
