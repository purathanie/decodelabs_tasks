# Project 1: Zero-Shot & Few-Shot Data Extraction

## Goal
Build a prompt that converts messy, unstructured customer support emails into clean,
structured JSON — using only prompt design (no post-processing code to fix the output).

## Approach
- Used **delimiters** (`###`) to separate system instructions from raw customer email text,
  preventing the model from treating the email content as new instructions.
- Used **few-shot examples** (2 input/output pairs) inside the system prompt to teach the
  model the exact JSON structure and tone expected.
- Explicitly instructed the model to output **only valid JSON** with no conversational
  filler (e.g. no "Here is your JSON!").
- Added an explicit **null-fallback rule**: if a field isn't mentioned in the email, return
  `null` instead of guessing or inventing a value.
- Restricted `complaint_type` to a fixed enum list so complaints can be reliably grouped
  and sorted later.

## Fields Extracted
- `customer_name` (string)
- `order_number` (string or null)
- `complaint_type` (enum: LOGIN_ISSUE, PAYMENT_ISSUE, DELIVERY_ISSUE, PRODUCT_DEFECT, OTHER)
- `severity_level` (integer 1–5)
- `contact_phone` (string or null)

## Testing
Two test emails were used:

1. **Complete email** — included name, order number, complaint, and phone number.
   Result: all 5 fields extracted correctly.

2. **Incomplete email** — deliberately missing order number and phone number.
   Result: the model correctly returned `null` for both missing fields instead of
   inventing fake values — this was the critical pass/fail test from the brief.

See `/test_inputs` and `/test_outputs` for the raw inputs and resulting JSON.

## Key Learning
A confident, invented value (e.g. a fake order number) is more dangerous than an honest
`null` — a fabricated value could cause a support system to search for a non-existent
record, or worse, silently match the wrong customer's data. Explicit null-handling in
the prompt protects downstream systems from this kind of silent data corruption.

## Tooling
Tested in Google AI Studio using the Gemini model, with the full prompt placed in
System Instructions.