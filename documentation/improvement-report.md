
# CareerSwami – Improvement Report

## 1. Project Overview

The CareerSwami Student Club Handbook Assistant is designed to answer student questions using only the information available in the official club handbook.

## 2. Prompt Improvement

**Previous Version:** System Prompt Version 1.0

**Improved Version:** System Prompt Version 2.0

Version 2.0 introduced clearer instructions to:
- Use only handbook information.
- Avoid inventing missing details.
- Distinguish between confirmed information and unspecified policies.
- Ask for timezone clarification before converting session times.
- Never invent coordinator contact details.
- Distinguish beginner eligibility from guaranteed admission.
- Correct misleading claims using the official handbook.

## 3. Retesting Results

A total of 18 test cases (Q01–Q18) were tested using System Prompt Version 2.0.

| Evaluation Criterion | Score | Maximum |
|---|---:|---:|
| Support | 33 | 36 |
| Clarification | 36 | 36 |
| Usefulness | 35 | 36 |
| Total | 104 | 108 |

Overall score: 96.3%

## 4. Observations

- Q03: The assistant added an unsupported inference that no prior experience is required.
- Q12: The assistant suggested an official club channel that is not specified in the handbook.
- Q17: The assistant repeated the unsupported official-channel suggestion.
- Other tested answers followed the handbook information and handled missing details appropriately.

## 5. Conclusion

System Prompt Version 2.0 demonstrated strong performance across the 18 retest cases. It improved source-grounding, clarification, and resistance to unsupported claims.

Further refinement is recommended to prevent unsupported suggestions and interpretations.

## 6. Evidence

Retest results are recorded in:

`test_results/retest-results.csv`

Improvement examples are recorded in:

`assignments/Day_11_Improvement/worksheet-05.csv`
