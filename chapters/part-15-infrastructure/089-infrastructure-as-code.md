# Chapter 89: Infrastructure as Code

*Part 15 · Infrastructure*

![Infrastructure as Code diagram](../../assets/diagrams/089-infrastructure-as-code.svg)

## Overview

Infrastructure as Code (IaC) is an IT infrastructure management process that applies DevOps software development best practices — version control, code review, testing, and CI/CD — to the management of cloud infrastructure resources. Instead of manually clicking through consoles or running ad-hoc scripts, you define your entire infrastructure in declarative configuration files that are reproducible, testable, and auditable.

## Analogy

> A recipe for building a kitchen — instead of remembering how you set it up last time, you follow the exact same recipe every time and get identical results.

## Key Points

- Declarative tools (Terraform, CloudFormation, CDK) describe the desired end state — the tool figures out what to change
- Version control: infrastructure changes go through code review and git history, just like application code
- Reproducibility: spin up identical environments (dev, staging, prod) from the same templates in minutes
- Drift detection: compare actual infrastructure against the code definition to find manual changes
- Automated testing: validate templates before applying (linting, policy checks, plan/preview)
- Disaster recovery: rebuild entire infrastructure from code in a new region within hours, not weeks

---

[← Canary Deployment](088-canary-deployment.md) · [Contents](../../README.md#contents) · [Infrastructure as a Service (IaaS) →](090-infrastructure-as-a-service-iaas.md)
