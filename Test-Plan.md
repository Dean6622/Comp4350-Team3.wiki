# Savi
Test Plan for Authentication, Tag System, Transaction Controller, Goals Controller, Reminders Controller and User Controller

## 1. Introduction
This document defines the test strategy, objectives, scope, approach, and resources required to validate the
functionality and performance of the authentication, tag system, transaction controller, goals controller, reminder controller and user controller.

## 2. Scope
The scope defines the features, and functional and non-functional requirements of the authentication, tag
system, transaction controller, goals controller, reminder controller and user controller that will be tested. The test plan ensures that all critical
components are validated. The non functional feature being tested is handling 20 users concurrently and handling a total of 200 requests per minute.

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
- Load Balance

## 3. Test Methodology
- Validate that the authentication, tag system, transaction controller, goals controller, reminder controller and user controller meet the specified requirements.
- Ensure all critical functionalities work as expected.
- Identify and fix defects before release.
- Assess performance, security, and usability aspects.

### 3.1 Testing Levels

- Unit Testing: Conducted by developers to test individual functions.

  **User Controller Unit Tests**  
   * Should create a user successfully  
   * Should return an error if user creation fails  
   * Should return an error if user is not found  
   * Should handle errors during retrieval  

  **Transaction Controller Unit Tests**  
   * Should return 201 and transaction data when successful  
   * Should return 500 if transaction creation fails  
   * Should return 200 and a list of formatted transactions  
   * Should return 500 if retrieval fails  

  **Index Controller Unit Tests**  
   * Should return a test JSON response (GET /)  
   * Should return a test JSON response (POST /)  

  **Reminder Controller Unit Tests**  
   * Should add a reminder successfully  
   * Should return error if adding reminder fails  
   * Should update a reminder successfully  
   * Should delete a reminder successfully  

  **Goal Controller Unit Tests**  
   * Should add a goal successfully  
   * Should return 400 if currAmount > goalAmount  
   * Should return 500 if addGoal fails  
   * Should return all goals for a user  

  **Tag Controller Unit Tests**  
   * Should successfully create a tag  
   * Should successfully retrieve all tags  
   * Should successfully update a tag  
   * Should successfully delete a tag  

  **Login Controller Unit Tests**  
   * Should login successfully with correct credentials  
   * Should return 401 for invalid credentials  
   * Should return 404 if user does not exist  
   * Should return 403 if username already exists  
   * Should reset password successfully  

  **User Service Unit Tests**  
   * Should add a user  
   * Should not add a user with duplicate username  
   * Should not add a user without balance  
   * Should get all users  

  **Tag Service Unit Tests**  
   * Should add a valid tag  
   * Should not add a tag without a name  
   * Should not add a tag with an invalid color  
   * Should get all tags for a user  

  **Goals Service Unit Tests**  
   * Should add a goal  
   * Should not add a goal with an invalid category  
   * Should not add a goal with invalid date format  
   * Should not add a goal with negative currAmount or goalAmount  

  **Reminder Service Unit Tests**  
   * Should add a reminder  
   * Should not add a reminder with an invalid date  
   * Should retrieve all reminders for a user  
   * Should edit a reminder  

  **Transaction Service Unit Tests**  
   * Should not add a transaction with missing required fields  
   * Should retrieve all transactions for a user  
   * Should handle multiple tags for a transaction  
   * Should not add a transaction if user balance is insufficient  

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
- Load Testing
  **Goals**
   * I can create a new goal by navigating to the Goals page, clicking the Create Goal button, filling out the required information and clicking Create.
   * I can edit a goal by clicking the 3 dots and selecting Edit on the goal tag.
   * I can add multiple goals by repeating the Create Goal process.
   * I can delete a goal by clicking the 3 dots and selecting Delete on the goal tag.
- **User Profile**
   * Login
   * Edit Password
   * Logout
- **Transactions**
   * Get Transaction
   * Add Transaction
   * Delete Transaction
   * Edit Transaction
- **Reminders**
   * Get Reminder
   * Add Reminder
   * Delete Reminder
   * Edit Reminder
- **Goals**
   * Get Goals
   * Add Goals
   * Delete Goals
   * Edit Goals
- **Tags**
    * Get Tags
    * Add Tags
    * Delete Tags
    * Edit Tags


### 3.2 Testing Types
* Functional Testing: Validate login, registration, password reset, logout, tag, transaction, goals, reminders and user features.
* Security Testing: Identify vulnerabilities in authentication, tag management, transactions, goals, reminders and user
management.
* Stress Testing: Testing load balance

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
* Jmeter Apache

### 4.2 Test Environment
* Hardware Requirements: Intel Core i5 (or equivalent), 8GB, 20GB, Windows 10 / macOS / Linux.
* Software Requirements: Node.js, Express, MongoDB.
* Test Data: Sample test users, tags, transactions, and user records