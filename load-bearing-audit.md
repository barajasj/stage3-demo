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