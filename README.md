# HVAC Requirement Interpreter - Stage 3 Demo

## Purpose

This project demonstrates Evaluation-Driven Development (EDD) with Promptfoo. It compares three versions of an HVAC requirement-interpretation prompt against three HVAC support tickets.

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

## Measured Results

Latest evaluation run: `eval-wrf-2026-12-22T17:08:19` using Devin `SWE-2`.

| Prompt | Tickets passed | Assertions passed | Result |
|---|---:|---:|---|
| V1 | 0/3 | 8/12 (66.67%) | Missing required output structure; one factual-grounding failure |
| V2 | 0/3 | 9/12 (75%) | Improved grounding, but still missing required output structure |
| V3 | 3/3 | 12/12 (100%) | All measured criteria passed |

See `iteration-log.md` for the complete chronological evidence, hypotheses, changes, and reasoning.

## Stage 3 Requirement Checklist

| Requirement | How this project satisfies it |
|---|---|
| Structured markdown prompt | `prompts/v3-hvac-requirement-interpreter.md` uses RTCC-style sections. |
| Deliberate instruction design | V3 instructions target specific evaluation criteria. |
| Load-bearing instructions | `load-bearing-audit.md` maps instructions to criteria. |
| Evaluation scripts/config/test cases | `promptfooconfig.yaml`, `eval-script.js`, and `test-data/`. |
| At least 3 distinct criteria | Four criteria are defined in `evaluation-criteria.md`. |
| Substantive checks | Two deterministic checks plus two rubric-quality checks. |
| Capable of 95%+ | V3 passed 12/12 assertions (100%) in the measured run. |
| Clear thresholds/rubrics | JavaScript pass/fail plus rubric threshold `0.7`. |
| Iteration log | `iteration-log.md` documents V1/V2/V3 progression using measured results. |
| EDD discipline | Log records Red baseline, improvement, and final Green/Refactor evidence. |

## Model Note

The configured provider is Devin `SWE-2` as requested by the project owner. If the certification reviewer requires explicit mid-tier-model evidence, use a currently available mid-tier model supported by the installed Devin CLI, such as `claude-sonnet-5.5`, and rerun the same unchanged evaluation suite.
