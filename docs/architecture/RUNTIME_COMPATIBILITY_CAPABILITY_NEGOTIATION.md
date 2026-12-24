# OpenEvo Architecture Note: Runtime Compatibility, Capability Negotiation & Safe Fallback

**Status:** Reference principle / design input  
**Date:** 2026-12-24  
**Implementation status:** NOT AUTHORIZED BY THIS DOCUMENT  
**Scope:** OpenEvo Core, model-provider adapters, local runtimes, tools, execution environments, and future desktop/CLI integrations.

## 1. Purpose

Record a general architecture lesson from Windows on ARM and its x86/x64 Prism emulation layer:

**A compatibility engine must not be treated as a universal solution for every runtime, dependency, hardware feature, or execution environment.**

The lesson is not that Prism is inherently unsuccessful. Dynamic binary translation can provide valuable compatibility for supported user-mode applications. The broader lesson is that instruction translation alone cannot guarantee complete platform compatibility when applications also depend on drivers, operating-system APIs, hardware acceleration, native extensions, security components, or undocumented behavior.

OpenEvo should apply this lesson to model providers, inference runtimes, tools, agents, plugins, operating systems, and deployment targets.

## 2. Preserve OpenEvo's Core Identity

This note extends OpenEvo's existing direction; it does not replace its Core Identity, Core API, policy boundaries, or existing architecture.

- Preserve the OpenEvo Core and its established identity.
- Treat OpenBot and OpenMausBot as reference examples and knowledge inputs, not replacement foundations.
- Reuse suitable patterns only after evaluating them against OpenEvo's own requirements.
- Keep provider/runtime-specific behavior behind explicit adapters and contracts.
- No adapter, compatibility layer, model, or external project may bypass the ToolPolicyEngine, ApprovalGate, data-sovereignty rules, or other applicable Core controls.

Guiding principle: **Preserve the Core. Evolve the Architecture.**

## 3. Why Compatibility Layers Have Limits

Compatibility is multi-dimensional. A system may translate one layer successfully while remaining incompatible at another.

Relevant dimensions include:

1. **Instruction / execution compatibility:** CPU architecture, instruction-set extensions, binary formats, JIT/AOT behavior, and runtime assumptions.
2. **Operating-system API compatibility:** system calls, libraries, ABI, process model, filesystem behavior, permissions, and environment variables.
3. **Native dependency compatibility:** native modules, FFI bindings, compiled extensions, shared libraries, and version-specific dependencies.
4. **Hardware capability compatibility:** GPU/NPU access, acceleration APIs, memory limits, device drivers, and hardware-specific kernels.
5. **Tool and integration compatibility:** external executables, plugins, browser automation, desktop control, network access, and service permissions.
6. **Security compatibility:** identity, privilege boundaries, sandboxing, signing, anti-tamper controls, and policy enforcement.
7. **Behavioral compatibility:** timing, concurrency, streaming semantics, cancellation, context limits, structured output, and error behavior.

A successful startup or a passing happy-path test proves only the tested path. It does not establish compatibility across all dimensions.

## 4. OpenEvo Design Principles

### 4.1 Capability Detection Before Execution

Before selecting a model, provider, tool, or runtime, OpenEvo should obtain a capability description where feasible.

A capability profile may describe:

- model and runtime identity/version;
- supported input/output modalities;
- context and output limits;
- tool/function calling and structured-output support;
- streaming, cancellation, and timeout behavior;
- local/remote execution location;
- GPU/NPU or other acceleration availability;
- native dependency and operating-system requirements;
- data classification and permitted egress;
- known limitations and unsupported features.

Capabilities must be based on explicit provider/runtime metadata or verified probes. Do not infer support merely from a product name or a successful connection.

### 4.2 Contract-Based Adapters

Use provider- and runtime-specific adapters behind stable OpenEvo contracts. An adapter must declare what it supports and how it maps OpenEvo semantics to the underlying runtime.

Adapters must not silently:
- drop unsupported parameters;
- weaken safety or approval requirements;
- change data residency or send data to a different provider;
- reinterpret a failed operation as success;
- alter tool permissions;
- conceal degraded output or incomplete results.

Where exact semantic equivalence is unavailable, return an explicit unsupported/degraded capability result.

### 4.3 Layered Compatibility, Not One Universal Emulator

Use the narrowest suitable compatibility mechanism for each problem:

- native implementation when supported;
- provider/runtime adapter for API and semantic differences;
- compatibility shim for well-understood, bounded API differences;
- isolated worker/container for dependency or process isolation;
- VM or remote execution only when the workload genuinely requires another operating-system or architecture environment and policy permits it.

Do not attempt to emulate privileged kernel behavior inside an ordinary user-space adapter. Hardware drivers and privileged components require supported native drivers or a separately governed execution environment.

### 4.4 Explicit Fallback Policy

Fallback is a policy decision, not an automatic attempt to make every task run somewhere.

A fallback decision must consider:
- task and data classification;
- approved execution locations and providers;
- capability requirements;
- security and tool permissions;
- output/behavioral equivalence;
- cost and resource limits;
- user or administrator authorization.

If a fallback changes provider, runtime, data location, modality, security boundary, or material behavior, OpenEvo must disclose the change and obtain authorization where policy requires it. No silent cloud fallback or unauthorized data egress is permitted.

### 4.5 Isolation and Blast-Radius Control

Treat each provider, runtime, tool, plugin, and worker as a bounded execution boundary.

- Apply least privilege and scoped credentials.
- Keep model inference separate from privileged tool execution.
- Run untrusted code and native dependencies in disposable or isolated environments.
- Enforce network egress and filesystem access policy.
- Keep secrets outside prompts, model context, logs, and untrusted execution environments.
- Require approval gates for high-impact actions.
- Ensure a failing or compromised adapter cannot bypass Core policy or gain unrestricted access to other adapters.

### 4.6 Observability and Anomaly Detection

Record expected behavior and investigate meaningful deviations, not only explicit errors.

Useful signals include:
- latency and time-to-first-token changes;
- token throughput and unexpected token consumption;
- CPU, memory, GPU/NPU, and process behavior;
- unexpected network destinations or data transfer;
- tool invocation frequency and permission changes;
- retries, timeouts, fallback frequency, and degraded responses;
- provider/runtime version or capability changes.

A performance anomaly is an investigation signal, not proof of compromise. Preserve enough telemetry to compare behavior while respecting privacy and data-minimization rules.

## 5. Required Compatibility Test Matrix

Before declaring an adapter or runtime compatible, test the applicable dimensions rather than only checking that it starts.

| Dimension | Example verification |
|---|---|
| Basic execution | Initialize, generate, stream, cancel, and close |
| Capability declaration | Supported and unsupported features reported accurately |
| API semantics | Parameters, structured output, tool calls, and errors |
| Dependencies | Native modules, shared libraries, version constraints |
| Resource behavior | CPU, memory, accelerator use, context limits |
| Failure behavior | Timeout, unavailable runtime, malformed response |
| Fallback | Explicitly authorized and correctly disclosed |
| Privacy | No unauthorized prompt, log, or artifact egress |
| Security | Credential scope, sandbox, filesystem and network restrictions |
| Observability | Baseline metrics and anomaly signals available |

Test results must identify the exact adapter/runtime version, environment, configuration, and evidence. Compatibility claims must state their tested scope and known limitations.

## 6. Relationship to Existing OpenEvo Architecture

This direction should align with, not duplicate or bypass, existing architecture principles:

- **Provider-Agnostic Core API:** applications should not bind directly to one model/provider.
- **Model/Runtime Registry:** track identity, version, declared capabilities, health, and policy eligibility.
- **Routing / ModelOps:** select only among eligible candidates based on capability, policy, health, quota, cost, and data quality.
- **Data Sovereignty & Model Execution Policy:** controls execution location and data egress; compatibility fallback cannot override it.
- **ToolPolicyEngine and ApprovalGate:** remain mandatory enforcement boundaries for tool and action execution.
- **Independent QC:** verify adapter behavior, negative paths, and evidence; implementation agents do not certify their own work.
- **Local-First:** local execution is a first-class mode, not an automatic substitute that silently changes task quality or policy.

## 7. Decision Rules

1. Prefer native support when it is stable, secure, and available.
2. Use an adapter when differences can be represented by a clear contract.
3. Use a shim only for bounded, testable compatibility gaps.
4. Use isolation when dependencies or execution behavior cannot be safely shared.
5. Use VM or remote execution only when justified and explicitly permitted.
6. If required capability is absent, report the limitation rather than pretending compatibility.
7. If policy or capability cannot be verified, fail closed.
8. Never sacrifice OpenEvo's privacy, safety, or approval boundaries to improve apparent compatibility.

## 8. Non-Goals

This note does not select a specific model, provider, runtime, emulator, VM technology, operating system, or hardware vendor. It does not authorize a new compatibility subsystem, runtime rewrite, cloud integration, remote execution, or implementation changes.

The Windows on ARM / Prism case is a reference lesson, not a claim that OpenEvo should reproduce Microsoft's implementation or that all Prism compatibility gaps are permanent.

## 9. Governance

This is a design reference to be evaluated against OpenEvo's existing Core and roadmap. Any implementation proposal must identify the affected contracts, capability model, policy boundaries, test matrix, and migration impact before authorization.

**Governance statement:** Reference Knowledge Only — Does Not Authorize Implementation.
