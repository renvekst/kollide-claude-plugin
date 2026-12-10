---
name: work-a-step
description: Work a step in Kollide. Use when the user wants to do, continue, draft or submit a step or sub-step in Concept OS, Investor OS, Market OS, Accelerator OS or Scale OS, or asks where a step stands.
---

Every Kollide OS is a sequence of steps, each with sub-steps numbered like `1.1` or `3.4`. Each OS has the same three tools on the Kollide connector:

| OS | Read | Work | Submit |
|---|---|---|---|
| Concept OS | `concept_read_step` | `concept_work_step` | `concept_submit_step` |
| Investor OS | `investor_read_step` | `investor_work_step` | `investor_submit_step` |
| Market OS, fund side | `market_read_step` | `market_work_step` | `market_submit_step` |
| Market OS, company side | `market_read_company_step` | `market_work_company_step` | `market_submit_company_step` |
| Accelerator OS, operator | `accelerator_read_step` | `accelerator_work_step` | `accelerator_submit_step` |
| Accelerator OS, member company | `accelerator_read_member_step` | `accelerator_work_member_step` | `accelerator_submit_member_step` |
| Scale OS | `scaleos_read_company_step` | `scaleos_work_company_step` | `scaleos_submit_company_step` |

To work a step:

1. **Read where it stands** with the OS's read tool. If the tool says which concept, fund, cohort or company to pick, show the user the choices it returns and use the one they name.
2. **Get the task card** with the work tool: the task, the questions, the inputs already on record and the quality bar.
3. **Draft the answer** from what is on record and what the user tells you. Answer every question on the card, and say which inputs you used.
4. **Show the draft to the user** and change it until they are satisfied.
5. **Submit** with the submit tool. Kollide checks the draft against the step's own rules and returns what passed, what is missing and a link.
6. **Tell the user** what passed and what is missing, and where in Kollide to confirm it. A submitted draft is a proposal: nothing is saved to their records until a named person confirms it in Kollide.

If a tool answers that nothing was found, say plainly what is missing (for example, no fund picked or no company workspace yet) and that it is set up in Kollide.
