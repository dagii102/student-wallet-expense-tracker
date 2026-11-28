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

