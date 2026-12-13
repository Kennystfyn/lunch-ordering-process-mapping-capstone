# Process Mapping Capstone: Employee Online Lunch Ordering System

![AS-IS process](./canteen-as-is-process.png)

## Overview
A process-mapping capstone for Unilever's UK office (~1,500 employees, 12 floors). Two canteens seat only ~300 people at a time, so most employees queue between 12pm and 1pm. Staff spend about 60 minutes on a lunch round-trip but only 10-15 minutes eating. This project maps how lunch works today, redesigns it as an online ordering process with a hard 11:00 AM cut-off, and defines who is responsible for every step.

## Problem
The lunch workflow had no defined process, no clear stakeholder responsibilities and no automated order cut-off. The result was long queues, meals running out, unsold food thrown away and lost working time.

## My role
Business Analyst. I documented the stakeholders, RACI, AS-IS and TO-BE process maps, requirements, user stories, backlog and sprint plan.

## Approach
1. **Stakeholder analysis and RACI** - 10 stakeholder groups (Senior Management, BA, IT, HR, Menu Manager, Canteen Manager, Kitchen Staff, Delivery, Payroll, Employees) with a RACI matrix across the project activities.
2. **AS-IS process map** - 13 steps from leaving the desk to throwing away unsold food, with 6 pain points: long queues, limited seating, lost productivity, meals running out, food wastage and no demand planning.
3. **TO-BE process map** - 24 steps across 7 swimlanes (Employee, System, Menu Manager, Canteen Manager, Kitchen Staff, Delivery Boy, Payroll), from menu update to the month-end payroll deduction.
4. **Cut-off control** - the system checks the order time. Orders placed before 11:00 AM are confirmed and locked. Later orders are rejected with a deadline message.
5. **Requirements and user stories** - 17 user stories with acceptance criteria, a 17-item product backlog, and functional and non-functional requirements.
6. **Agile delivery plan** - 3 two-week sprints with sprint goals, planned in Jira.

## TO-BE process (summary)
Menu Manager publishes the daily menu -> employee orders online before 11:00 AM -> system locks the confirmed order -> Canteen Manager reviews total dishes -> Kitchen prepares -> Canteen Manager assigns delivery -> delivery to the workstation and order closed -> optional feedback -> month-end deduction report to Payroll.

![TO-BE process](./canteen-to-be-process.png)

- **[View the TO-BE process diagram online](https://viewer.diagrams.net/#Uhttps%3A%2F%2Fraw.githubusercontent.com%2FKennystfyn%2Flunch-ordering-process-mapping-capstone%2Fmain%2Fcanteen_future_state_process_flow.drawio)** - opens in your browser, no download needed

## Sprint plan
| Sprint | Goal |
|---|---|
| 1 | Employees view the menu, select items and edit orders; Menu Manager maintains the menu |
| 2 | Order confirmation, order lock, 11:00 AM cut-off, and meal preparation from confirmed orders |
| 3 | Delivery, feedback, payroll deduction report and role-based access |

## Expected outcomes (targets from the business case)
50%+ less lunch waiting time - 60%+ employee adoption in 3 months - 95%+ order accuracy - 30%+ less food wastage - 98%+ payroll deduction accuracy

## Skills demonstrated
Process mapping (AS-IS and TO-BE swimlanes) - RACI and stakeholder analysis - requirements and user stories - backlog and sprint planning - Jira - draw.io

## Files
- [IKEA_ONYINYECHI_Canteen_Ordering_System_Project.docx](./IKEA_ONYINYECHI_Canteen_Ordering_System_Project.docx) - full project report
- [IKEA_ONYINYECHI_Canteen_Ordering_System_Presentation.pptx](./IKEA_ONYINYECHI_Canteen_Ordering_System_Presentation.pptx) - presentation
- [canteen_future_state_process_flow.drawio](./canteen_future_state_process_flow.drawio) - editable process maps
- [canteen-as-is-process.png](./canteen-as-is-process.png) and [canteen-to-be-process.png](./canteen-to-be-process.png) - diagram images
