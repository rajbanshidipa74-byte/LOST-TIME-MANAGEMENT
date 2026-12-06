# Requirements Traceability Matrix (RTM)
## Lost Time – Time Management and Productivity Tracking System

### 1. Introduction
The Requirements Traceability Matrix (RTM) is used to track and verify that all identified system requirements are addressed during system development and testing.

### 2. Requirements Traceability Matrix

| Requirement ID | Requirement Description | System Module | Test Case ID | Verification Status |
|---|---|---|---|---|
| FR-01 | User Registration | Account Management | TC-01 | Passed |
| FR-02 | User Login | Account Management | TC-02 | Passed |
| FR-03 | User Logout | Account Management | TC-03 | Passed |
| FR-04 | Dashboard Display | Dashboard | TC-04 | Passed |
| FR-05 | Activity Tracking | Activity Tracking | TC-05 | Passed |
| FR-06 | Daily Task Management | Daily Planner | TC-06 | Passed |
| FR-07 | Statistics and Lost-Time Analysis | Statistics | TC-07 | Passed |
| FR-08 | Profile Management | Profile Management | TC-08 | Passed |
| FR-09 | Productivity Goal Management | Goal Management | TC-09 | Passed |
| FR-10 | Notification Preferences | Notification Management | TC-10 | Passed ||
| Requirement ID | Requirement Description | System Module | Test Case ID | Verification Status |
|---|---|---|---|---|
| NFR-01 | Performance | Entire System | TC-11 | Passed |
| NFR-02 | Security | Account Management | TC-12 | Passed |
| NFR-03 | Usability | User Interface | TC-13 | Passed |
| NFR-04 | Reliability | Entire System | TC-14 | Passed|
| NFR-05 | Availability | Entire System | TC-15 | Passed |
| NFR-06 | Maintainability | System Architecture | TC-16 | Passed|
| NFR-07 | Compatibility | User Interface | TC-17 | Passed |
| NFR-08 | Data Integrity | Data Management | TC-18 | Passed |

### 3. Test Case Summary

| Test Case ID | Test Description | Expected Result |
|---|---|---|
| TC-01 | Register a new user | Account is created successfully |
| TC-02 | Log in with valid credentials | User accesses the system |
| TC-03 | Log out from the system | User session ends |
| TC-04 | Open the dashboard | Dashboard information is displayed |
| TC-05 | Start and stop an activity timer | Activity duration is recorded |
| TC-06 | Create and complete a task | Task status is updated |
| TC-07 | View productivity statistics | Time usage statistics are displayed |
| TC-08 | Update profile information | Profile information is updated |
| TC-09 | Set a daily productivity goal | Goal is saved |
| TC-10 | Change notification preferences | Preferences are updated |
| TC-11 | Check system response time | System responds within the defined performance target |
| TC-12 | Test unauthorized access | Unauthorized access is restricted |
| TC-13 | Navigate through the interface | Features are understandable and accessible |
| TC-14 | Test normal system operations | System operates consistently |
| TC-15 | Access the running application | Application is accessible |
| TC-16 | Review system code organization | Code is organized and maintainable |
| TC-17 | Open the application in supported browsers | Interface works correctly |
| TC-18 | Submit invalid or inconsistent data | Invalid data is rejected or handled appropriately |

### 4. Traceability Status
- Pending: Requirement has not yet been verified through testing.
- Passed: Requirement has successfully passed its test.
- Failed: Requirement did not pass its test.
- Not Applicable: Requirement does not apply to the current implementation.

### 5. Conclusion
The RTM ensures that functional and non-functional requirements are connected to appropriate test cases. It supports requirement tracking, verification, and project quality assurance throughout the development lifecycle.
