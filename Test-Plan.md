# SimpleFinance 
Test Plan for Authentication, Tag System, Transaction Controller, Goals Controller, Reminders Controller and User Controller

## 1. Introduction
This document defines the test strategy, objectives, scope, approach, and resources required to validate the
functionality and performance of the authentication, tag system, transaction controller, goals controller, reminder controller and user controller.

## 2. Scope
The scope defines the features, and functional and non-functional requirements of the authentication, tag
system, transaction controller, goals controller, reminder controller and user controller that will be tested. The test plan ensures that all critical
components are validated.

### 2.1 Roles and Responsibilities
| Name | Username   | Role                 |
|-----|------------|----------------------|
| Haozhi Wang | Echo-zzz   | Back-end Developer (Leader) |
| Xiang Shi | Dean6622   | Front-end Developer  |
| Eric Chu  | ciire      | Back-end Developer   |
| Han Sun | hans-um    | Test Manager  |
| Sumit Saharawat | SumitSaharawat | Test Manager   |

### 2.2 In-Scope
Functional requirements tested:
- User Login
- Account Creation
- Password Reset
- Logout
- Tag Management (Create, Retrieve, Update, Delete)
- Transaction Management (Create, Retrieve, Update, Delete)
- User Management (Create, Retrieve, Update, Delete)
- Goals Management (Create, Retrieve, Update, Delete)
- Reminders Management (Create, Retrieve, Update, Delete)
Non-functional requirements tested:
- Performance testing
- Security testing
- Usability testing

## 3. Test Methodology
- Validate that the authentication, tag system, transaction controller, goals controller, reminder controller and user controller meet the specified requirements.
- Ensure all critical functionalities work as expected.
- Identify and fix defects before release.
- Assess performance, security, and usability aspects.

### 3.1 Testing Levels
- Unit Testing: Conducted by developers to test individual functions.

- Integration Testing:  Verifies interactions between different modules.

  **Authentication Integration Tests**
   * Should create a new account
   * Should fail if the username already exists
   * Should reset password successfully
   * Should log out successfully

  **Tag Integration Tests**
   * Should create a new tag
   * Should retrieve all tags
   * Should update a tag successfully
   * Should return 404 if the tag does not exist
   * Should delete a tag successfully
   * Should return 404 if the tag does not exist

  **Transaction Integration Tests**
   * Should create a new transaction
   * Should retrieve all transactions for a user
   * Should update a transaction successfully
   * Should return 404 if the transaction does not exist
   * Should delete a transaction successfully
   * Should return 404 if the transaction does not exist

  **Reminder Integration Tests**
   * Should add a new reminder
   * Should get all reminders for a user
   * Should edit a reminder
   * Should delete a reminder

  **Goal Integration Tests**
   * Should add a new goal
   * Should get all goals for a user
   * Should edit a goal
   * Should delete a goal

- Acceptance Testing: Validates the system against business requirements.

  **Account Creation**
   * I can create a new account by navigating to the Signup page and clicking the Signup button.

  **Login/Logout**
   * I can log in with my account credentials by entering my username and password on the Login page.
   * I can log out by clicking the Signout button in the bottom left corner.

  **Transactions**
   * I can add a new transaction by navigating to the Transactions page, clicking the New button, filling out the required information and then clicking save.
   * I can edit a transaction by clicking on Actions and then the Edit button.
   * I can add multiple transactions by repeating the New Transaction process.
   * I can delete transactions by clicking on Actions and then Delete.

  **Labels**
   * I can create a new label by navigating to the Labels page, clicking the New Label button, filling out the required information and clicking Create label.
   * I can switch the label colours by entering a colour number or generating a random colour using the Generate icon.
   * I can edit a label by clicking the Edit icon.
   * I can save changes by clicking the Save button after editing a label.
   * I can add multiple labels by repeating the New Label process.
   * I can delete a label by clicking the Delete icon.

  **Reminders**
   * I can create a new reminder by navigating to the Reminders page, clicking the Create Reminder button, filling out the required information and then clicking Create.
   * I can edit a reminder by clicking the 3 dots and selecting the Edit option on the reminder tag.
   * I can add multiple reminders by repeating the Create Reminder process.
   * I can delete reminders by clicking the 3 dots and selecting Delete on the reminder tag.

  **Notifications**
   * I can view notifications by clicking on the Notification icon in the top right corner.

  **Goals**
   * I can create a new goal by navigating to the Goals page, clicking the Create Goal button, filling out the required information and clicking Create.
   * I can edit a goal by clicking the 3 dots and selecting Edit on the goal tag.
   * I can add multiple goals by repeating the Create Goal process.
   * I can delete a goal by clicking the 3 dots and selecting Delete on the goal tag.


### 3.2 Testing Types
* Functional Testing: Validate login, registration, password reset, logout, tag, transaction, goals, reminders and user features.
* Security Testing: Identify vulnerabilities in authentication, tag management, transactions, goals, reminders and user
management.

### 3.3 Test Completeness
* 100% unit and Integration test coverage for all core features, including authentication, tag system, transaction controller, goals controller, reminder controller and user controller.
* All unit and integration tests pass successfully without errors or failures.
* Acceptance testing to make it business-ready.
* Critical edge cases and boundary conditions are tested to ensure robustness.
* Mocked dependencies are used where applicable to isolate unit testing from external systems.
* Any failed test cases are resolved, and the code is updated accordingly.

## 4. Resource and Environment
### 4.1 Testing Tools
* Jest

### 4.2 Test Environment
* Hardware Requirements: Intel Core i5 (or equivalent), 8GB, 20GB, Windows 10 / macOS / Linux.
* Software Requirements: Node.js, Express, MongoDB.
* Test Data: Sample test users, tags, transactions, and user records