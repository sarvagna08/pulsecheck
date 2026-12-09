# PulseCheck — Cloud-Native Uptime & SLO Monitoring Platform

![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-20_LTS-339933?logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-ECS_%7C_RDS_%7C_SNS-232F3E?logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Alpine-2496ED?logo=docker&logoColor=white)

**PulseCheck** is a cloud-native synthetic monitoring and Service Level Objective (SLO) tracking platform. It continuously probes external HTTP/HTTPS endpoints, records round-trip response latencies in PostgreSQL, computes rolling availability and error budgets (`p50`, `p95`, `p99`), and triggers automated state-machine alerts via **AWS SNS**.

---

## System Architecture

```mermaid
flowchart TB
    subgraph External["External Targets & Operators"]
        Targets["Target HTTP/HTTPS Endpoints"]
        Clients["API Clients / k6 Load Generator"]
        AlertsOut["Email / Webhook Subscribers"]
    end

    subgraph CICD["Keyless CI/CD Pipeline"]
        GHA["GitHub Actions Workflow"]
        OIDC["AWS IAM OIDC Provider"]
        ECR["Amazon ECR Registry"]
    end

    subgraph AWS["AWS VPC (ap-southeast-2)"]
        subgraph Public["Public Subnets"]
            ALB["Application Load Balancer"]
        end

        subgraph Private["Private Subnets"]
            subgraph ECS["ECS Fargate Service"]
                API["REST API (Fastify / Node.js)"]
                Worker["Synthetic Probe Worker"]
                SLO["SLO & Error Budget Engine"]
            end
            RDS[("Amazon RDS PostgreSQL 16")]
        end

        SNS["AWS SNS Alert Topic"]
    end

    GHA -- "1. Short-lived STS Token" --> OIDC
    GHA -- "2. Push Multi-Stage Alpine Image" --> ECR
    ECR -- "3. Pull Container Image" --> ECS

    Clients -- "HTTPS Requests" --> ALB
    ALB --> API
    API <--> RDS

    Worker -- "Concurrent HTTP Checks (AbortController)" --> Targets
    Worker -- "Batch Insert Probe Logs" --> RDS
    SLO -- "Evaluate 99.9% SLO & p95/p99" --> RDS
    SLO -- "State Transition (HEALTHY → DOWN)" --> SNS
    SNS -- "Incident Notification" --> AlertsOut