# AI Connect — Integration Readiness

**Independent product improvement proposal by Mirmorsal Madani ([@morimdn](https://github.com/morimdn)).**

AI Connect lets websites offer AI-powered experiences using visitors' own AI accounts. This concept focuses on an opportunity to make installation and activation easier for site owners, using the existing [AI Connect issue #1787](https://github.com/tensorpass/aiconnect/issues/1787) as a starting point for discussion.

## Deliverables

- [Interactive HTML prototype](index.html) — download and open locally in any modern browser; no setup, dependency, key or server required.
- [Mini PRD and implementation brief](PRD.md) — problem, hypothesis, MVP, acceptance criteria, proposed success metrics, validation plan and Codex prompt.

## Try the prototype

Select one of five simulated states: missing site key, pending Explore verification, unavailable configured MCP endpoint, configured checks ready, or an intentional wallet-only setup. Select **Run demo check** to refresh the sample.

The prototype distinguishes configuration from actual activation, highlights capability-specific impact, and recommends the next action. It does not call the real SDK, gateway or user accounts. The checks are simulated; no production bug fix, upstream pull request or measured improvement is claimed.

## Proposed outcome

Reduce setup friction and time to first successful answer. Measure activation among eligible integrations and monitor diagnostic accuracy and support burden. The proposal complements the existing issue rather than duplicating it; production implementation would require maintainer alignment and authorized access to real diagnostic signals.

## AI assistance

GPT-6.2: assisted public product review, structured the proposal, authored the prototype, PRD and validation checks.

This is an independent concept, not an official TensorPass product or release. 
