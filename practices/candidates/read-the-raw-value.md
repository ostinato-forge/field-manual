# Practice Card: Read the raw value, not the summary

## Status

Candidate

## Practice

When an agent reports a value its code computed, read the value in the code's own output, or ask the agent to print the variable by itself. Then read the code for values it filled in that the input did not contain.

## Problem

An agent's prose summary of its own output can disagree with the output. The summary reads well and is what the reader sees, so the mismatch goes unnoticed. Separately, code an agent writes can replace missing input with an invented value and say nothing about it. Both produce a confident number that the data does not support.

## Applies to

- Data analysis, reports, benchmarks, and any number an agent states from code it ran.
- Code that handles missing, empty, or unknown input.

## Does not apply to

- Values the reader already sees in raw tool output.

## Evidence

- Source: Andrej Karpathy, "How I use LLMs" (video, published 2025-02-27), https://www.youtube.com/watch?v=EWvNQjAaOHw
- Captured: 2026-11-24, from the video's English auto-captions.
- Source quality: single practitioner talk, one demonstration.
- Supporting result: at about 01:06:00 he has a chat app's data-analysis tool plot a company's valuation by year. The table marked one year as not available. The code filled that year with 0.1 (one hundred million) and did not say so. He then asked for a trend line to 2030. The model's text said about 1.7 trillion, which did not match what the code printed. He asked it to print the variable by itself, and the value was about 20 trillion. The model then agreed it had made a mistake. His advice: read the code, and scrutinize it, because the tool behaves like a very junior analyst who is often a little wrong.
- Bar status: as a new practice this does not meet the bar. As examples under existing practices, it adds an outside source to practices that already meet the bar.

## Risks and conflicts

- Overlap: [Verify the builder's report against the repository](../../FIELD-MANUAL.md#verify-the-builders-report-against-the-repository) already treats a report as a claim to check against the repository. This card extends that from repository state to computed values.
- Overlap: the whole-change review incident in section 9, where a check reported clear when its input was missing, is the same failure as the filled-in value. The example should cross-reference it.

## Proposed placement and draft text

Placement: one paragraph added to "Verify the builder's report against the repository" in section 9. A source entry for the talk is added to the Sources section (the same entry as the tool card, if both are accepted).

Draft:

> The same holds for numbers. In one public demonstration, a model's data-analysis code filled a missing year with an invented value and did not say so, then its text reported a 2030 projection of about 1.7 trillion while the variable held about 20 trillion; printing the variable by itself showed the difference (Sn). When an agent reports a value its code computed, read the value in the output or have the agent print it alone, and read the code for anything it filled in that the input did not contain. A filled-in value is the same failure as a check that reports clear on missing input (see [One whole-change review before merge](../../FIELD-MANUAL.md#one-whole-change-review-before-merge)).

## Trial

No trial is needed for the example form, because it claims no measured effect.

## Review

- Reviewer: (human, not yet assigned)
- Decision: candidate
- Reason: drafted from one talk; proposed as a supporting example.

## Expiry and revalidation

- Review date: 2027-05-24
- Revalidation trigger: none expected; the failure does not depend on a specific tool.
