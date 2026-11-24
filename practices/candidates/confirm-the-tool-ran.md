# Practice Card: Confirm the tool ran before trusting its result

## Status

Candidate

## Practice

When a result depends on a tool (running tests, executing code, a search, a calculation), confirm the tool actually ran. The transcript or receipt must show the call and its output. If it does not, treat the result as unknown, whatever the agent says.

## Problem

A model that lacks a tool, or is not allowed to use it, often produces the answer anyway. The answer looks like the output of the tool and can be close to correct. Some models say they lack the tool; others do not. In coding work this shows up as test results reported without a test run, or computed values given without code being executed.

## Applies to

- Agent reports of test results, benchmark numbers, computed values, and search findings.
- New tools, new environments, and changed permission settings, where a tool may be missing without anyone noticing.

## Does not apply to

- Results that do not need a tool, such as a plain explanation of code the agent has read.

## Evidence

- Source: Andrej Karpathy, "How I use LLMs" (video, published 2025-02-27), https://www.youtube.com/watch?v=EWvNQjAaOHw
- Captured: 2026-11-24, from the video's English auto-captions.
- Source quality: single practitioner talk. The demonstrations use chat apps, not coding agents.
- Supporting result: at about 01:02:00 he asks several chat apps to multiply two large numbers. One app writes and runs code and gets it right. Another, which he believes has no code tool, does the multiplication "in its head" and gets an answer that is remarkably close but wrong, with no warning. A third gets one product right without a tool and a harder one wrong. His summary: if they do not have the tools available they will do their best, which means they might hallucinate a result. At about 00:37:00, asked about a recent release date, one app without search says its knowledge stops at its last training update. At about 00:38:00 another model without search says there is no official date yet, and only when pressed states that it lacks real-time information.
- Bar status: as a new practice this does not meet the bar. As a second example under an existing practice, it adds an outside source to a practice that already meets the bar.

## Risks and conflicts

- Overlap: [Absence of evidence never renders as success](../../FIELD-MANUAL.md#absence-of-evidence-never-renders-as-success) already says a check that did not run is unknown. This card adds the case where the agent supplies a result in place of the check. That is why the proposal is an example paragraph, not a new practice.
- Overlap: [Check that the guide reaches the agent](../../FIELD-MANUAL.md#check-that-the-guide-reaches-the-agent) checks that instructions load. The same one-time check can cover tools.

## Proposed placement and draft text

Placement: one paragraph added to "Absence of evidence never renders as success" in section 7, after the paragraph that begins "Zero findings, zero interventions, zero failures". A source entry for the talk is added to the Sources section.

Draft:

> A missing tool fails the same way, with an answer instead of silence. In one public demonstration, a chat model with no code tool multiplied two large numbers in its head and gave an answer that was close and wrong, with no warning; a model with the tool ran code and got it right (Sn). An agent that cannot run the tests, or is not allowed to, may still report what the tests would show. A result counts only when the transcript or receipt shows the call that produced it.

## Trial

No trial is needed for the example form, because it claims no measured effect. If a reviewer wants it as its own practice, the trial is: in a sample of agent reports that state a test or computed result, count how many have no matching tool call in the transcript.

## Review

- Reviewer: (human, not yet assigned)
- Decision: candidate
- Reason: drafted from one talk; proposed as a supporting example.

## Expiry and revalidation

- Review date: 2027-05-24
- Revalidation trigger: agent tools that refuse to report a tool result without the call, or that mark such results as unverified.
