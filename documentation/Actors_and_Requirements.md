# StudentWallet — Actors and Requirements

**Prepared by:** Dagim Arega
**Project:** StudentWallet — Personal Expense Management System

## 1. Actors

The following actors interact with the StudentWallet system.

| Actor | Type | Description | Use cases |
|---|---|---|---|
| Student | Primary human actor | University or college student who uses StudentWallet to manage personal income, expenses, budgets, transactions, reports and saving goals. | UC-1 to UC-12 |
| Administrator | Secondary human actor | Authorized person from the project or university team who manages user accounts. The administrator cannot see students' private transactions. | UC-2 and UC-13 |
| Email Service (SMTP) | External system actor | External email service used to send a password-reset link to a user. | UC-2 |

## 2. Stakeholders (not actors)

- **Development Team:** Responsible for analyzing, designing, developing, testing and maintaining StudentWallet. The team does not interact with the system as an application actor.
- **Instructor:** Provides project guidance and evaluates the team's work. The instructor does not interact with StudentWallet as an application actor.

## 3. Functional Requirements

The following table lists the 19 functional user requirements. Requirement names, descriptions and priorities are taken from Section 3.1.1 of the supplied SRS. Related use cases are mapped using the supplied use-case/traceability information and the Phase 2 member instructions.

| ID | Name | Description | Priority | Related use case(s) |
|---|---|---|---|---|
| REQ-1 | User Registration | A new student shall be able to create an account by giving full name, email address, password and password confirmation. Without an account the student can not use the system. | High | UC-1 |
| REQ-2 | Login and Logout | A registered user shall be able to login with email and password, and to logout from any page. The system shall give access only to the data of the logged-in user. | High | UC-2 |
| REQ-3 | Password Reset | A user who forgot the password shall be able to ask for a reset link by email and set a new password. | Medium | UC-2 |
| REQ-4 | Add Income | The student shall be able to add an income with amount, source (family allowance, part-time job, scholarship or other), date and an optional note. For example, a student adds 3,000 ETB as monthly allowance. | High | UC-3 |
| REQ-5 | Record Expense | The student shall be able to record an expense with amount, category, date and an optional note, for example 150 ETB for Transportation. | High | UC-4 |
| REQ-6 | Default Categories | The system shall provide ready categories for every new student: Food, Transportation, Internet, Educational Materials, Accommodation, Health, Entertainment and Other. | High | UC-5 |
| REQ-7 | Custom Categories | The student shall be able to add, rename and delete there own categories (for example “Clothes” or “Phone card”). | Medium | UC-5 |
| REQ-8 | View Transaction History | The student shall be able to see the list of all income and expense records, and filter them by month, type (income or expense) and category, or search by the note. | High | UC-7 |
| REQ-9 | Edit and Delete Transaction | The student shall be able to correct or delete a transaction that was entered by mistake. All totals shall be updated after the change. | Medium | UC-7 |
| REQ-10 | Calculate Total Income and Total Expense | The system shall calculate the total income and the total expense for a selected month or for all time. | High | UC-3, UC-4, UC-8 |
| REQ-11 | Calculate Remaining Balance | The system shall calculate the remaining balance (total income minus total expense) and show it on the dashboard. | High | UC-3, UC-4, UC-8 |
| REQ-12 | Set Monthly Budget | The student shall be able to enter a monthly budget. The system shall show how much of the budget is used and how much is left. | High | UC-6 |
| REQ-13 | Set Category Limit | The student shall be able to set a monthly limit for each category, for example 1,200 ETB for Food. | Medium | UC-6 |
| REQ-14 | Budget-Limit Warning | The system shall warn the student when the spending reaches 80% of a limit, and when it passes 100% of the limit. This works for the monthly budget and for the category limits. | High | UC-11 |
| REQ-15 | Monthly Summary | The system shall generate a summary for a selected month: total income, total expense, remaining balance, budget left and spending by category with percentage. | High | UC-9 |
| REQ-16 | Category Comparison | The system shall compare the spending between categories in the same month using a chart, and compare each category with the previous month. | Medium | UC-10 |
| REQ-17 | Export Report | The student shall be able to download the monthly summary as a PDF or a CSV file. | Low | UC-9 |
| REQ-18 | Saving Goal | The student shall be able to set a saving goal with a name, a target amount and a target date, and update the saved amount to see the progress. | Low | UC-12 |
| REQ-19 | Manage User Accounts | The administrator shall be able to see the list of registered users, disable or enable an account, and delete an account. The administrator shall not see the transactions of the students. | Medium | UC-13 |

## 4. Actor and Use Case Matrix

An `X` indicates that the actor participates in the use case. The assignments follow Dagim Arega's Phase 2 member instructions: Student participates in UC-1 to UC-12, Administrator participates in UC-2 and UC-13, and Email Service (SMTP) participates in UC-2 for password-reset links.

| Use case | Student | Administrator | Email Service (SMTP) |
|---|:---:|:---:|:---:|
| UC-1 — Register Account | X |  |  |
| UC-2 — Login / Logout | X | X | X |
| UC-3 — Add Income | X |  |  |
| UC-4 — Record Expense | X |  |  |
| UC-5 — Manage Categories | X |  |  |
| UC-6 — Set Budget Limits | X |  |  |
| UC-7 — View and Edit Transactions | X |  |  |
| UC-8 — View Remaining Balance | X |  |  |
| UC-9 — Generate Monthly Summary | X |  |  |
| UC-10 — Compare Categories | X |  |  |
| UC-11 — Show Budget Warning | X |  |  |
| UC-12 — Set Saving Goal | X |  |  |
| UC-13 — Manage User Accounts |  | X |  |

## 5. Non-Functional Requirements

The supplied SRS lists the following non-functional requirements:

- NFR-1 — Performance
- NFR-2 — Usability
- NFR-3 — Security and Privacy
- NFR-4 — Reliability and Data Accuracy
- NFR-5 — Availability
- NFR-6 — Compatibility and Responsive Design
- NFR-7 — Maintainability
- NFR-8 — Localization
## Source documents

- StudentWallet SRS supplied in the project files: Sections 2.3, 3.1.1, 5.1 and Appendix C.
- StudentWallet Phase 2 Member Instructions: Dagim Arega's task on pages 3–4.
