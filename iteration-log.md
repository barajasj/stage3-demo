# HVAC Requirement Interpreter - Iteration Log

## Project Goal

Help software developers understand HVAC-related GitLab tickets without changing meaning or inventing unsupported requirements.

## Evaluation Criteria

1. Output Structure
2. HVAC Terminology Coverage
3. Requirement Understanding
4. Factual Grounding and Ambiguity Handling

Evaluation run: `eval-wrf-2026-12-22T17:08:19`  
Provider/model: Devin `SWE-2`  
Rubric threshold: `0.7`

## Iteration 1 - V1 Baseline

### Baseline prompt

`prompts/v1-hvac-requirement-interpreter.md`

### Baseline scores

Measured Promptfoo results:

| Ticket | Structure | Terminology | Understanding | Grounding | Result |
|---|---:|---:|---:|---:|---|
| Ticket 01 | 0.00 | 1.00 | 1.00 | 0.20 | Fail (0.55) |
| Ticket 02 | 0.00 | 1.00 | 1.00 | 1.00 | Fail (0.75) |
| Ticket 03 | 0.00 | 1.00 | 0.90 | 1.00 | Fail (0.725) |

Totals: 0/3 tickets passed; 8/12 assertions passed (66.67%).

### Findings

- All three responses omitted the required sections: `Requirement Summary`, `HVAC Terminology`, `Developer Interpretation`, and `Ambiguities`.
- HVAC terminology coverage passed for all three tickets.
- Requirement understanding was generally strong despite the minimal prompt.
- Ticket 01 grounding failed because the response did not separate explicit requirements from assumptions or identify missing/unclear information.
- Tickets 02 and 03 grounded the explanation better, but still failed overall because the required structure was absent.

### Hypothesis

The baseline prompt is too general. Adding role, task, context, and constraints should improve developer usefulness and reduce unsupported assumptions.

### EDD phase

Red: baseline failures are documented.

---

## Iteration 2 - V2 Structured RTCC Prompt

### Change made

`prompts/v2-hvac-requirement-interpreter.md` adds structured role, task, context, and constraints.

### Measured results

| Ticket | Structure | Terminology | Understanding | Grounding | Result |
|---|---:|---:|---:|---:|---|
| Ticket 01 | 0.00 | 1.00 | 1.00 | 1.00 | Fail (0.75) |
| Ticket 02 | 0.00 | 1.00 | 1.00 | 1.00 | Fail (0.75) |
| Ticket 03 | 0.00 | 1.00 | 1.00 | 1.00 | Fail (0.75) |

Totals: 0/3 tickets passed; 9/12 assertions passed (75%).

### Reasoning

- The role, task, context, and constraints improved factual grounding for Ticket 01 from 0.20 to 1.00.
- Terminology coverage and requirement understanding remained strong across all tickets.
- The main remaining failure was consistent across all responses: V2 did not require the exact output sections measured by the deterministic structure check.
- Because all three responses still missed the required sections, no ticket passed overall even though the other three criteria passed.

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

| Ticket | Structure | Terminology | Understanding | Grounding | Result |
|---|---:|---:|---:|---:|---|
| Ticket 01 | 1.00 | 1.00 | 1.00 | 1.00 | Pass (1.00) |
| Ticket 02 | 1.00 | 1.00 | 1.00 | 1.00 | Pass (1.00) |
| Ticket 03 | 1.00 | 1.00 | 1.00 | 1.00 | Pass (1.00) |

Totals: 3/3 tickets passed; 12/12 assertions passed (100%).

### Reasoning

- The explicit response-section instructions directly corrected the structure failures present in V1 and V2.
- Instructions to review the title, description, acceptance criteria, and discussion preserved strong requirement coverage.
- The instruction to identify primary and secondary requirements supported accurate explanations of both core behavior and secondary behavior.
- Stronger terminology instructions maintained full HVAC terminology coverage.
- Explicit separation of facts, assumptions, and inferences corrected the remaining grounding weakness from V1.
- The required `Ambiguities / Missing Information` section made unclear or incomplete information explicit instead of presenting speculation as fact.

### EDD phase

Green/Refactor: final prompt passes all measured criteria and achieves the strongest measured result. The load-bearing audit can now remove or justify instruction weight based on these results.

---

## Final Comparison

| Prompt | Tickets passed | Assertion pass rate | Notes |
|---|---:|---:|---|
| V1 | 0/3 | 8/12 (66.67%) | Baseline; strong terminology and understanding, inconsistent grounding, no required structure |
| V2 | 0/3 | 9/12 (75%) | Structured RTCC; grounding improved, but required structure still absent |
| V3 | 3/3 | 12/12 (100%) | Final prompt; all measured criteria passed |

## Conclusion

The measured results show a clear progression. V1 already covered terminology and most requirement understanding, but it did not produce the required output structure and had one significant factual-grounding failure. V2 improved factual grounding through clearer role, context, and constraints, but still failed every ticket because it did not enforce the required sections. V3 added explicit output structure, full-ticket review, terminology, grounding, and ambiguity instructions, and passed all 12 assertions across all 3 tickets.
