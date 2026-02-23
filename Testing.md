# Testing

## Test Plan

### Introduction

This document outlines the test plan for the application. It defines the scope, approach, resources, and schedule for all testing activities. The goal is to ensure the application meets all specified functional and non-functional requirements and is of high quality and reliability.

#### Objective
The primary objectives of this test plan are to:
- Identify all features and components of the application that require testing.
- Define the testing strategies and methodologies to be used, including unit, integration, functional, and non-functional testing.
- Specify the tools, environment, and resources required for testing.
- Outline the test schedule and deliverables.
- Establish clear roles and responsibilities for team members.
- Identify potential risks and propose mitigation strategies.

#### Scope
This test plan covers the testing of the application, which includes the backend services (APIs, business logic, database interactions) and the frontend user interface. Both the customer-facing and administrator-facing functionalities are within scope. The plan focuses on verifying the functional requirements, as well as key non-functional requirements like performance under concurrent users and high availability.

### Test Items
The following items will be subjected to testing:
- **Source Code:** All Java classes, methods, and components.
- **Database:** Database schema, queries, and stored procedures.
- **User Interface:** All web pages/screens for customers and administrators.
- **APIs:** All RESTful endpoints for communication between the frontend and backend.
- **Configuration Files:** Application and deployment configurations.

### Features to be Tested

#### Functional Requirements

**Customer (End User) Features:**
- **FR1:** User Registration
- **FR2:** View Events
- **FR3:** Search and Filter Events
- **FR4:** Reserve Tickets
- **FR5:** Cancel Reservation
- **FR6:** Receive Confirmations

**Administrator Features:
- **FR7:** Add New Event
- **FR8:** Edit Existing Event
- **FR9:** Cancel an Event

#### 3.2. Non-Functional Requirements
- **NFR1:** Concurrency & Performance
- **NFR2:** High Availability
- **NFR3:** Usability

### Features Not to be Tested
- Third-party libraries and frameworks (e.g., Java SDK, JUnit, Spring Boot) are assumed to be functional and are not tested directly.
- The underlying cloud infrastructure (e.g., the reliability of a specific cloud provider) is out of scope. We test our application's behavior on that infrastructure.
- Payment gateway integration (if not part of the core requirements).

### Test Strategy

Our testing approach will follow the Agile principles of the Scrum methodology, with testing integrated into every sprint. We will employ a multi-level testing strategy.

#### Unit and Component Testing
- **Objective:** To verify the correctness of individual software components (e.g., classes, methods) in isolation.
- **Responsibility:** Developers are responsible for writing and executing unit tests. (TODO: might change)
- **Approach:**
    - Use **JUnit 5** as the testing framework.
    - Mock external dependencies (like database repositories or notification services) using Mockito or similar.
    - Aim for high code coverage (e.g., >80%) on critical business logic, such as the reservation algorithm, pricing calculations, and validation rules.
    - Tests will be integrated into the CI/CD pipeline (GitHub Actions) to run automatically on every code push.

#### Functional and Acceptance Testing
- **Objective:** To verify that the system's functionality meets the specified requirements from an end-user perspective.
- **Responsibility:** A dedicated tester role within the team.
- **Approach:**
    - **Integration Testing:** Test the interaction between integrated components, such as the UI calling the backend API and the backend correctly querying the database.
    - **System Testing:** Test the fully integrated application from end to end. This involves executing test cases that cover all functional requirements (FR1 - FR9).
    - **User Acceptance Testing (UAT):** Team members will simulate the roles of both customers and administrators to validate the workflow and usability. Test results will be documented with steps, expected results, actual results, and screenshots.

**Example Test Case Documentation:**

| Test Case ID | Requirement | Description | Preconditions | Test Steps | Expected Result | Actual Result | Status | Screenshot |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| TC_FR4_001 | FR4: Reserve Tickets | Successfully reserve 2 tickets for a valid event. | 1. User is logged in. 2. An event "Concert A" with at least 2 tickets available exists. | 1. Navigate to event list. 2. Click on "Concert A". 3. Select quantity "2". 4. Click "Reserve". | Reservation is successful. User is shown a confirmation message. The user's reservations page shows the new reservation. | Pass | [Link to Screenshot] |

#### Non-Functional Testing
- **Objective:** To verify the system's attributes like performance, availability, and usability.
- **Responsibility:** The entire team.
- **Approach:**
    - **Performance/Concurrency Testing (NFR1):** Use tools like Apache JMeter to simulate multiple concurrent users (e.g., 25, 50, 100) performing key actions (viewing events, searching, reserving). We will monitor response times and error rates.
    - **Availability Testing (NFR2):** Deploy the application to a cloud-like environment (e.g., a containerized setup) and simulate a service failure. We will verify that the system automatically recovers and remains accessible.
    - **Usability Testing (NFR3):** Conduct a heuristic evaluation based on established usability principles (e.g., Nielsen's heuristics). Gather feedback from team members on the UI's simplicity and intuitiveness.

### Test Deliverables
The following documents and artifacts will be produced as part of the testing process:
1.  **Master Test Plan:** This document.
2.  **Unit Test Code:** Java classes containing JUnit tests.
3.  **Test Case Specifications:** Detailed document with all functional and integration test cases, results, and screenshots.
4.  **Defect Reports:** Log of all identified bugs, including steps to reproduce, severity, and status (managed via GitHub Issues).
5.  **Test Summary Report:** A final report summarizing testing activities, results, coverage, and any outstanding risks. This will be included in the final project report.
6.  **CI/CD Pipeline Logs:** Evidence of automated test runs and builds from GitHub Actions.

### Testing Tools
- **Unit Testing:** JUnit 5, Mockito.
- **Functional & Integration Testing:** Postman (for API testing), Selenium (for browser-based UI testing - optional).
- **Performance Testing:** Apache JMeter.
- **CI/CD:** GitHub Actions.
- **Version Control:** Git/GitHub.
- **Project Management & Bug Tracking:** GitHub Projects and Issues.
- **IDE:** IntelliJ IDEA or Android Studio.

### Environment and Infrastructure
- **Development Environment:** Local machines of team members with Java JDK and the chosen IDE.
- **CI Environment:** GitHub Actions runners, which will automatically build and test the code.
- **Test Environment:** A shared cloud-based environment where the latest stable build is deployed for integration, system, and UAT. This environment will mirror the production environment as closely as possible.

### Roles and Responsibilities
- **All Team Members:**
    - Write unit tests for their own code. (TODO: might change)
    - Participate in code reviews to ensure testability.
    - Assist in functional and UAT.
- **Testing Developer:**
    - Maintain the master test plan and test cases.
    - Coordinate testing efforts and track defects.
    - Lead performance testing activities.
    - Compile the final Test Summary Report.

### Risks and Contingencies
- **Risk:** Insufficient time for thorough performance testing.
    - **Contingency:** Prioritize performance tests for the most critical functions (event listing and reservation). Start performance test scripting early.
- **Risk:** Integration issues between independently developed components.
    - **Contingency:** Conduct frequent integration builds (multiple times a day) using the CI server. Create and maintain clear API contracts.
- **Risk:** Low unit test coverage.
    - **Contingency:** Enforce a code coverage rule in the CI pipeline (e.g., build fails if coverage drops below a threshold). Review coverage reports after each sprint.

## Unit Tests


## UI / Espresso Tests


## Test Coverage
