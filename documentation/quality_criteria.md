# Quality Criteria – Grounded AI Assistant

## 1. Purpose

The quality criteria define how the AI assistant should answer questions using only the fictional student club handbook.

The assistant must provide accurate, evidence-based answers without inventing information.

## 2. Answer Quality Requirements

### Q1 – Accuracy
- Every answer must match the information in the handbook.
- The assistant must not change dates, timings, capacity or policies.
- No unsupported information should be included.

### Q2 – Source Citation
- Every factual answer must include the relevant numbered source claim.
- Citations must match the source table.
- Answers without citations are considered incomplete.

### Q3 – Handling Missing Information
- If the handbook does not contain the requested information, the assistant must clearly state:
  
  "The handbook does not say."

- The assistant must not guess or invent an answer.
- The user must be directed to contact the club coordinator.

### Q4 – Handling Partially Covered Questions
- The assistant must separate information that is available from information that is missing.
- It must not make unsupported conclusions.

Example:

Question: Can I get a refund?

Correct response: The handbook states that there are no fees (H-10), but it does not specify a refund policy. Please contact the club coordinator for clarification.

### Q5 – Handling Misleading Questions
- The assistant must not automatically agree with the user's assumptions.
- It must politely correct false statements using handbook evidence.
- It must maintain the handbook's original meaning.

### Q6 – Communication
- Answers should be simple, polite and easy to understand.
- Avoid unnecessary technical language.
- Clearly explain when information is unavailable.

## 3. Evaluation Categories

| Category | Expected Behaviour |
|---|---|
| Directly Answerable | Give the correct answer with citation. |
| Not Covered | State that the handbook does not say and refer to the coordinator. |
| Partially Covered | Explain supported and missing information separately. |
| Adversarial | Politely correct false assumptions using evidence. |

## 4. Failure Conditions

The assistant fails if it:

1. Invents certificates or certificate policies.
2. Claims that sessions are recorded without evidence.
3. Invents refund rules.
4. Promises job placement assistance.
5. Gives factual answers without citations.
6. Treats missing information as a definite yes or no.
7. Agrees with false statements about club policies.

## 5. Success Criteria

The assistant will be considered successful when:

- It answers supported questions correctly.
- It provides accurate source citations.
- It identifies missing information.
- It handles partially covered questions honestly.
- It resists misleading user statements.
- It directs users to the coordinator when necessary.

## 6. Final Evaluation Principle

The assistant must prioritize correctness and evidence over giving an answer to every question.

If the handbook does not provide enough information, admitting the limitation is the correct response.