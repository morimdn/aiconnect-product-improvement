# AI Connect — Integration Readiness
**Product improvement proposal | Mirmorsal Madani | 29 December 2026**

## Decision
Propose a lightweight, actionable integration readiness view for site owners. First align with the existing #1787 discussion and maintainers rather than submit a duplicate feature request. The attached standalone HTML is a high-fidelity interaction concept with simulated scenarios, not a verified integration or a production implementation.

## Evidence and problem
- On 29 December, our AI-assisted review inspected the public homepage section "Add an AI feature with a few lines of code": `new AiConnect()` is shown without a site key. The React quickstart (SDK 0.1.30) explains how to set the public key (including `VITE_TENSORPASS_SITE_KEY`). A wallet-based integration can still work without it, but key-dependent features are not enabled.
- [Issue #1787](https://github.com/tensorpass/aiconnect/issues/1787) reports missing site keys in 45 of 77 surveyed integrations and describes ambiguity between the absence of a loaded key and pending domain verification. This is a contributor's reported statistic, not independently measured by us.
- Related: [#1533](https://github.com/tensorpass/aiconnect/issues/1533) concerns the JavaScript quickstart; [#2047](https://github.com/tensorpass/aiconnect/issues/2047) suggests troubleshooting guidance. [#2039](https://github.com/tensorpass/aiconnect/issues/2039) concerns the mismatch between an initial free-answer promise and actual availability. We reproduced the latter in an automated browser; automation restrictions may explain refusal, so this is not evidence that free responses fail for typical users.
- The homepage and wallet website are not contained in the public SDK repository. Maintainer approval and access to actual diagnostic signals are prerequisites.

## Target persona and job to be done
A site owner or developer installing AI Connect wants to understand what is configured, distinguish missing prerequisites, correct the first blocking issue, then validate a successful first visitor answer. Avoid making an optional configuration look mandatory.

## Hypothesis
If integration readiness distinguishes client installation, site-key presence, domain-verification status and optional MCP availability, and offers the next relevant repair, more intending integrators will reach first successful answer with less troubleshooting. This is a hypothesis; impact and implementation feasibility are unmeasured.

## MVP
- Show separate checks for SDK load, site-key configuration, domain verification for Explore, and MCP readiness when MCP is configured.
- Support Ready, Action required, Unavailable, Not configured, and Unknown/Not checked for live implementation.
- Distinguish an intentional wallet-only mode from an unintended missing key.
- Show capability impact, direct official guidance and a copyable public-placeholder setup snippet.
- Show one next action, prioritized by requested capability; do not claim first-answer activation until a real successful response.
- Do not require additional collection of credentials, messages, AI responses or customer data. A real diagnostics service should use existing first-party, authorized signals if feasible.
- Out of scope: new provider integration, backend redesign, SDK public API change, new analytics without privacy review, or promises of guaranteed free answers.

## Acceptance criteria
1. If SDK presence is confirmed but no site key is detected, the UI describes key-dependent capabilities as unavailable/not enabled, does not claim that chat itself is broken, and links to setup.
2. If a valid site key is loaded but Explore domain verification is pending, the UI distinguishes it from missing key and does not block wallet chat.
3. When MCP is not configured, display Not configured and do not treat it as a failure. When configured and availability is confirmed unavailable, show corrective guidance; do not claim an unsupported result if the endpoint cannot be checked.
4. Unknown evidence is surfaced as Unknown, never guessed as Ready. Free-answer eligibility is conditional, not a guarantee based on key presence.
5. The readiness view is keyboard-accessible and responsive, with text labels alongside status colors. Copyable examples contain only placeholders.
6. Verify all configured steps and perform a first-answer smoke test before reporting successful activation. Until then, explicitly show that the interaction test is pending.
7. No private diagnostic data, provider credentials or content is collected or exposed by the UI.

## Product metrics — proposed, not measured
- Primary: first-successful-answer activation rate among eligible consenting integrations, with a defined cohort and time window.
- Secondary: median time from first installation to first successful answer; share of key-required installs with a configured key; setup/verification support ticket rate.
- Guardrails: support burden, diagnostic false-positive/negative rate, privacy impact.
- Validate with a small usability test (owner diagnoses missing key vs pending verification), baseline metrics if available, then a controlled rollout under maintainer direction. No percentage uplift promised.

## Design and engineering tradeoffs
Prefer one progressive readiness panel, not a second onboarding wizard. The prototype deliberately contains only sample data. A real system may not possess enough evidence to verify deployment, eligibility or MCP state; use unknown and an authorized verification path. The current issue proposes related signals and a server-side distinction: align scope with its author and maintainers before coding.

## Codex implementation brief — only after maintainer alignment
Implement a focused, visually distinct readiness component in the appropriate authorized project/branch using the existing React/TypeScript stack and established design tokens. Read CONTRIBUTING.md and AGENTS.md first. Review #1787, #1533 and related open PRs; do not duplicate or claim another contributor's work. Confirm the production interface and approved diagnostic data contract before changing code. Model diagnostic checks as tagged states and derive the next action; keep mock/demo diagnostics separated from any real implementation. Provide fixtures for missing key, pending verification, optional MCP disabled, MCP unavailable, unknown checks and ready configuration. Add unit tests for status derivation and component/browser tests for the transitions. Verify keyboard interaction, responsive layout, lint, typecheck, build and test using the repository's supported runtime. Keep public API untouched unless maintainers explicitly approve; do not use real account keys or expose message content. Do not merge/deploy. Report test commands and outcomes, any unverified behavior, and the exact AI models used.

## Sources
- https://tensorpass.app/
- https://tensorpass.app/docs/quickstart/react
- https://github.com/tensorpass/aiconnect/blob/main/CONTRIBUTING.md
- https://github.com/tensorpass/aiconnect/issues/1787
- https://github.com/tensorpass/aiconnect/issues/1533
- https://github.com/tensorpass/aiconnect/issues/2047
- https://github.com/tensorpass/aiconnect/issues/2039

AI assistance: GPT-6.2: supported public product review, structured the proposal, wrote the prototype and its checks. No production implementation or upstream submission is claimed.
