# Chapter 52: DevSecOps

*Part 9 · Security*

![DevSecOps diagram](../../assets/diagrams/052-devsecops.svg)

## Overview

DevSecOps integrates security practices into every phase of the software development lifecycle, rather than treating security as a final gate before release. Security is "shifted left" — automated scanning, policy enforcement, and vulnerability detection happen in the CI/CD pipeline alongside building and testing. The goal is to find and fix security issues in minutes (during development) rather than weeks (during a security review after code is complete).

## Analogy

> Building a house with a structural engineer on-site every day (DevSecOps) vs. hiring one to inspect the finished house and finding the foundation is cracked (traditional security review).

## Key Points

- Shift-left: security testing starts at code commit — SAST (static analysis) scans code for vulnerabilities before it even runs
- DAST (dynamic analysis): automated tools attack the running application to find injection, XSS, and auth bypass vulnerabilities
- Dependency scanning: tools like Snyk or Dependabot flag known CVEs in third-party libraries and auto-create upgrade PRs
- Infrastructure as Code scanning: tools like Checkov and tfsec validate Terraform/CloudFormation for misconfigurations (open S3 buckets, overly permissive IAM)
- Container image scanning: scan Docker images for OS-level vulnerabilities before they reach production (Trivy, ECR scanning)
- Security as code: policies are version-controlled, testable, and enforced automatically — no manual checklists or tribal knowledge

---

[← API Security](051-api-security.md) · [Contents](../../README.md#contents) · [Zero Trust Architecture →](053-zero-trust-architecture.md)
