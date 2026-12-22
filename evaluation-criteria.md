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