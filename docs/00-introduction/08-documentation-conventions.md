[Home](../../README.md) › [Introduction](README.md) › Documentation conventions

# Documentation conventions

Every task page follows the same structure, and every flowchart uses the same notation. Reference pages describe screens, fields and rules, and do not always include a procedure.

## Page structure

| Element | Content |
|---|---|
| **Objective** | The purpose of the task |
| **Role** | The role authorised to perform the task |
| **Navigation** | The menu path, for example **Catalog > Models** |
| **Prerequisites** | The conditions that must be met before the task starts |
| **Conditions** | What must be true for the task to succeed, and what happens if it is not |
| **Process flow** | A flowchart of the task, including validation and exceptions |
| **Procedure** | The numbered steps |
| **Screen reference** | A sample screen with numbered elements, and a table that explains each number. For a form, the table also shows which fields are required |
| **Key points** | Rules and limits to remember |
| **Troubleshooting** | Common issues and their resolution |
| **Outcome and related task** | The result of the completed task, and another task that often follows it |
| **Links at the end of the page** | The previous and next pages, in the order of the menu |

## Flowchart notation

![Flowchart legend. White with a number: user action. Yellow: decision or validation. Green: successful outcome. Orange: action required. Red: error or irreversible outcome. Grey: pending or inactive. White: AI4I Orchestrate action. Navy: start or next task.](../assets/pic-legend.svg)

Each column identifies who performs the action. The numbers correspond to the steps of the procedure.

## Colour coding

Each step of the [functional flow](../../README.md#functional-flow) has its own colour. The flowcharts and screens of a section use the colour of its step. Green, amber and red are used only for a status or a result: green for successful, amber for action required, and red for an error or a permanent change.

## Screens

Screens are illustrations that use sample data. Where a screen has numbers, they correspond to the rows of the table that follows it. The main sample institution is Department of Agriculture. Lists and comparisons also show other sample institutions.

## Number formats

| Value | Format | Example |
|---|---|---|
| **Usage** | K (thousand), M (million), B (billion), followed by the unit | 6.2M of 10M tokens |
| **Requests** | Full number with separators | 48,200 |
| **Amounts of ₹1 lakh or more** | L (lakh = 100,000) and Cr (crore = 10,000,000) | ₹10L, ₹2.4Cr |
| **Amounts below ₹1 lakh** | Full number with separators | ₹80,000 |
| **Percentages** | One decimal place at most | 98.4% |
| **Dates and times** | Day, month, year and 24-hour time | 15 Jan 2027, 09:58 |

Input fields accept full numbers only. For example, enter `10000000` for 10M.

## Key points

Values described as *default* are configurable for each deployment. Confirm the values that apply to your deployment with the implementation team.

## Related task

Return to the [Introduction](README.md).

---

← [Troubleshooting](07-troubleshooting.md) &nbsp;|&nbsp; [Model Management](../01-model-management/README.md) →
