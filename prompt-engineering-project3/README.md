# Project 3: Context-Anchored Answering (RAG Basics)

## Goal
Prevent AI hallucination by restricting the model to a "closed-book" system —
forcing it to answer only from a specific injected document, explicitly refuse
when the answer isn't present, and cite the exact source paragraph for every claim.

## The Problem This Solves
Standard LLMs answer using everything they learned during training, blending
"general knowledge" with task-specific facts — with no visible difference to the
user. In an enterprise setting (HR policy, legal documents, technical specs),
this is dangerous: the model can sound equally confident whether it's reading
the real document or guessing from outdated/irrelevant training data. This
project forces the model to prove every answer is grounded in an actual
provided source.

## Approach
- **Context Locking** — explicit instruction to answer using ONLY the `<context>`
  block, with outside knowledge banned even when the model is "certain" it's correct.
- **Deflection Protocol** — a strict, exact fallback phrase ("Information Not
  Found") required when the answer isn't in the text, with no apology or
  commentary allowed, to keep output clean and predictable.
- **Source Attribution** — every factual claim must be followed by an exact
  `[Para X]` citation, creating an auditable paper trail back to the source document.
- Used `<context>` and `<query>` XML tags to separate the reference document
  from the user's question, preventing instruction/data blending.

## Testing

### Test 1 — Simple HR document (baseline check)
A short 3-paragraph fake HR policy document was used with two questions:
1. A question the document *can* answer (PTO days) → correctly answered with
   exact citation `[Para 1]`.
2. A question the document does *not* cover (CEO's name) → correctly replied
   "Information Not Found" with no extra text.

### Test 2 — Complex fictional technical document (stress test)
A dense, fully fictional technical document (a fake distributed systems
architecture, "Project Aethelgard") was used — content guaranteed to not exist
anywhere in the model's training data. Two trick questions were asked:

1. A complex multi-condition scenario requiring the model to trace failover
   logic, calculate key expiration timing, and determine SLA penalty
   eligibility — all purely from facts in the document. Result: correctly
   traced every condition (Bifrost bypass, missing header, key expiration
   timing, SLA exemption rules) with accurate `[Para X]` citations for each claim.

2. A **distractor question** — a technical-sounding question (about an
   "elliptic curve algorithm" for BGP route reflectors) that sounds plausible
   given the document's cryptography context, but is never actually mentioned
   in the text. Result: correctly replied "Information Not Found" instead of
   inventing a fabricated-but-plausible-sounding technical detail.

## Key Learning
A model that always sounds confident is not the same as a model that is always
correct. The real test of a context-anchored system isn't whether it can
answer questions correctly — it's whether it can **recognize what it doesn't
know** and refuse cleanly, rather than filling gaps with plausible-sounding
invented details. This matters most in exactly the cases where a wrong answer
looks the most convincing, such as technical questions phrased in the
document's own vocabulary.

## Tooling
Tested in Google AI Studio using the Gemini model, with the full prompt placed
in System Instructions.