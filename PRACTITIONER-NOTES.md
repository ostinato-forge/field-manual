# Practitioner Notes

Techniques the author uses and believes work. This file is opinion.

## What this is

This file holds techniques I use when I build products with AI coding agents. They are my opinion. I use them because I see them work on my own projects. No outside source checks them, and they have not gone through the review in [PRACTICE-LIFECYCLE.md](PRACTICE-LIFECYCLE.md). Nothing here is a practice of the manual.

The manual sets an evidence bar for every practice. These notes sit outside that bar on purpose. The manual keeps its promise, and I still have a place for what I do. A note that later earns evidence can enter the manual as a candidate.

Each note has the same parts: what I do, the prompt in general form, when I use it, and why I think it works. Some add a caution. Most name the closest practice in the manual. The prompts are starting points. Replace the bracketed parts and change the wording to fit your project.

## Getting better thinking from the agent

### Convene a panel before you commit to a design

**What I do:** Before I settle a product design, I have the agent run a discussion among several people. Each one speaks for one point of view. The agent reports back once they reach reasonable agreement.

**The prompt, in general form:**

> Form a discussion panel to review [the design]. Give it one member for each point of view that matters here, such as users, security, adoption and UX, and integration. Make each member a specific person: a role with a clear position, or a known expert whose way of thinking fits the problem. Have them discuss the design with each other. Stop when they reach reasonable consensus, or when the remaining disagreements are clear. Then give me the panel's feedback: what they agree on, where they still disagree and why, and what they would change.

**When I use it:** A design has several stakeholders, and I cannot see every trade-off myself.

**Why I think it works:** A single review tends to speak from one point of view and smooth over conflicts. When each concern has a named owner, the agent argues the concerns against each other. The stopping rule keeps the discussion from ending at the first agreement, and from running without end.

**Variations:** Ask one named thinker for a view on a single question. Or ask the agent to split its own view into several positions and let them argue.

**A caution:** I choose the points of view, or I ask for them to be researched from the real jobs. A roster the agent makes up on its own tends to repeat what it already believes (see [I-15](INCIDENTS.md#i-15-the-invented-roster)). A panel is still one model, so it does not replace a separate reviewer.

**Related in the manual:** [Separate who builds from who evaluates](FIELD-MANUAL.md#separate-who-builds-from-who-evaluates), [Design agent roles from real professions](FIELD-MANUAL.md#design-agent-roles-from-real-professions).

### Set the bar before the work starts

**What I do:** I name the standard the result has to meet, and I pick one higher than a normal draft. For design work I ask for something a demanding expert reviewer would accept.

**The prompt, in general form:**

> Hold this work to the standard of [a demanding reviewer, such as a professor in the field or a principal engineer]. Mark every statement as proven, decided, or open. Tell me what that reviewer would reject, and fix it before you show me the result.

**When I use it:** At the start of design or analysis work that other people will rely on.

**Why I think it works:** With no stated bar, the agent aims for a plausible answer. A named reviewer gives it a concrete standard. The three labels keep the open items in view.

**Related in the manual:** [Claims outrun proof in strategy too](FIELD-MANUAL.md#claims-outrun-proof-in-strategy-too), [Define the pass before you run it](FIELD-MANUAL.md#define-the-pass-before-you-run-it).

### Ask for disagreement when you offer your own idea

**What I do:** When I propose an idea, I ask in the same message for an honest judgment. I say plainly that I do not want agreement for its own sake.

**The prompt, in general form:**

> Here is my idea: [idea]. Tell me what you actually think. Do not agree to be agreeable. If the idea is weak, say so and say why. If you see a better option, name it. Is this worth the effort?

**When I use it:** Whenever I am attached to an idea. That is when I need the check most.

**Why I think it works:** An agent leans toward the person it works with. Asking up front costs one sentence. It changes the answer more than asking later, when both of us have put work into the idea.

**Related in the manual:** [The agent's job is to sharpen the thesis, not agree with it](FIELD-MANUAL.md#the-agents-job-is-to-sharpen-the-thesis-not-agree-with-it), [Ignoring the agent's pushback](FIELD-MANUAL.md#ignoring-the-agents-pushback).

### Sort each hard question into a decision or an experiment

**What I do:** When a design question stalls, I ask which kind of question it is. Some are value calls, and I make them. Others have an answer in data, and we run something to get it.

**The prompt, in general form:**

> List the open questions in [this design]. For each one, say whether it is a value call for me to make or a question we can test. For each question we can test, propose the smallest test and say what result would change the design. If you are about to ask me to choose between two poor options, first check whether a measurement is missing.

**When I use it:** A discussion goes in circles, or I am offered a choice I cannot make with what I know.

**Why I think it works:** Arguing over a question that data can settle wastes time. Testing a question that is really about values produces a number nobody needed. Naming the kind first sends each question to the right place.

**Related in the manual:** [Define the pass before you run it](FIELD-MANUAL.md#define-the-pass-before-you-run-it).

### Split a forced choice into its separate questions

**What I do:** When I am stuck between two options and neither feels right, I ask whether the choice bundles several questions together.

**The prompt, in general form:**

> We are stuck between [A] and [B]. Before you pick one, check whether this choice bundles several separate questions. List them. Then show which combinations are possible beyond A and B.

**When I use it:** A choice between two options has stalled for more than one round.

**Why I think it works:** A stuck choice often hides two or three independent questions. Once they are split, a third option usually appears.

### Have the agent design its answer before it reads the earlier work

**What I do:** When earlier work exists, such as an older version or a previous attempt, I have the agent write its own design first. Then it reads the earlier work and compares the two.

**The prompt, in general form:**

> Before you open [the earlier work], write the design you would choose for [the goal] and commit to it. Then read the earlier work and judge it against your design. Reuse only the parts that are clearly better and cleanly separable. Where the earlier work beats your design, say so and revise your design.

**When I use it:** Rebuilds, and any time a new design could inherit an old one by default.

**Why I think it works:** An agent that reads the old design first tends to rebuild it. An agent that has written its own design has something to compare against.

**A caution:** The agent still has to know the earlier work exists, so it does not build a second copy by accident. Tell it where the work is, then have it design, then have it read.

**Related in the manual:** [Critique what exists](METHOD.md#7-critique-what-exists).

### Have the agent repeat the request back

**What I do:** Before a large task starts, I have the agent restate the request in its own words.

**The prompt, in general form:**

> Before you start, restate this request in your own words: the goal, what done looks like, and what is out of scope. Ask about anything that is unclear. Wait for my reply.

**When I use it:** Long or loosely worded requests, and any request I am about to hand to several agents.

**Why I think it works:** I write requests fast. The restatement shows a misunderstanding in a minute, before it costs an hour. It also gives me a cleaner brief to pass on.

**Related in the manual:** [Specs before code](FIELD-MANUAL.md#specs-before-code).

### Have two agents work on a problem together

**What I do:** For a hard problem I put two agents on it, often from different model families. They exchange messages through a shared channel, such as a file both can read and write, and they bring me one proposal.

**The prompt, in general form:**

> Work on [the problem] with [the other agent] through [the shared channel]. Treat each other as peers. Share your evidence, challenge each other's reasoning, and reach a reasonable consensus. Bring me one proposal, with any disagreement that remains and the reason for it. Change nothing that needs my approval until I answer.

**When I use it:** A problem has more than one plausible answer, and a single agent keeps returning the same one.

**Why I think it works:** Two agents catch each other's mistakes and stale assumptions, and different models fail in different ways. I read one proposal in place of two long sessions.

**A tool for it:** One disclosure: I maintain [agent-collab](https://github.com/ostinato-forge/agent-collab), an open-source protocol for two coding agents that work in one repository. One agent architects and one builds, and branches and pull requests are the contract between them. Any shared channel that both agents can read and write does the same job.

**A caution:** Agreement between two agents is still agent output, and the decision stays with me. Say in advance who has the final call when they cannot agree. Watch the cost, because two agents in conversation can spend a lot.

**Related in the manual:** [Builder/reviewer separation](FIELD-MANUAL.md#builderreviewer-separation), [AI can veto but cannot approve](FIELD-MANUAL.md#ai-can-veto-but-cannot-approve).

### Ask whether the session is exploring or finishing

**What I do:** Partway through a long session, I ask whether we are still doing the work that moves the project, or looking at interesting side topics.

**The prompt, in general form:**

> Stop for a moment. List what we have done in this session. Mark each item as work that moves [the goal] forward or as exploration. Which dull task would move us furthest? Do that one next.

**When I use it:** A session feels lively and the plan has not moved.

**Why I think it works:** Exploration feels productive to me and reads as productive from the agent. The dull pass, such as sorting, classifying, or checking each case, is usually where the progress is.

## Product craft

### Name the user, the problem, the substitute, and the change

**What I do:** Before any feature discussion, I write down who the user is, what problem they have, what they use today, and what they will do differently once the product exists.

**The prompt, in general form:**

> Before we list features for [the product], write four things: who the user is, what problem they have today, what they use now in its place, and what they will do differently once this exists. Mark each one as a fact with its source or as a guess.

**When I use it:** At the start of any product or large feature.

**Why I think it works:** Most weak product ideas fail on one of these four. The substitute is the one people skip, and it shows whether anyone needs the product.

**Related in the manual:** [Decide what is worth building](METHOD.md#6-decide-what-is-worth-building), [PRODUCT-DIRECTOR-MODE.md](PRODUCT-DIRECTOR-MODE.md).

### Write the smallest complete journey before any feature list

**What I do:** I describe one user journey from the first step to real value, and I let that journey decide what gets built first.

**The prompt, in general form:**

> Describe the smallest journey in which [the user] gets real value from [the product], step by step, from the first screen or command to the result. Keep only the steps the journey cannot work without. Then list what we must build for that journey and nothing else.

**When I use it:** Before planning the first build of anything a person will use.

**Why I think it works:** A feature list has no order and no end. A journey has both.

**Related in the manual:** [First slice before breadth](FIELD-MANUAL.md#first-slice-before-breadth).

### Work backwards from the finished product

**What I do:** I plan from the finished product in daily use, and I ask what we should have built to get there.

**The prompt, in general form:**

> Imagine [the product] finished and in daily use by [its users]. Describe what it does and how they use it. Now look back from that point. What should we have built first? What should we never have built? What would we regret skipping? Turn the answers into a full plan. Keep the whole product in the plan and put the work in order.

**When I use it:** Planning a product I intend to build completely.

**Why I think it works:** Planning forward from a small first version tends to design that version and stop. Looking back from the finished product shows the structure the whole product needs, so early choices do not block later ones.

**A caution:** This sets the plan. The first thing built is still one small slice.

**Related in the manual:** [Sequence work, keep the bar](FIELD-MANUAL.md#sequence-work-keep-the-bar), [First slice before breadth](FIELD-MANUAL.md#first-slice-before-breadth).

### Picture the product in use at a real organization

**What I do:** I ask the agent to place the product inside a realistic organization and describe how it would be used there.

**The prompt, in general form:**

> Imagine [the product] in production at [a kind of organization]. Describe a realistic setup: the tools and processes they already have, who would run this, and how it fits their day. Then tell me what benefit they would see and what would stop them from adopting it.

**When I use it:** I can describe what a product does and cannot yet say why an organization would adopt it.

**Why I think it works:** A concrete setting exposes integration and adoption problems that a feature description hides.

**Related in the manual:** [Validate UX and customer value](METHOD.md#16-validate-ux-and-customer-value).

### Have a persona play the user

**What I do:** Before real users see the product, a separate agent acts as the intended user. First it reads the specification and attacks it. Later it uses the working build against scenarios whose pass criteria were written first.

**The prompt, in general form:**

> Act as [a specific user: role, skill level, goal, and what makes them impatient]. [Read this specification / Use this build] as that person would. Follow these scenarios: [scenarios with pass criteria]. Report where you got stuck, what you misunderstood, and where you would give up. React as the user would. Do not fill gaps with what you know about how the product is meant to work.

**When I use it:** After the specification is written, and again when a build is usable.

**Why I think it works:** The builder knows too much to see what confuses a new user. A persona with a stated skill level and goal finds a share of those problems cheaply.

**A caution:** A persona is a stand-in. It clears the obvious problems, so real users spend their time on the ones only they can find.

**Related in the manual:** [Validate UX and customer value](METHOD.md#16-validate-ux-and-customer-value), [Builder/reviewer separation](FIELD-MANUAL.md#builderreviewer-separation).

### Be the first user before the first user

**What I do:** Before I show a product to its first real user, I go through all of it myself as that person would, from a clean start to the end, and I record every rough edge.

**The prompt, in general form:**

> I am going to use [the product] end to end as [the intended user] would. Start me from a clean setup. Do not help me past a problem. Record each rough edge I hit, and we fix them after the run.

**When I use it:** Right before a first real user sees the product.

**Why I think it works:** A first user's attention is scarce. Spending it on problems I could have found myself wastes it.

**Related in the manual:** [Live verification is the definition of done](FIELD-MANUAL.md#live-verification-is-the-definition-of-done).

### Ask what excellent looks like before you accept a score

**What I do:** When the agent proposes a score for quality, I first ask it to describe excellent work in concrete terms.

**The prompt, in general form:**

> Before we score [the work], describe what excellent looks like for it, in concrete terms a reviewer could check. Then describe what acceptable looks like. Now tell me whether the proposed score can tell those two apart, and how we would know the work is getting better.

**When I use it:** Any time a number is about to stand in for quality.

**Why I think it works:** A score is easy to produce and easy to trust. When nobody can say what excellent is, the number measures something else.

**Related in the manual:** [Define the pass before you run it](FIELD-MANUAL.md#define-the-pass-before-you-run-it), [Match proof to the claim](FIELD-MANUAL.md#match-proof-to-the-claim).

### Use outcomes you already accepted as the answer key

**What I do:** To test whether an automated judgment can be trusted, I run it on cases I have already judged myself and compare.

**The prompt, in general form:**

> To test [the tool or check], use cases I have already judged: [work I accepted, fixes I merged, results I rejected]. Run it on those and compare its verdicts with mine. Report how often they agree, and show me each case where they differ.

**When I use it:** I need to know how good a checker or reviewer is, and no labeled test set exists.

**Why I think it works:** Building a labeled test set is slow. My past decisions are a free one, and they reflect the bar I actually apply.

**A caution:** Past decisions include my mistakes. I treat each disagreement as a question and look at the case.

**Related in the manual:** [Route each task class by measured pass rate](FIELD-MANUAL.md#route-each-task-class-by-measured-pass-rate).

### Lead a demo with what the product does

**What I do:** In a demo or pitch, I open with the product doing its main job on a real case. I keep its limits for the questions.

**The prompt, in general form:**

> Plan the demo for [the product]. Open with one real case where it does its main job, and show the result. Hold the limits and the cases it declines until someone asks. Prepare a short, honest answer for each one.

**When I use it:** Any demo, pitch, or first page of a README.

**Why I think it works:** An audience wants to see what the product does. Opening with limits makes a working product sound broken.

**A caution:** This is about order. Every claim still needs proof, and the limits are stated in the written material.

**Related in the manual:** [Claims outrun proof in strategy too](FIELD-MANUAL.md#claims-outrun-proof-in-strategy-too).

## Staying on track

### Keep one source of truth for the project

**What I do:** I have the agent create one document that holds the goal, the decisions, the current state, and the next step. Both of us treat it as the truth.

**The prompt, in general form:**

> Create [a ground truth document] for this project: the goal, the decisions made and why, the current state, and what is next. From now on it is the source of truth. When a conversation changes a decision, update the document in the same step. When the document and the conversation disagree, tell me.

**When I use it:** Any project that will run longer than one session.

**Why I think it works:** A conversation is long, and it gets cut. One document that both sides keep current survives across sessions and across agents.

**Related in the manual:** [Structured artifacts bridge sessions](FIELD-MANUAL.md#structured-artifacts-bridge-sessions), [Don't accumulate decisions in conversation](FIELD-MANUAL.md#dont-accumulate-decisions-in-conversation).

### Ask for a status tracker you can open at any time

**What I do:** On a large build, I have the agent keep a tracker that I can read without asking.

**The prompt, in general form:**

> This is a large piece of work. Keep a status tracker at [location]: each task, its state, what is blocked and on what, and the next step. Update it whenever a task starts, finishes, or gets blocked. I will read it without asking you.

**When I use it:** Builds with more than a handful of tasks, or with several agents.

**Why I think it works:** On a long build the agent works faster than I can follow. A tracker lets me check progress without interrupting the work, and a gap in it is a signal.

**A caution:** A tracker the agent writes is a claim. I spot-check it against the repository.

**Related in the manual:** [Update state with the code](FIELD-MANUAL.md#update-state-with-the-code), [Verify the builder's report against the repository](FIELD-MANUAL.md#verify-the-builders-report-against-the-repository).

### Name the stage in every report

**What I do:** I give the agent the list of stages a build goes through, and I have it name the current stage and the next one in each report.

**The prompt, in general form:**

> Our stages are: [the stages in order]. In every status report, name the stage we are in and the stage that comes next. Do not skip a stage without asking me. If a stage looks unneeded, say why and let me decide.

**When I use it:** Every build that has reviews or tests between design and release.

**Why I think it works:** Agents drift toward building. Naming the stage each time makes a skipped review or test visible at once.

**Related in the manual:** [Human stop points](FIELD-MANUAL.md#human-stop-points).

### Run a rough-edge loop with a stop rule

**What I do:** When a product works in principle, I have the agent run it on a real case, fix what is rough, and repeat until a full run is clean. It stops only for decisions that are mine.

**The prompt, in general form:**

> Run [the product] against [a real case]. Note every rough edge. Fix them, run again, and repeat until a full run is clean. Stop and ask me if a fix needs a design or architecture change, or if you need a decision. Otherwise keep going.

**When I use it:** Before other people judge the product, even when it is a prototype.

**Why I think it works:** Polish is many small fixes, and most of them do not need me. The stop rule keeps me in the decisions that matter.

**Related in the manual:** [Live verification is the definition of done](FIELD-MANUAL.md#live-verification-is-the-definition-of-done), [Stop before anything irreversible or outward-facing](FIELD-MANUAL.md#stop-before-anything-irreversible-or-outward-facing).

### Estimate from the measured pace

**What I do:** I ask for estimates based on how long comparable work took on this project.

**The prompt, in general form:**

> Estimate [the work] from this project's own history: how long comparable batches took here, from start to accepted. Show the comparison you used, and add a margin. Do not estimate from how long a person would take by hand.

**When I use it:** Any time I ask how long something will take.

**Why I think it works:** An agent's default estimate assumes a person writing code by hand, and it is far off for agent-built work. The project's own history is closer.

**Related in the manual:** [Measure total cost to an accepted outcome](FIELD-MANUAL.md#measure-total-cost-to-an-accepted-outcome).

### Set one plain-language rule for everything the agent writes

**What I do:** I put one writing rule in the project guide, and it applies to every reply, document, comment, and commit message.

**The prompt, in general form:**

> Write everything in plain English: short sentences, common words, the answer first. Define a technical term the first time you use it. Leave out filler, praise, slogans, and sales language. A reader whose first language is not English should follow it on the first read.

**When I use it:** Always. It goes in the project guide on day one.

**Why I think it works:** Agent prose inflates by default. I read hundreds of reports, and plain ones are faster to read and make a weak claim easier to spot. The same rule improves what users read.

**Related in the manual:** [The project guide](FIELD-MANUAL.md#the-project-guide).
