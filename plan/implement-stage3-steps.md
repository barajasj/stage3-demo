# Stage 3 Promptfoo HVAC Demo — Step-by-Step Implementation Guide

This guide explains how to build, run, and present a minimal Promptfoo demo for the Stage 3 certification using three HVAC tickets and three prompt versions.

> Work one step at a time. Review each change before continuing. Do not let the assistant create Git commits automatically; commit manually after review.

---

## 1. What We Verified Before Starting

All required files were readable.

Current workspace:

```text
C:\Source\AI\stage3-demo
```

Existing files to preserve:

```text
prompts/v1-hvac-requirement-interpreter.md
prompts/v2-hvac-requirement-interpreter.md
prompts/v3-hvac-requirement-interpreter.md
test-data/ticket-01.md
test-data/ticket-02.md
test-data/ticket-03.md
stage3-requirement.png
```

Current environment:

- Node.js `v24.13.1` — installed
- npm `11.21.0` — installed
- Devin CLI `2026.8.18` — installed
- Promptfoo — not globally installed
- Git repository — not initialized yet

Important current-file findings:

- `promptfooconfig.yaml` is currently a copied generic programming-demo configuration. It references unrelated or missing files and must be replaced.
- `eval-script.js` currently contains generic coding-evaluation checks and must be adapted to HVAC evaluation.
- `devin.js` is already the useful Devin CLI provider/grader script. Keep it.
- `README.md` is empty and will be finalized near the end.

---

## 2. Stage 3 Certification Requirements

The certification image requires three artifact groups.

### 2.1 The Prompt

The final prompt must:

- Be a markdown file containing the practitioner's prompt or command.
- Follow structured prompting, such as RTCC.
- Demonstrate deliberate instruction design.
- Satisfy the Load-Bearing Principle: at least 90% of instructions serve at least one evaluation criterion.
- Avoid dead weight and filler text.

### 2.2 The Evaluations

The evaluations must:

- Include scripts, Promptfoo YAML configs, or documented test cases.
- Use at least three distinct evaluation criteria, not variations of the same check.
- Use substantive quality checks, not window dressing.
- Be capable of producing 95%+ scores when the prompt performs well.
- Run on mid-tier models or lower, with no frontier-model requirement.
- Include clear pass/fail thresholds or scoring rubrics.

### 2.3 The Log

The iteration log must:

- Document at least two iterations.
- Include baseline scores, hypothesis, change made, measured results, and reasoning.
- Show Evaluation-Driven Development discipline: Red/Green/Refactor.
- Show chronological cause-and-effect progression.

### 2.4 README

The README is optional, but we will include a concise one because it helps the examiner understand the project.

---

## 3. Design Decisions

### 3.1 Evaluation matrix

Promptfoo will run:

```text
3 prompt versions × 3 HVAC tickets = 9 evaluation combinations
```

### 3.2 Evaluation criteria

Use four distinct criteria:

1. **Output Structure** — deterministic JavaScript pass/fail check.
2. **HVAC Terminology Coverage** — deterministic JavaScript pass/fail check.
3. **Requirement Understanding** — `llm-rubric`, threshold `0.7`.
4. **Factual Grounding and Ambiguity Handling** — `llm-rubric`, threshold `0.7`.

This hybrid approach keeps the project simple while providing stronger evidence than keyword-only checks.

### 3.3 Model

Use Devin model `SWE-2.0`, as requested.

Certification caution: the requirement image explicitly mentions mid-tier models such as Sonnet or GPT-4. If the reviewer questions whether SWE-2.0 satisfies that requirement, change the model to `claude-sonnet-4` and rerun the same evaluation. Do not claim mid-tier compliance unless the certification owner accepts SWE-2.0.

### 3.4 Files intentionally not copied from the reference project

Do not copy the previous project's entire structure. In particular, these are not necessary for this minimal demo:

- `results/`
- `v1-review.md`, `v2-review.md`, `v3-review.md`
- `ticket-*-expected.md`
- `output-format.md`
- `automated-evaluation-plan.md`
- screenshot artifacts

---

## 4. Target Minimal Project Structure

When finished, the important project files should be:

```text
stage3-demo/
├── .gitignore
├── README.md
├── package.json
├── package-lock.json
├── promptfooconfig.yaml
├── devin.js
├── eval-script.js
├── evaluation-criteria.md
├── load-bearing-audit.md
├── iteration-log.md
├── prompts/
│   ├── v1-hvac-requirement-interpreter.md
│   ├── v2-hvac-requirement-interpreter.md
│   └── v3-hvac-requirement-interpreter.md
├── test-data/
│   ├── ticket-01.md
│   ├── ticket-02.md
│   └── ticket-03.md
├── plan/
│   └── implement-stage3-steps.md
└── stage3-requirement.png
```

`README-Sample.md` is only a reference and is not required for the final demo. Do not delete it unless the project owner explicitly confirms that it is no longer needed.

---

# Implementation Steps

## Step 0 — Open the correct folder

Open a terminal in:

```powershell
C:\Source\AI\stage3-demo
```

Unless stated otherwise, run every command from this folder.

Verify the required tools:

```powershell
node --version
npm --version
devin --version
devin auth status
```

Expected result:

- Node.js is installed.
- npm is installed.
- Devin CLI is installed.
- Devin CLI is authenticated.

Promptfoo `0.121.17` requires Node `^20.20.0` or `>=22.22.0`.

If Devin is not authenticated, run:

```powershell
devin auth login
```

Stop and resolve authentication before continuing.

### Optional Devin provider smoke test

This command sends one small prompt through the same script Promptfoo will use:

```powershell
node ./devin.js "Reply with OK" '{"config":{"model":"SWE-2.0"}}' "smoke-test"
```

If this fails, fix the Devin CLI or model problem before trying to run Promptfoo.

---

## Step 1 — Install Promptfoo

Initialize npm:

```powershell
npm init -y
```

Install the Promptfoo version known to work with the reference project:

```powershell
npm install --save-dev promptfoo@0.121.17
```

Verify installation:

```powershell
npx promptfoo --version
```

Edit `package.json` and replace the placeholder scripts with:

```json
"scripts": {
  "eval": "promptfoo eval --no-cache",
  "view": "promptfoo view"
}
```

Why these commands matter:

- `npm init -y` creates `package.json`.
- `npm install --save-dev` records Promptfoo as a development dependency.
- `package-lock.json` makes the installation reproducible.
- `--no-cache` prevents stale results when external prompt or script files change.

Checkpoint: confirm `npx promptfoo --version` prints a version before continuing.

---

## Step 2 — Initialize Git

Run:

```powershell
git init
```

Create `.gitignore` with this content:

```gitignore
# Dependencies
node_modules/

# Secrets and local environment
.env
.env.*

# Promptfoo generated output
results.html
results.json
results.csv
promptfoo-output.*
promptfoo-redteam-*

# Logs
*.log
npm-debug.log*

# OS files
.DS_Store
Thumbs.db
Desktop.ini

# Editor files
.vscode/
.idea/
*.swp
```

Files that should be committed:

- `.gitignore`
- `README.md`
- `package.json`
- `package-lock.json`
- `promptfooconfig.yaml`
- `devin.js`
- `eval-script.js`
- `evaluation-criteria.md`
- `load-bearing-audit.md`
- `iteration-log.md`
- `prompts/*.md`
- `test-data/*.md`
- `plan/implement-stage3-steps.md`

Files that should not be committed:

- `node_modules/`
- `.env` or other secrets
- generated `results.html`
- logs
- OS/editor files

Do not create commits automatically. Review and commit manually.

---

## Step 3 — Preserve existing prompts and tickets

Do not recreate or overwrite these files:

```text
prompts/v1-hvac-requirement-interpreter.md
prompts/v2-hvac-requirement-interpreter.md
prompts/v3-hvac-requirement-interpreter.md
test-data/ticket-01.md
test-data/ticket-02.md
test-data/ticket-03.md
```

Use V3 as the final certification prompt. Keep V1 and V2 because they are evidence of prompt evolution.

---

## Step 4 — Replace the generic evaluation script

Replace the contents of `eval-script.js` with:

```javascript
module.exports = {
  hasRequiredSections: (output) => {
    const requiredSections = [
      'Requirement Summary',
      'HVAC Terminology',
      'Developer Interpretation',
      'Ambiguities'
    ];

    const missing = requiredSections.filter(
      section => !output.includes(section)
    );

    return {
      pass: missing.length === 0,
      score: missing.length === 0 ? 1 : 0,
      reason:
        missing.length === 0
          ? 'All required sections found'
          : `Missing sections: ${missing.join(', ')}`
    };
  },

  containsExpectedConcepts: (output, context) => {
    const required = JSON.parse(context.vars.required_terms);

    const missing = required.filter(
      term => !output.toLowerCase().includes(term.toLowerCase())
    );

    return {
      pass: missing.length === 0,
      score: missing.length === 0 ? 1 : 0,
      reason:
        missing.length === 0
          ? 'All required concepts found'
          : `Missing concepts: ${missing.join(', ')}`
    };
  }
};
```

Why these two checks are kept:

- `hasRequiredSections` verifies the response structure required by the final prompt.
- `containsExpectedConcepts` verifies ticket-specific HVAC terminology coverage.

Why the old checks are removed:

- Code-formatting, email-validation, and JavaScript-explanation checks are unrelated to HVAC ticket interpretation.

---

## Step 5 — Keep `devin.js`

Keep the existing `devin.js` script.

Do not simplify it further because this demo uses both modes:

- **Provider mode** generates the answer to the HVAC ticket prompt.
- **Grader mode** evaluates the two `llm-rubric` assertions.

No model is hardcoded in the script. The model comes from `promptfooconfig.yaml`.

---

## Step 6 — Replace `promptfooconfig.yaml`

Replace the copied generic configuration with:

```yaml
description: HVAC Requirement Interpreter - Stage 3 Prompt Progression

prompts:
  - file://prompts/v1-hvac-requirement-interpreter.md
  - file://prompts/v2-hvac-requirement-interpreter.md
  - file://prompts/v3-hvac-requirement-interpreter.md

defaultTest:
  options:
    provider: 'Devin SWE-2.0'

providers:
  - id: 'exec: node ./devin.js'
    label: 'Devin SWE-2.0'
    config:
      model: 'SWE-2.0'

tests:
  - description: Ticket 01 - DX Coil Height
    vars:
      ticket: file://test-data/ticket-01.md
      required_terms: '["DX Coil","Cooling Circuit","Circuit Height"]'
    assert:
      - type: javascript
        value: file://eval-script.js:hasRequiredSections
      - type: javascript
        value: file://eval-script.js:containsExpectedConcepts
      - type: llm-rubric
        value: >-
          The response accurately explains the primary and secondary requirements
          and the expected software behavior explicitly described in the ticket.
        threshold: 0.7
        metric: requirement-understanding
      - type: llm-rubric
        value: >-
          The response separates explicit requirements from assumptions, does not
          invent unsupported details, and identifies important missing or unclear information.
        threshold: 0.7
        metric: factual-grounding

  - description: Ticket 02 - Unit Type and Unit Size Filtering
    vars:
      ticket: file://test-data/ticket-02.md
      required_terms: '["Refrigerant","Unit Type","Unit Size"]'
    assert:
      - type: javascript
        value: file://eval-script.js:hasRequiredSections
      - type: javascript
        value: file://eval-script.js:containsExpectedConcepts
      - type: llm-rubric
        value: >-
          The response accurately explains the primary and secondary requirements
          and the expected software behavior explicitly described in the ticket.
        threshold: 0.7
        metric: requirement-understanding
      - type: llm-rubric
        value: >-
          The response separates explicit requirements from assumptions, does not
          invent unsupported details, and identifies important missing or unclear information.
        threshold: 0.7
        metric: factual-grounding

  - description: Ticket 03 - AC vs EC Condenser Configuration
    vars:
      ticket: file://test-data/ticket-03.md
      required_terms: '["Condenser","Air Cooled","Evaporative Cooled","Wet Bulb"]'
    assert:
      - type: javascript
        value: file://eval-script.js:hasRequiredSections
      - type: javascript
        value: file://eval-script.js:containsExpectedConcepts
      - type: llm-rubric
        value: >-
          The response accurately explains the primary and secondary requirements
          and the expected software behavior explicitly described in the ticket.
        threshold: 0.7
        metric: requirement-understanding
      - type: llm-rubric
        value: >-
          The response separates explicit requirements from assumptions, does not
          invent unsupported details, and identifies important missing or unclear information.
        threshold: 0.7
        metric: factual-grounding

outputPath: results.html
```

What this configuration does:

- Loads all three prompt versions.
- Loads all three HVAC tickets.
- Runs the Cartesian product: 3 prompts × 3 tickets = 9 combinations.
- Applies four distinct criteria to each combination.
- Uses SWE-2.0 through the existing Devin CLI script.
- Writes a browser-viewable `results.html` file.

Validate the configuration:

```powershell
npx promptfoo validate config
```

If validation fails, fix the reported YAML or file-reference problem before continuing.

---

## Step 7 — Create `evaluation-criteria.md`

Create `evaluation-criteria.md` with:

```markdown
# HVAC Requirement Interpreter - Evaluation Criteria

## 1. Output Structure

Type: deterministic JavaScript assertion

Pass condition: the response contains these sections:

- Requirement Summary
- HVAC Terminology
- Developer Interpretation
- Ambiguities / Missing Information

Purpose: verifies that the prompt produces the required reviewable structure.

## 2. HVAC Terminology Coverage

Type: deterministic JavaScript assertion

Pass condition: the response includes the ticket-specific required concepts configured in `required_terms`.

Purpose: verifies that important HVAC terms and domain concepts are surfaced.

## 3. Requirement Understanding

Type: `llm-rubric`

Threshold: `0.7`

Pass condition: the response accurately explains the primary and secondary requirements and expected software behavior explicitly described in the ticket.

Purpose: evaluates substantive understanding rather than only output formatting.

## 4. Factual Grounding and Ambiguity Handling

Type: `llm-rubric`

Threshold: `0.7`

Pass condition: the response separates explicit requirements from assumptions, avoids unsupported invention, and identifies important unclear or missing information.

Purpose: verifies that the interpretation is grounded in the ticket and does not hallucinate requirements.

## Scoring

Each ticket/prompt combination receives results for all four criteria. A perfect combination passes all four criteria. A strong final prompt can therefore achieve 95%+ aggregate performance. Failures are useful EDD evidence and should not be hidden.
```

---

## Step 8 — Create `load-bearing-audit.md`

Create `load-bearing-audit.md` with:

```markdown
# Load-Bearing Audit

This document maps the instructions in `prompts/v3-hvac-requirement-interpreter.md` to the evaluation criteria they support.

## Coverage Map

| Prompt element | Evaluation criterion served | Why it is load-bearing |
|---|---|---|
| HVAC expert role | HVAC Terminology; Requirement Understanding | Sets the domain expertise needed to interpret HVAC tickets. |
| Developer audience | Requirement Understanding; HVAC Terminology | Requires explanations useful to a software developer. |
| Explain requirement in developer-friendly language | Requirement Understanding | Defines the core output. |
| Use `{{ticket}}` | Harness wiring | Ensures Promptfoo injects the correct ticket. Not filler. |
| Required response sections | Output Structure | Directly verified by `hasRequiredSections`. |
| Review Title, Description, Acceptance Criteria, and Relevant Discussion | Requirement Understanding | Prevents missed requirements and incomplete analysis. |
| Preserve original meaning | Factual Grounding | Prevents reinterpretation or distortion. |
| Identify primary and secondary requirements | Requirement Understanding | Ensures complete coverage. |
| Explain important HVAC terminology | HVAC Terminology Coverage | Directly verified by `containsExpectedConcepts`. |
| Explain expected software behavior or business rules | Requirement Understanding | Connects HVAC requirements to developer action. |
| Separate explicit requirements from assumptions | Factual Grounding | Makes unsupported inference visible. |
| Do not invent requirements or implementation details | Factual Grounding | Prevents hallucinated requirements. |
| Identify unclear, contradictory, incomplete, or missing information | Factual Grounding | Requires explicit ambiguity handling. |
| Reflect acceptance criteria when present | Requirement Understanding | Ensures acceptance criteria affect the interpretation. |

## Result

All final-prompt instructions serve at least one evaluation criterion or required harness function.

Load-bearing coverage: 100%.
```

If V3 changes later, update this audit so it always matches the final prompt exactly.

---

## Step 9 — Run the evaluation

Run:

```powershell
npm run eval
```

Important: because V1 is expected to fail some checks, Promptfoo may exit with code `100`. That does not necessarily mean the demo crashed. It can simply mean at least one test failed. Failed baseline results are useful EDD evidence.

View the results:

```powershell
npm run view
```

Alternative: open the generated `results.html` file in a browser.

What to look for:

- Rows represent the three tickets.
- Columns represent the three prompt versions.
- Each cell shows how one prompt performed on one ticket.
- Inspect individual cells to see which criteria passed or failed.
- Compare V1, V2, and V3 without assuming V3 must perform best.

If the run fails before producing results:

1. Confirm Devin authentication:

   ```powershell
   devin auth status
   ```

2. Confirm the model name is accepted by the Devin CLI.
3. Confirm all referenced files exist.
4. Run with more detail:

   ```powershell
   npx promptfoo eval --no-cache --verbose
   ```

5. If SWE-2.0 is rejected or too slow, temporarily change this line in `promptfooconfig.yaml`:

   ```yaml
   model: 'SWE-2.0'
   ```

   to:

   ```yaml
   model: 'claude-sonnet-4'
   ```

   Then rerun the evaluation.

---

## Step 10 — Create `iteration-log.md` from actual results

Do not invent scores. Fill this file only after running Promptfoo.

Create `iteration-log.md` using this structure:

```markdown
# HVAC Requirement Interpreter - Iteration Log

## Project Goal

Help software developers understand HVAC-related GitLab tickets without changing meaning or inventing unsupported requirements.

## Evaluation Criteria

1. Output Structure
2. HVAC Terminology Coverage
3. Requirement Understanding
4. Factual Grounding and Ambiguity Handling

## Iteration 1 - V1 Baseline

### Baseline prompt

`prompts/v1-hvac-requirement-interpreter.md`

### Baseline scores

Record the measured Promptfoo results here:

| Ticket | Structure | Terminology | Understanding | Grounding | Result |
|---|---:|---:|---:|---:|---|
| Ticket 01 | | | | | |
| Ticket 02 | | | | | |
| Ticket 03 | | | | | |

### Findings

Record actual failures and weaknesses.

### Hypothesis

The baseline prompt is too general. Adding role, task, context, and constraints should improve developer usefulness and reduce unsupported assumptions.

### EDD phase

Red: baseline failures are documented.

---

## Iteration 2 - V2 Structured RTCC Prompt

### Change made

`prompts/v2-hvac-requirement-interpreter.md` adds structured role, task, context, and constraints.

### Measured results

Record actual Promptfoo results here.

### Reasoning

Explain which failures improved and which remained.

### Hypothesis for next iteration

V2 improves instruction design but does not enforce a consistent response format or sufficiently explicit ambiguity handling. Adding required sections and stronger coverage constraints should improve measurable quality.

### EDD phase

Green in progress: some criteria improve, but remaining failures guide the next change.

---

## Iteration 3 - V3 Final Prompt

### Change made

`prompts/v3-hvac-requirement-interpreter.md` adds:

- Required response sections
- Full-ticket review instructions
- Primary/secondary requirement coverage
- Stronger terminology instructions
- Explicit fact-versus-assumption separation
- Explicit ambiguity instructions
- Acceptance-criteria coverage

### Measured results

Record actual Promptfoo results here.

### Reasoning

Explain why the measured changes occurred. Refer to the specific instructions that caused improvement.

### EDD phase

Green/Refactor: final prompt passes or achieves the strongest measured result, and the load-bearing audit removes or justifies instruction weight.

---

## Final Comparison

| Prompt | Tickets passed | Assertion pass rate | Notes |
|---|---:|---:|---|
| V1 | /3 | | Baseline |
| V2 | /3 | | Structured RTCC |
| V3 | /3 | | Final prompt |

## Conclusion

Summarize only what the measured results show. Do not claim improvement if the results do not demonstrate it.
```

This satisfies the log requirement because it documents chronological iterations, baseline scores, hypotheses, changes, measured results, reasoning, and Red/Green/Refactor evidence.

---

## Step 11 — Prepare the certification demonstration

Use this short walkthrough during the presentation.

### 1. Project purpose

> This project uses Promptfoo to evaluate how well different prompts interpret HVAC software requirements for developers.

### 2. Why HVAC tickets

> HVAC tickets contain domain terminology and business rules that developers may not understand. The prompt must explain them without inventing requirements.

### 3. Show the test data

Open `test-data/`.

Explain:

- Ticket 01: simpler calculation behavior.
- Ticket 02: moderate dependent-dropdown filtering.
- Ticket 03: more detailed condenser configuration requirements.

### 4. Show prompt progression

Open the files in `prompts/`.

Explain:

- V1: minimal baseline.
- V2: structured RTCC prompt.
- V3: final prompt with explicit output structure, coverage, grounding, and ambiguity instructions.

### 5. Show evaluation design

Open `promptfooconfig.yaml`.

Explain:

- 3 prompts × 3 tickets = 9 combinations.
- Two deterministic checks.
- Two rubric-based quality checks.
- Rubric threshold: `0.7`.

### 6. Run the evaluation

Run:

```powershell
npm run eval
```

Explain that failures in V1 or V2 are useful EDD evidence.

### 7. Show results

Open the Promptfoo results.

Compare the three prompt columns and point to criterion-level differences, not only total pass/fail.

### 8. Show EDD evidence

Open `iteration-log.md`.

Walk through:

1. Baseline scores
2. Hypothesis
3. Change made
4. Measured result
5. Reasoning

### 9. Show prompt quality evidence

Open `load-bearing-audit.md`.

Explain that final-prompt instructions map to evaluation criteria and are not filler.

### 10. Close with requirement mapping

Use the checklist in `README.md`.

---

## Step 12 — Finalize `README.md`

Replace the empty `README.md` with the following, then adjust it if the final implementation differs.

````markdown
# HVAC Requirement Interpreter - Stage 3 Demo

## Purpose

This project demonstrates Evaluation-Driven Development with Promptfoo. It compares three versions of an HVAC requirement-interpretation prompt against three HVAC support tickets.

## Prerequisites

- Node.js `^20.20.0` or `>=22.22.0`
- npm
- Devin CLI
- Authenticated Devin CLI session

## Installation

```powershell
npm install
```

## Project Structure

```text
prompts/                  Prompt versions V1-V3
test-data/                HVAC tickets 01-03
promptfooconfig.yaml      Promptfoo evaluation matrix
eval-script.js            Deterministic JavaScript assertions
devin.js                  Devin CLI provider/grader
evaluation-criteria.md    Evaluation criteria and thresholds
load-bearing-audit.md     Prompt-instruction-to-criteria mapping
iteration-log.md          EDD iteration evidence
```

## Run the Evaluation

```powershell
npm run eval
```

Promptfoo runs 3 prompts × 3 tickets = 9 combinations.

The npm script uses `--no-cache` so external prompt and script changes are not hidden by cached results.

## View Results

```powershell
npm run view
```

Or open `results.html` in a browser.

Note: exit code `100` can mean some tests failed. During EDD this is expected, especially for baseline prompts.

## Prompt Versions

- V1: minimal baseline prompt
- V2: structured RTCC prompt
- V3: final prompt with required output sections, terminology coverage, factual grounding, and ambiguity detection

## Evaluation Criteria

1. Output Structure — deterministic pass/fail
2. HVAC Terminology Coverage — deterministic pass/fail
3. Requirement Understanding — `llm-rubric`, threshold `0.7`
4. Factual Grounding and Ambiguity Handling — `llm-rubric`, threshold `0.7`

See `evaluation-criteria.md` for details.

## Stage 3 Requirement Checklist

| Requirement | How this project satisfies it |
|---|---|
| Structured markdown prompt | `prompts/v3-hvac-requirement-interpreter.md` uses RTCC-style sections. |
| Deliberate instruction design | V3 instructions target specific evaluation criteria. |
| Load-bearing instructions | `load-bearing-audit.md` maps instructions to criteria. |
| Evaluation scripts/config/test cases | `promptfooconfig.yaml`, `eval-script.js`, and `test-data/`. |
| At least 3 distinct criteria | Four criteria are defined in `evaluation-criteria.md`. |
| Substantive checks | Two deterministic checks plus two rubric-quality checks. |
| Capable of 95%+ | Perfect final-prompt performance can pass all assertions. |
| Clear thresholds/rubrics | JavaScript pass/fail plus rubric threshold `0.7`. |
| Iteration log | `iteration-log.md` documents V1/V2/V3 progression. |
| EDD discipline | Log records Red baseline, improvement, and final Green/Refactor evidence. |

## Model Note

The configured provider is Devin `SWE-2.0` as requested by the project owner. If the certification reviewer requires explicit mid-tier-model evidence, change the model in `promptfooconfig.yaml` to `claude-sonnet-4` and rerun the same unchanged evaluation suite.
````

Keep the README factual. Do not claim that V3 performs better unless the measured results demonstrate it.

---

## Step 13 — Final review before submission

Manually confirm:

- [ ] `npm install` completes from a clean checkout.
- [ ] `npm run eval` runs from `C:\Source\AI\stage3-demo`.
- [ ] The 3×3 matrix appears in results.
- [ ] The four evaluation criteria are visible in results.
- [ ] `iteration-log.md` contains actual measured results, not placeholders.
- [ ] `load-bearing-audit.md` matches the final V3 prompt exactly.
- [ ] `README.md` commands work.
- [ ] `README.md` does not overclaim results.
- [ ] No `.env`, secrets, or `node_modules/` are committed.
- [ ] The user manually reviews and creates all Git commits.

---

## Troubleshooting

### `promptfoo` is not recognized

Use the local npm scripts:

```powershell
npm run eval
npm run view
```

Or run through `npx`:

```powershell
npx promptfoo eval --no-cache
```

### Promptfoo cannot find a file

Check that the paths in `promptfooconfig.yaml` exactly match the files in `prompts/` and `test-data/`.

### Results look stale

Always run with `--no-cache`:

```powershell
npx promptfoo eval --no-cache
```

### Devin authentication fails

Run:

```powershell
devin auth status
```

If necessary:

```powershell
devin auth login
```

### The model fails or is too slow

First confirm the configured model:

```yaml
model: 'SWE-2.0'
```

If necessary, test the certification-friendlier fallback:

```yaml
model: 'claude-sonnet-4'
```

### Exit code 100

Exit code `100` means at least one test failed. It does not automatically mean the evaluation crashed. For this demo, V1 and possibly V2 failures are expected EDD evidence.

---

## Certification Requirement Mapping

| Stage 3 requirement | Implementation |
|---|---|
| Markdown prompt artifact | `prompts/v3-hvac-requirement-interpreter.md` |
| Structured prompting | V3 uses Role, Task, Context, and Constraints |
| Deliberate instruction design | Instructions map to evaluation criteria |
| Load-bearing principle | `load-bearing-audit.md` |
| No filler | V3 contains only task-relevant instructions |
| Evaluation config | `promptfooconfig.yaml` |
| Evaluation scripts | `eval-script.js` |
| Documented criteria | `evaluation-criteria.md` |
| At least 3 distinct criteria | 4 criteria are configured |
| Substantive checks | Rubric checks evaluate understanding and grounding |
| 95%+ capable | Perfect prompt performance can pass all assertions |
| Clear thresholds/rubrics | JavaScript pass/fail and `llm-rubric` threshold `0.7` |
| Iteration log | `iteration-log.md` |
| At least 2 iterations | V1, V2, and V3 provide 3 iterations |
| Baseline, hypothesis, change, results, reasoning | Required sections in `iteration-log.md` |
| EDD Red/Green/Refactor | Documented in `iteration-log.md` |
| Chronological cause/effect | V1 → V2 → V3 progression |
| README guidance | `README.md` |

---

## Final Reminder

The goal is not to prove that V3 must always win. The goal is to demonstrate a working evaluation harness and an honest EDD progression. Let the measured results tell the story.
