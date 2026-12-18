---
name: blast-radius
description: Predict the likely impact of a proposed code change before implementation. Use when reviewing a patch plan, feature request, refactor, or bug fix for affected components, callers, data, user flows, tests, and regressions.
---

# Blast Radius

Map the evidence-backed impact of a proposed change before code is edited. Keep the investigation proportional to the change and return a concise report that helps the author choose scope and checks.

## Workflow

1. **Define the change.** Extract intended behavior, touched area, constraints, and what is explicitly out of scope. If no proposal exists, summarize the likely change and label assumptions.
2. **Trace the path.** Read repository instructions and inspect relevant code. Follow entry points to implementations, callers, shared state, persistence, external interfaces, and user-visible surfaces. Search for symbols and configuration references; inspect tests and docs tied to those paths.
3. **Find indirect effects.** Check neighboring features, alternate callers, platform or permission variants, migrations, caches, generated code, feature flags, and operational behavior where evidence suggests a connection. Do not infer impact from names alone.
4. **Rank impact.** For each likely effect, cite the file or symbol and describe the causal path. Separate confirmed effects from plausible risks. Rank by user impact and likelihood, and note uncertainty or missing evidence.
5. **Recommend checks.** Name the smallest existing tests or manual scenarios that cover the changed path and highest-risk regression. Suggest new checks only when an uncovered risk warrants them.

## Report format

Use these headings, omitting empty sections:

- **Change**: one sentence describing the proposal.
- **Affected paths**: likely direct and indirect effects with evidence.
- **Risks**: ranked regressions, labeled confirmed or plausible.
- **Checks**: focused verification steps and relevant existing tests.
- **Unknowns**: only uncertainties that could alter scope or risk.

Prefer exact paths, symbols, and concise causal explanations. Do not call a risk confirmed without a code path or observed behavior. Avoid generic checklists and unrelated cleanup. If evidence is insufficient, state what was inspected and what remains uncertain.
