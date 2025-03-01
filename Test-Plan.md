# SimpleFinance 
Test Plan for Authentication, Tag System, Transaction Controller, and User Controller

## 1. Introduction
This document defines the test strategy, objectives, scope, approach, and resources required to validate the
functionality and performance of the authentication, tag system, transaction controller, and user controller.

## 2. Scope
The scope defines the features,functional and non-functional requirements of the authentication, tag
system, transaction controller, and user controller that will be tested. The test plan ensures that all critical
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
Non-functional requirements tested:
- Performance testing
- Security testing
- Usability testing

## 3. Test Methodology
- Validate that the authentication, tag system, transaction controller, and user controller meet the specified
requirements.
- Ensure all critical functionalities work as expected.
- Identify and fix defects before release.
- Assess performance, security, and usability aspects.

### 3.1 Testing Levels
Unit Testing: Conducted by developers to test individual functions.

### 3.2 Testing Types
Functional Testing: Validate login, registration, password reset, logout, tag, transaction, and user features.
-Security Testing: Identify vulnerabilities in authentication, tag management, transactions, and user
management.

### 3.3 Test Completeness
* 100% unit test coverage for all core features, including authentication, tag system, transaction controller, and user controller.
* All unit tests pass successfully without errors or failures.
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