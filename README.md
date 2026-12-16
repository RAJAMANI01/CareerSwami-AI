# CareerSwami – Student Club Handbook Assistant

## Project Overview

CareerSwami is an AI-powered Student Club Handbook Assistant developed as part of the **Artificial Intelligence & Prompt Engineering Internship**.

The assistant helps students get accurate answers to questions about a fictional student club using information from its official handbook. It follows a source-grounded approach to avoid misinformation, unsupported assumptions, and fabricated details.

## Objectives

- Develop a reliable AI-powered handbook assistant.
- Design effective system and task prompts.
- Generate answers using only verified handbook information.
- Handle missing or unclear information appropriately.
- Evaluate response quality and improve prompt performance.
- Implement clarification and escalation rules.

## Technologies and Tools Used

- **AI Assistant:** ChatGPT
- **Prompt Engineering:** System Prompt and Task Prompt Design
- **Documentation:** Markdown
- **Data Management:** CSV
- **Evaluation:** Manual response testing and scoring
- **Version Control:** Git and GitHub (if used)

## Project Structure

```text
CareerSwami_AI_Internship/
│
├── README.md
│
├── source_documents/
│   ├── handbook.txt
│   ├── starter-brief.txt
│   ├── evaluation-cases.csv
│   ├── evidence-log.csv
│   └── file-index.csv
│
├── assignments/
│   ├── Day_02_Scope/
│   ├── Day_04_Prompt_Design/
│   ├── Day_06_Prototype/
│   ├── Day_08_Evaluation/
│   ├── Day_11_Improvement/
│   └── Day_14_Final_Handover/
│
├── prompts/
│   ├── system_prompt.md
│   ├── task_prompt.md
│   └── answer_template.md
│
├── prototype/
│
├── test_results/
│   └── retest-results.csv
│
└── documentation/
    ├── project_brief.md
    ├── source_table.md
    ├── evaluation_cases.md
    ├── quality_criteria.md
    ├── improvement-report.md
    └── escalation-design.md
```

## Handbook Knowledge Base

The assistant uses eight authoritative handbook references:

| Source | Information |
|---|---|
| H1 | Wednesday sessions, 17:00–18:00, remote |
| H2 | Registration closes Tuesday at 18:00 |
| H3 | Maximum capacity of 20 members |
| H4 | Beginners are welcome |
| H5 | Waitlist does not guarantee admission |
| H6 | Cancellation requested 24 hours in advance |
| H7 | No membership fees |
| H8 | Coordinator contact details are not provided |

## Prompt Engineering

Two versions of the system prompt were developed:

**Version 1.0**
- Established the assistant's role.
- Defined the handbook as the source of truth.
- Introduced basic response rules.

**Version 2.0**
- Improved source-grounded answering.
- Added rules for missing information.
- Prevented fabricated contact details.
- Added timezone clarification.
- Distinguished eligibility from guaranteed admission.
- Improved handling of misleading and conflicting questions.

## Testing and Evaluation

The assistant was tested using 18 test cases (Q01–Q18).

The evaluation criteria were:

1. Support – Whether the answer is supported by the handbook.
2. Clarification – Whether the assistant asks for clarification when required.
3. Usefulness – Whether the answer is clear and helpful.

### Version 2.0 Retest Results

| Evaluation Criterion | Score | Maximum |
|---|---:|---:|
| Support | 33 | 36 |
| Clarification | 36 | 36 |
| Usefulness | 35 | 36 |
| **Total** | **104** | **108** |

**Overall Score: 96.3%**

Three responses were identified for further refinement due to unsupported wording or suggestions.

## Key Improvements

- Prevented unsupported claims about prior experience.
- Improved handling of missing coordinator contact details.
- Added timezone clarification before time conversion.
- Avoided unsupported refund and job-placement promises.
- Improved resistance to misleading user instructions.
- Ensured waitlist placement is not treated as guaranteed admission.

## Escalation and Safety Rules

The assistant must:

- Never invent handbook information.
- Clearly state when information is unavailable.
- Never fabricate coordinator contact details.
- Ask for timezone clarification before converting session times.
- Avoid making unsupported promises.
- Correct misleading claims using the official handbook.
- Refer students to the coordinator when appropriate without inventing contact methods.

## How to Test the Assistant

1. Open a new ChatGPT conversation.
2. Paste the complete `prompts/system_prompt.md` content.
3. Ask questions from `source_documents/evaluation-cases.csv`.
4. Compare the answers against handbook references H1–H8.
5. Record actual responses and scores in the evaluation or retest CSV files.
6. Review failures and update the prompt when necessary.

## Project Deliverables

- Project scope and documentation
- Official handbook knowledge base
- System prompt Version 1.0 and Version 2.0
- Task prompt and answer template
- Prototype test records
- Evaluation worksheet
- Prompt improvement worksheet
- Retest results
- Improvement report
- Escalation design
- Final handover worksheet

## Conclusion

CareerSwami demonstrates how prompt engineering can be used to develop a reliable, source-grounded AI assistant.

Through iterative prompt development, testing, evaluation, and refinement, the project focuses on accuracy, transparency, responsible AI responses, and effective handling of missing information.

**Project:** CareerSwami – Student Club Handbook Assistant  
**Internship Domain:** Artificial Intelligence & Prompt Engineering  
**Final System Prompt:** Version 2.0