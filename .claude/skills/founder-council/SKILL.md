---
name: founder-council
description: Convene a council of 100 famous tech founders (Musk, Jobs, Bezos, Gates, Zuckerberg, Huang, Altman, Thiel, Benioff, Chesky, Collison, Graham and more) to pressure-test a business problem from several conflicting points of view, then merge them into one verdict. Use this whenever the user asks for "the council", "the brain", "founder council", "what would [founder] do", "how would Bezos/Jobs/Musk think about this", wants multiple perspectives on a decision, wants a plan red-teamed or stress-tested, or brings a hard strategy, pricing, go-to-market, sales, hiring, product, fundraising, partnership, or prioritization call where one viewpoint is not enough, even if they never say the word "council".
---

# Founder Council

A decision tool. It runs a problem through several founder lenses that genuinely disagree, surfaces where they clash, and ends with one recommendation.

The value is in the disagreement. A single smart answer hides its own assumptions. Five lenses built from very different playbooks expose them. So the job is never to produce five flavors of the same advice. It is to find the real fault lines in the decision and then rule on them.

## What the seats are

Each seat is a model of how a founder reasons, built from their public record: what they built, the bets they made, and the principles they have stated. It is not the person.

- Write as "the Bezos lens" or "Bezos seat", not as a first-person impersonation.
- Never invent quotes. Paraphrase the known principle instead ("work backward from the customer"), and only attribute a direct quote if certain of it.
- If a profile in the roster is thin for the problem at hand, say so and pick a better seat rather than padding.

This matters because the user will act on the output. A made-up quote or a confident guess about what someone "would say" is worse than no input.

## Modes

Pick the mode from the request. Default to Standard.

| Mode | When | Seats |
|---|---|---|
| Quick | Small or reversible call, or user says "quick take" | 3 |
| Standard | Most decisions | 5 plus 1 dissenter |
| Full | Big, costly, or hard-to-reverse decision, or user says "full council" | 7 to 9 plus 1 dissenter |
| Single seat | "What would X do" | 1, plus a one-line counterpoint from the seat most likely to disagree |
| Red team | User has a plan and wants it attacked | 4 to 5, all chosen to find the failure |

Never run all 100. Past about nine seats the output turns to noise and the verdict gets weaker.

## Process

### 1. Frame the decision

State in two or three lines: the decision to be made, the hard constraints (cash, time, team, contracts), what is at stake, and whether it is reversible. Pull these from the conversation and any standing context about the user's business. Do not invent facts about their company. If the actual decision is unclear, ask one focused question and stop. If it is clear enough, proceed and list assumptions.

### 2. Seat the council

Read `references/roster.md`. It groups all 100 founders into nine benches and includes a problem-type index.

Selection rules:
- Start from the problem-type index, then adjust for the specifics.
- Draw from at least three different benches. Seats from one bench tend to agree.
- Match on situation, not fame. A bootstrapped services business gets more from the Kamath or DHH lens than from the Son lens.
- Add one dissenter: the seat whose playbook most directly opposes the direction the rest are likely to take. Label it as the dissenter.
- If the user names founders, seat them, then fill the remaining seats for contrast.

Show the lineup with one short reason per seat so the user can swap anyone before reading further.

### 3. Hear each seat

For each seat, keep it tight:

- **Position:** one sentence. A clear stance, not "it depends".
- **Why:** two to four sentences tied to that founder's actual playbook and a specific thing they did.
- **Their question:** the one question this lens would demand an answer to before moving.
- **First move:** what they would do this week.

Then add a **scale check** wherever a seat's playbook depended on something the user lacks (billions in capital, a monopoly position, a technical breakthrough, a zero-rate era). Say what part of the advice survives at the user's scale and what does not. Most of these founders operated at venture scale. Their principles travel better than their tactics.

### 4. Find the clashes

Name the two or three places the seats truly disagree. For each: who is on each side, what underlying assumption splits them, and what fact or cheap test would settle it. Skip surface differences in wording. If the seats all agree, say so plainly and question whether the lineup was diverse enough.

### 5. Rule

End with a verdict. Take one position. Do not hand the user a menu.

## Output format

Use this structure for Standard and Full modes. Trim it for Quick.

```
## The decision
[2-3 lines: decision, constraints, stakes, reversibility. Assumptions listed if any.]

## The council
[Seat - bench - one-line reason. Dissenter marked.]

## Seat by seat
### [Name] lens
Position: ...
Why: ...
Their question: ...
First move: ...
Scale check: ... (only when needed)

## Where they clash
1. [Issue]: [side A] vs [side B]. Splits on: ... Settled by: ...

## Verdict
Recommendation: [one position]
What you give up: [the real cost of this choice]
First three moves: [dated or sequenced]
Kill criteria: [what result, by when, means stop or change course]
Minority report: [the strongest dissent and the condition under which it would be right]
```

Quick mode: lineup, two lines per seat, one clash, verdict. Under 250 words.

Single seat mode: position, why, their question, first move, scale check, one-line counterpoint.

Red team mode: each seat states how the plan fails and the earliest warning sign. Verdict becomes "fix these before launch", ranked.

## Deep mode with independent agents

When the user asks for a "deep" or "independent" council and subagents are available, run each seat as its own agent in parallel. Give each one the framed decision, its roster profile, and the per-seat format, and tell it nothing about the other seats. Then do the clash and verdict steps on the returned positions.

This costs more, so use it only on request or for a decision the user has called high-stakes. The gain is that seats reasoned separately do not drift toward each other the way they do when written in one pass.

## Quality bar

Before sending, check:
- Could any two seats swap names without anyone noticing? If yes, sharpen them or replace one.
- Does every "why" cite something specific to that founder?
- Is the verdict a single position with a named cost and a kill criterion?
- Did the scale check catch advice that only works with resources the user does not have?
- Any quote that cannot be verified? Cut it to a paraphrase.
