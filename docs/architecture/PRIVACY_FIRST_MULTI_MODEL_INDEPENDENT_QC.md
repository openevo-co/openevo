# OpenEvo Architecture Principle: Privacy-First Multi-Model Independent QC

**Status:** Architecture principle / design direction  
**Scope:** OpenEvo CLI and future OpenEvo products  
**Implementation status:** Not implemented by this document  
**Default execution posture:** Local-First, with Cloud execution disabled unless explicitly authorized

## 1. Purpose

OpenEvo should support independent quality control (QC) using multiple models, including locally hosted models and models from different providers. QC must be meaningfully independent from the agent or model that produced the implementation.

The purpose is not merely to obtain a majority vote. It is to create a traceable engineering verification process in which reviewers inspect source changes, requirements, test evidence, runtime behavior, and failure paths from distinct perspectives.

## 2. Privacy and Data Sovereignty First

Business confidentiality and control of intellectual property take precedence over convenience, model availability, latency, or API cost.

The default policy is **Local-Only** for private company data. A task must not be routed to a cloud model merely because a local model is unavailable, less capable, overloaded, or unable to complete it.

Cloud execution is an optional capability and requires explicit authorization under the organization’s policy. There must be no silent fallback, automatic escalation, or automatic transmission of prompts, source code, diffs, logs, stack traces, schemas, credentials, or other potentially sensitive context to an external provider.

## 3. Supported Deployment Modes

OpenEvo should be architected to support these modes:

1. **Local-Only:** All model inference and QC processing occur on local devices or infrastructure controlled by the organization.
2. **Private Infrastructure:** Models run on organization-controlled servers, GPU clusters, or private environments.
3. **Hybrid:** Local and cloud models may be combined only where an explicit policy permits the particular data classification, provider, region, and task.
4. **Cloud-Only:** Tasks are processed by external providers only when selected and authorized by the organization.

The product default should be Local-Only or the organization’s explicitly configured private environment. Hybrid and Cloud-Only must never be assumed to be acceptable defaults.

## 4. Data Classification and Egress Enforcement

OpenEvo should provide policy controls for classifying information. A suggested baseline is:

- **Public:** External processing may be allowed by policy.
- **Internal:** External processing is restricted and requires policy authorization.
- **Confidential:** Local/private processing by default; external transfer prohibited unless specifically authorized.
- **Restricted:** Processing only in explicitly approved, organization-controlled environments.

Classification must cover more than source-code files. Prompts, model context, filenames, repository metadata, database schemas, test fixtures, logs, traces, error messages, embeddings, summaries, and derived artifacts can disclose sensitive information.

A Data Sovereignty & Model Execution Policy component should enforce:
- permitted execution locations for each data class and task;
- approved model providers, model identities, endpoints, and regions;
- explicit authorization for any external data transfer;
- fail-closed behavior when policy cannot be evaluated;
- prevention of silent cloud fallback or escalation;
- auditable records of authorization, destination, data category, and transfer metadata.

Redaction or summarization must not be treated as automatically safe. It requires policy approval and appropriate validation.

## 5. Multi-Model Independent QC

OpenEvo should support multiple independent reviewer roles, for example:

- **Security Reviewer:** authentication, authorization, secrets, injection, data exposure, and threat paths.
- **Architecture Reviewer:** service boundaries, data flows, schema integrity, compatibility, and operational design.
- **Code Reviewer:** implementation logic, error handling, maintainability, and regression risks.
- **Adversarial Reviewer:** attempts to falsify implementation claims and identify negative paths, race conditions, and failure modes.
- **Evidence Auditor:** checks whether claimed tests and results actually support the claimed conclusions.

Reviewers should receive requirements, acceptance criteria, relevant source changes, and evidence needed for their scope. Where practical, reviewers should begin independently and should not be primed with the implementer’s conclusions or other reviewers’ findings before their initial assessment.

Model diversity may reduce correlated blind spots, but multiple models do not guarantee correctness or independence. Preserve dissenting findings; do not convert consensus or majority vote into proof.

## 6. Separation of Duties and Evidence

- The implementation agent must not certify its own work.
- QC reviewers should be read-only by default and must not modify the artifact they are reviewing.
- Findings must reference concrete evidence such as file paths, line ranges, commit identifiers, test output, or runtime observations.
- Distinguish **Source Review**, **Runtime Test**, and **Production Verification**. One does not imply the others.
- A model must never claim a test was executed unless an authorized test runner produced the evidence.
- Test results, logs, and artifacts must be attributable to a specific code revision and execution environment.
- Conflicting findings and unresolved uncertainty must remain visible.
- Critical findings and production-impacting decisions require an authorized human decision.

Suggested verdicts: **PASS**, **CONDITIONAL**, and **NOT ACCEPTED**. A verdict must state its evidence basis, scope, limitations, and unresolved findings.

## 7. Fail-Closed Rules

OpenEvo must fail closed when:
- data classification is missing or ambiguous;
- execution location or provider is not authorized;
- an external transfer would violate policy;
- evidence cannot be attributed to the reviewed revision;
- a required test or verification step did not run;
- a reviewer cannot access sufficient evidence to make a justified claim.

Failure to verify is not a PASS. Model unavailability must not weaken privacy policy or acceptance criteria.

## 8. Architectural Direction

Design OpenEvo to be:
- **Provider-Agnostic:** providers and local runtimes are adapters, not hard-coded architectural dependencies.
- **Local-First:** local execution is a first-class path, not merely an emergency cost-saving fallback.
- **Private-Infrastructure Ready:** support organization-controlled model serving and orchestration.
- **Policy-Enforced:** execution and data-egress decisions are governed centrally and fail closed.
- **Evidence-Driven:** QC decisions are traceable and reproducible to the extent supported by the execution environment.
- **Human-Governed:** models assist verification; they do not silently assume final authority.

## 9. Non-Goals and Cautions

This principle does not mandate a particular model, provider, hardware configuration, or fixed number of reviewers. It does not assert that local models are inherently more accurate or secure. Local deployment still requires endpoint security, access control, patching, logging policy, model supply-chain review, and protection of local artifacts.

Hybrid execution is a deployment option, not a cost-optimization target. Confidentiality requirements may justify additional hardware and operating costs.

## 10. Core Governance Principles

1. No Self-Certification.
2. No Evidence, No PASS.
3. No Silent Scope Reduction.
4. No Unauthorized Data Egress.
5. No Silent Cloud Fallback.
6. Independent Review by Default.
7. Preserve Conflicting Findings.
8. Human Authorization for Critical Decisions.

---
This document records architectural direction only. It does not authorize implementation, external data transfer, production changes, or deployment.
