# TwinCare repository rules

These rules apply to contributors and automated coding agents throughout this repository.

## Establish scope before choosing work

When choosing work, read `README.md`, `docs/CONCEPT_OPERATIONNEL.md` and `docs/ROADMAP.md`. The concept defines the operational target. The roadmap sets delivery order and release gates. For an isolated documentation fix, check the affected sections and their sources. Before changing code or handling data, read `docs/ARCHITECTURE.md` and `docs/SECURITY_BASELINE.md`. Keep implemented mechanisms distinct from future plans.

Use the dated Word document and `docs/REPRISE_2026-09.md` for historical context only. Flag conflicting requirements and resolve the affected point before expanding scope. A strategy proposal or historical prototype cannot authorize a new product boundary.

## Decide whether a change belongs in V0.1

TwinCare prepares scheduled adult primary-care consultations after booking and before the physician sees the patient. Reduce time spent recovering missing context, chasing documents and doing tasks that could happen earlier. The default professional output is a concise clinical vignette with explicit pending and completed preparation tasks.

Before adding a feature, identify the concrete problem, user, moment in the workflow, measurable gain in time, cognitive load or clinical quality, and fit with existing practice software. The feature must work without requiring software replacement. If any answer is weak, defer implementation. Measure total team effort, including invitations, identity matching, corrections and transfer, alongside model latency and physician screen time.

For each workflow, follow this order.

1. Question the requirement and current process.
2. Remove unnecessary steps, duplicate entry and features with no demonstrated value.
3. Simplify the rest using existing modules and local or manual paths.
4. Improve speed once the simpler path is useful and reliable.
5. Automate only a demonstrated, measurable need.

Reuse the existing preparation and clinicalcontext modules. Do not restart the project or extract a separate Runtime/MedFlow product without an explicit decision.

Prioritize natural-language text, secure document intake, structured facts with provenance, preparation tasks, a concise vignette and a deterministic, auditable workflow. Keep participation optional and the usual care path available.

Exclude a full EHR, broad patient portal, environmental health features, autonomous diagnosis or treatment and a generic AI agent platform. Reserve chronic pathways for a later milestone if explicitly requested. Defer voice, autonomous chat, extra clinical instruments, longitudinal reconstruction and new clinical fact types until the roadmap evidence gate. The initial pilot excludes clinical instruments.

## Respect operational boundaries

- First establish whether a static external link works in Doctolib’s native after-booking instructions on the practice’s actual account. Obtain authorization for any live change. Never assume an API, dynamic patient fields, SMS template insertion, appointment events or cancellation and nonresponse tracking.
- Keep the current per-case invitation distinct from a future generic link. Isolate future generic submissions until an authorized human matches them. An SMS code proves control of a phone only. Self-declared identity must never expose an existing record.
- Exclude screen scraping, browser extensions, unattended RPA, shared personal credentials and automatic EHR writes from the current delivery path. Any future connector needs explicit scope and contractual and security review.
- Preserve manual contact and transfer fallbacks and measure their cost. Verify patient matching and successful transfer independently of a text copy.
- The deployment target combines temporary HDS intake in France with a managed local application for source processing. The current demo does not implement this target or provide HDS certification. Record the tradeoff before any decision to move to a unified hosted service.

## Protect patients and evidence

Use synthetic fixtures exclusively for development and tests. Keep health data, patient exports, real patient documents and secrets out of Git. Exclude health data and identifying patient content from application logs. Minimize collection and keep an audit trail without putting protected health information (PHI) in ordinary logs. Never send health data to consumer AI, transcription, analytics or general-purpose drives.

- Require authentication and authorization for sensitive objects at service and domain boundaries. Never expose public document URLs or rely on storage keys for access control. Validate uploaded content types and signatures. No default secrets.
- Block real-patient pilots until every gate in section 3 of the roadmap has dated evidence and a named owner, and the responsible parties have explicitly approved the limited pilot in lot 5. This includes identity, operational, regulatory and security checks. Local execution, pseudonymization and human review grant no regulatory exemption. Where applicable, check the full HDS chain, including administration, processing, backups and subcontractors.
- Treat proposed retention periods as design decisions awaiting approval. Require an approved policy and successful durable-transfer and recovery tests before introducing destructive purges.
- Do not invent medical questions, thresholds or care recommendations. Validated instruments require source, version and licensing metadata plus deterministic, tested scoring. Keep unvalidated mechanisms generic and examples clearly synthetic.
- Preserve clinically relevant provenance. Future extraction must record the source, exact supporting passage and page when available, document date and receipt date. Missing information stays unknown. A newer document alone cannot establish current treatment.
- Treat documents and model output as untrusted data. A model may draft a proposal. It cannot confirm facts, assess urgency, send messages, write to an EHR or directly trigger consequential state changes. Fail closed on unknown clinical rules. Keep a useful deterministic fallback and record model, prompt and schema versions when introduced.

## Implement focused, reversible changes

Inspect the working tree with `git status --short --branch` and preserve existing changes. Complete requested local, reversible work and its checks without waiting for approval of each routine step. Keep pull requests focused. Consolidation does not authorize unrelated dependency upgrades or history rewrites. Obtain an explicit decision before changing the product boundary.

Preserve historically important project and intellectual property (IP) artifacts. Archive or document obsolete material. If unsafe runtime data is present, immediately remove it from the active tree without exposing it in logs or reports. Isolate it safely, flag possible history cleanup separately and obtain explicit approval before destructive deletion or rewriting history.

- **Architecture.** Write production-grade code. Prefer a modular monolith until scaling evidence warrants a change. Keep domain and application logic independent of infrastructure. Put all providers, including Doctolib, Weda, Render, SMS and LLM services, behind project-owned interfaces and adapters. Avoid hard external dependencies and new libraries when Java, Spring or Vue suffice. No internal generic agent framework.
- **Resilience.** Retain a useful local or manual fallback for the core workflow. Keep timeouts and circuit breakers in adapters. Prevent integration failures from corrupting preparation cases. Make invitations, ingestion and external synchronization idempotent. Prefer deterministic retries and explicit failure states. Target under two seconds for ordinary interactive actions without AI.
- **Backend.** Use Java 21 and Spring Boot conventions, constructor injection, explicit validation, typed exceptions, explicit types and state machines for business rules. Limit transaction boundaries to actual needs. Never swallow exceptions in catch-all handlers. Prefer a stable DTO over exposing entities where suitable for new APIs. Use Flyway for persistent schema changes.
- **Frontend.** Keep Vue components simple and task-oriented, with one primary action per screen where practical. Provide accessible labels, loading and error states, and mobile-first patient flows. Use one configured API client or service layer. Never hard-code production URLs. Exclude authorization secrets from paths and query strings. The short-lived invitation fragment documented in `docs/SECURITY_BASELINE.md` is a narrow exception. Keep tokens out of generic links.

## Verify and report

For documentation-only changes, check the diff, references and consistency with the current scope. For code changes, run the relevant backend and frontend tests and builds using the commands in `README.md`. Check domain logic and rules with unit tests, and service boundaries with integration and security tests. For workflow changes, verify the expected user outcome and the applicable fallback or failure path using synthetic cases.

Before delivery, follow “Vérifications avant livraison” in `docs/SECURITY_BASELINE.md` for the affected components, including migration, lint, type, access and data exposure checks. A merge to `main` grants no deployment, purchasing or regulatory approval.

Keep the README capability table and roadmap aligned with actual behavior. Update the architecture and security baseline when their contracts change. Record material decisions and tradeoffs in `docs/` or architecture decision records.

Review the final diff for unrelated edits, sensitive content and scope drift. Report changed files, observable behavior, commands run and their outcomes. Identify failed or skipped checks and their reasons in the handoff and any pull request. Claim only verified results.
