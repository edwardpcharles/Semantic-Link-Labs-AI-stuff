---
applyTo: "**/notebooks/**/*.ipynb"
---

# Fabric AI Notebooks - Custom Instructions

Use these rules when creating or editing Fabric notebooks that teach how to use AI functions.

## Goal

Build clear, teachable Fabric notebooks that demonstrate AI Functions and related AI workflows with simple, maintainable examples and minimal hallucination risk.

## Pick the right AI path first

1. Use Fabric AI Functions (`synapse.ml.aifunc`) for text-centric tasks on pandas/PySpark DataFrames.
2. Use SynapseML BYOK (`synapse.ml.cognitive`) for vision, speech, and specialized document APIs.
3. Use deterministic preprocessing/validation when AI output can drift (for example, image comparisons and anomaly flags).

## Canonical patterns

### AI Functions (pandas)

- Import: `import synapse.ml.aifunc as aifunc`
- Use pandas accessor pattern:
  - `series.ai.generate_response(...)`
  - `df["col"].ai.summarize(...)`
  - `df.ai.extract(...)` when schema-driven extraction is needed

### AI Functions (PySpark)

- Use PySpark AI Functions path when workloads are large/distributed.

### SynapseML BYOK

- Use `synapse.ml.cognitive` classes for Vision/Speech/Translator/Document Intelligence.
- Provide key/location through secured configuration (never hardcode secrets in notebooks committed to repo).

## Avoid unsupported or brittle usage

- Do not use module-level shortcuts unless docs explicitly show them for the current runtime.
- Prefer accessor-based APIs over guessed helper functions.
- Avoid clipboard-dependent capture in Fabric Linux runtimes.

## Reliability and guardrails

1. Add deterministic checks before or alongside AI calls when correctness matters.
2. If deterministic checks conclude healthy/safe state, do not let AI override that result.
3. Handle missing inputs early with clear errors.
4. On AI failure, return deterministic fallback output instead of crashing.

## Prompting guidance

- Keep prompts explicit and testable.
- Instruct model to avoid invention and say when it cannot verify.
- Ask for compact, structured output fields when possible.

## Notebook structure guidance

- Cell 1: concise overview, prerequisites, and what the AI function demonstrates.
- Cell 2: package setup only (minimal installs) and it must be the first executable cell.
- For any Fabric notebook created or edited, always include a package install/setup cell as the first code cell using `%pip install ...` for required packages.
- Cell 3+: execution logic in clear steps:
  - validate inputs
  - run deterministic prep/checks
  - run AI operation
  - display compact result

## Teaching pattern

- Show the AI function name early and explain what it does in one sentence.
- Include a small, realistic input example before the first call.
- Demonstrate the simplest working usage first, then add one advanced option if it helps learning.
- Keep outputs compact so the reader can see the before/after behavior quickly.

## Output conventions

- Print a short final status line first.
- Show key evidence/metrics used to determine the status.
- Keep result tables narrow and relevant.

## Code quality expectations

- Keep code compact and readable.
- Use explicit variable names for paths, prompts, and outputs.
- Prefer one end-to-end flow per notebook cell block.
- Add comments only where they improve clarity.

## Security and secrets

- Do not commit API keys or tokens.
- Use Fabric environment settings, secret stores, or parameters for credentials.

## Practical defaults

- Start simple; only add complexity when a specific failure mode is observed.
- For image/report checks, combine deterministic signals with optional AI interpretation.