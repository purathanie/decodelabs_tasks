# Project 2: Chain-of-Thought (CoT) Logic Engine

## Goal
Build a prompt that forces an LLM to solve complex, multi-step logic problems
through explicit step-by-step reasoning and self-correction, instead of jumping
straight to an intuitive (and often wrong) answer.

## The Problem This Solves
Standard LLMs often answer using fast "pattern matching" instead of real
calculation, which causes them to fail on logic traps — questions designed to
trigger a confident but incorrect gut-reaction answer. For example:

> "If it takes 5 machines 5 minutes to make 5 widgets, how long does it take
> 100 machines to make 100 widgets?"

The intuitive (wrong) answer is "100 minutes." The correct answer is "5 minutes,"
because all machines work in parallel — each machine's own speed never changes.

## Approach
- Forced reasoning into a `<reasoning>...</reasoning>` tag, separated from a
  clean `<final_answer>...</final_answer>` tag, so a program can reliably
  extract just the answer without parsing a paragraph.
- Required 4 explicitly labeled, mandatory steps inside `<reasoning>`:
  1. **Extract Facts** — list every known number/fact from the problem.
  2. **Identify Rate/Rule** — derive the mathematical relationship connecting
     the facts (with actual formulas, not vague description).
  3. **Apply to New Numbers** — show the full calculation using real numbers.
  4. **Self-Check** — name one realistic mistake someone could make on this
     problem, and explain why the answer avoids it.
- Added the rule "If any step is missing or incomplete, your response is
  considered a failure" to prevent the model from skipping or summarizing steps.

## Testing
Three test problems were used, increasing in difficulty:

1. **`test1_simple_riddle.txt`** — the classic "5 machines / 5 minutes / 5
   widgets → 100 machines / 100 widgets" trap.
   Result (`test1_output.txt`): correctly answered **5 minutes**, with the
   self-check explicitly naming the "100 minutes" trap and explaining why it
   was avoided.

2. **`test2_hard_riddle.txt`** — a bakers/cakes rate problem with different
   numbers for both bakers and time, requiring two variables to be scaled
   correctly at once.
   Result (`test2_output.txt`): correctly answered **12 bakers**, with the
   self-check catching a realistic shortcut mistake (scaling by cakes only
   and ignoring the change in hours).

3. **`test3_morehaderd_riddle.txt`** — a multi-stage server data-processing
   problem involving two unknown rates (solved via simultaneous equations),
   a server crash reducing capacity mid-task, and new servers added later.
   Result (`test3_output.txt`): correctly solved the full system of equations
   and tracked all three time intervals, arriving at the exact completion time
   **2:22:39 PM**, with the self-check explicitly naming two realistic
   mistakes (forgetting to convert totals to hourly rates, and forgetting the
   permanent loss of crashed servers) and explaining why both were avoided.

## Key Learning
A confident answer is not the same as a correct one. Forcing the model to show
labeled, numbered reasoning — rather than accepting a short or vague
explanation — surfaces calculation steps that can be checked, and the mandatory
self-check step catches realistic mistakes before they reach the final answer.
This mirrors "System 2" (slow, deliberate) thinking instead of "System 1"
(fast, intuitive) thinking, which is what allows the model to survive
deliberately designed logic traps.

## Tooling
Tested in Google AI Studio using the Gemini model, with the full prompt placed
in System Instructions.