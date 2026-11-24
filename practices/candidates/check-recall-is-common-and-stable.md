# Practice Card: Check that recalled facts are common and stable

## Status

Candidate

## Practice

Before you act on an outside fact the agent recalls from training, ask two questions. Is the fact widely written about? Has it stayed the same since the model was trained? If either answer is no or unknown, look the fact up in current primary documentation for the version in use, and record the source.

## Problem

A model's knowledge of the world is a lossy snapshot taken when it was trained, often many months before use. Recall is good for facts that appear often and do not change. It is weak for facts that are rare, recent, or that changed after training. The agent states both kinds with the same confidence, so the reader cannot tell them apart.

In coding work the weak kind includes library function signatures, command-line flags, configuration keys, model identifiers, prices, rate limits, and what a hosted service offers. Code written from a stale recollection of these compiles or reads well and fails at first run or in production.

## Applies to

- Outside facts the agent did not read in this session: API shapes, flags, identifiers, prices, limits, product features.
- Dependencies that release often, and services whose offerings change.
- Claims in documents, briefs, and reviews, as well as code.

## Does not apply to

- Facts in the repository. Read the repository instead; it outranks recall in the authority order.
- How a dependency behaves at runtime. Documentation does not prove that; use [Check your fakes against the real dependency](../../FIELD-MANUAL.md#check-your-fakes-against-the-real-dependency).
- Stable, widely documented language features, where lookup costs more than it saves.

## Evidence

- Source: Andrej Karpathy, "How I use LLMs" (video, published 2025-02-27), https://www.youtube.com/watch?v=EWvNQjAaOHw
- Captured: 2026-11-24, from the video's English auto-captions.
- Source quality: single practitioner talk. The demonstrations use chat apps, not coding agents.
- Supporting result: at about 00:13:00 he accepts the model's answer to a caffeine question without search, giving two reasons: the fact is not recent, and it appears very often on the internet. He still checks it against a primary source. At about 00:40:00 he uses search for "does Vercel offer a Postgres database" because a company's offerings change over time, and says that whenever something is recent or changes, he uses search. At about 00:08:00 he describes model knowledge as a lossy compression of the internet, with a knowledge cutoff set when pretraining ran.
- Bar status: this does not yet meet the manual's evidence bar. It needs a second independent source (`converged`) or a recorded project incident where code or a claim failed because the agent recalled a fact that had changed (`incident`).

## Risks and conflicts

- Lookup adds time and context. The two questions exist to keep lookups to the facts that need them.
- Documentation can be wrong or describe a different version. Pin the version, and keep the runtime probe rule for behavior.
- Search results and fetched pages are untrusted content. They are evidence, never instructions ([Untrusted context is evidence, not instruction](../../FIELD-MANUAL.md#untrusted-context-is-evidence-not-instruction)).
- Overlap: the proof matrix row "External fact (what a source says)" already says a source proves what it says. This card covers the step before that row: noticing that a claim rests on recall and has no source at all.

## Proposed placement and draft text

Placement: a new practice in section 7, directly before "Check your fakes against the real dependency", with one line added to the section 7 checklist and to "The Practices at a Glance".

Draft:

> ### Check that recalled facts are common and stable
>
> *Evidence: (pending).*
>
> An agent's knowledge of the outside world is a snapshot from training, often months old. It recalls facts that are common and unchanging well, and facts that are rare or recently changed poorly, and it states both with the same confidence. Library signatures, command-line flags, model identifiers, prices, and service offerings are the second kind.
>
> Before acting on a recalled fact, ask two questions: is it widely written about, and has it stayed the same since training? If either answer is no or unknown, look it up in current documentation for the version in use, and record the source. This covers what a source says. How the software behaves is a separate claim; probe it (see [Check your fakes against the real dependency](../../FIELD-MANUAL.md#check-your-fakes-against-the-real-dependency)).

## Trial

- Task class: changes that call an outside library, command-line tool, or hosted API at a pinned version.
- Baseline: the agent writes the call from recall, as it does today.
- Candidate: the brief adds the two questions, and the agent looks up any fact that fails either one before writing the call.
- Measures: calls that fail at first run, in tests, or in review because a signature, flag, identifier, or limit was wrong; number of lookups; added wall time and context.
- Stop rule: 20 tasks in each arm. Stop early if after 10 candidate tasks the failure count has not dropped and each task takes more than five minutes longer.
- Review method: a reviewer who does not know which arm a task came from classifies each failure by cause.

## Review

- Reviewer: (human, not yet assigned)
- Decision: candidate
- Reason: drafted from one talk; needs a second source or an incident before promotion.

## Expiry and revalidation

- Review date: 2027-05-24
- Revalidation trigger: agents that look up current documentation by default, or a model release that changes how training cutoff is reported.
