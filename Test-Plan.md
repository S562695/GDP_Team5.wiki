# Test Plan

## Blood Bank System using IOS application

## Last updated: 2/21/2024

----

### Introduction

This test plan serves as a comprehensive guide for evaluating the Blood Bank System iOS application's functionality, usability, and reliability. By systematically testing diverse features and functionalities, the goal is to ensure the application aligns with specified requirements, delivering a seamless and dependable user experience. This document outlines the testing approach, objectives, and constraints, providing a roadmap for testers to identify and address any issues, thereby enhancing the overall quality of the application.

    * **Purpose of the document:** This document serves as a structured framework for testing the Blood Bank System iOS application. It aims to provide 
      clarity and guidance to testers in evaluating the application against defined requirements, ensuring it delivers an optimal user experience.
    * **Summary of the goals of the test plan:** The primary objective of this test plan is to conduct comprehensive testing of the Blood Bank System iOS 
      application. Key focus areas include user registration, profile management, donor-patient interaction, notification system, and emergency contact 
      functionality. The overarching goal is to identify and rectify any potential issues or deficiencies, thereby enhancing the application's 
      reliability and usability.
    * **Constraints:** Testing activities will be bound by available resources, encompassing devices and testing tools. Additionally, constraints may 
      arise due to limitations in sample data availability and simulated scenarios. Time constraints may also impact the depth and breadth of testing, 
      necessitating prioritization of critical functionalities.

### References

* Project description: https://github.com/S562695/GDP_Team5/wiki/Problem-Statement-(Iteration-%E2%80%90-2)
* Project Charter: https://github.com/S562695/GDP_Team5/wiki/Project-Charter-(Iteration-1)
* Functional Requirements: https://github.com/S562695/GDP_Team5/wiki/Functional-Requirements(Iteration%E2%80%902)

### Features

#### To be tested

| Feature Description | List of Functional Requirements |
| -------------------- | ------------------------------- |
| User and Admin Registration | FR 1.1, 1.2 |
| Profile Management | FR 2.1, 2.2 |
| Authentication | FR 3.1, 3.2 |
| Blood Donor Search and Requests | FR 4.1, 4.2, 4.3 |
| Notification System | FR 5.1, 5.2 |
| Blood Supply Database Management | FR 6.1, 6.2 |
| Maintenance and Update of Donor Data | FR 7.1, 7.2 |
| FAQ Section with Email and Textbox | FR 8.1, 8.2 |
| Live Chat Functionality | FR 9.1 |
| Emergency Contact Feature | FR 10.1 |
| Simple User Interface for Donor Info | FR 11.1 |
| Blood Donation Appointments | FR 12.1 |
| Interaction Tool for Contributors and Recipients | FR 13.1 |
| Critique and Grade Donations | FR 14.1, 14.2 |
| Informational Materials on Blood Donation | FR 15.1 |
| Notification Feature | FR 16.1 |

#### Not to be tested

| Feature description                                 | List of functional requirements | Rationale                                                         |
|-----------------------------------------------------|--------------------------------|-------------------------------------------------------------------|
| Non-disclosure of personal information to third parties | FR 17.1                   | Preserves user privacy and complies with data protection regulations|
| Restricted visibility of donor data to unauthorized users | FR 18.1                 | Ensures data confidentiality and protects against unauthorized access|
| Anonymous access restriction to donor records      | FR 19.1                         | Preserves user privacy and prevents misuse of donor data        |
| Limited retention of private medical records       | FR 20.1                         | Adheres to privacy regulations and minimizes data storage risks |

### Approach

#### Tools

* Firebase/FireStore: https://firebase.google.com/ for user signup and signin and to store donot/patient/admin data
* XCode for IOS development
* Simulator in XCode for testing application

#### Methods

* Unit testing: XCTest
* UI testing: XCTest UI(Storyboard)
* Performance testing: Xcode Instruments, XCTest
* Compatibility testing: XCode Simulator
* Accessibility testing: Xcode Accessibility Inspector

### Test Deliverables

#### User Registration Feature

| Requirement | Test Case Description                                | Test Type | Person Responsible | Completed |
| ----------- | ---------------------------------------------------- | --------- | ------------------ | --------- |
| FR 1.1      | System authenticates correct user registration      | Unit      |                  |           |
| FR 1.1      | System authenticates correct user registration      | UI        |                  |           |
| FR 1.2      | System handles incorrect user registration inputs   | Unit      |                  |           |
| FR 1.2      | System handles incorrect user registration inputs   | UI        |                  |           |

#### Admin Registration Feature

| Requirement | Test Case Description                                | Test Type | Person Responsible | Completed |
| ----------- | ---------------------------------------------------- | --------- | ------------------ | --------- |
| FR 1.1      | System authenticates correct admin registration     | Unit      |                  |           |
| FR 1.1      | System authenticates correct admin registration     | UI        |                  |           |
| FR 1.2      | System handles incorrect admin registration inputs  | Unit      |                  |           |
| FR 1.2      | System handles incorrect admin registration inputs  | UI        |                  |           |

#### Profile Management Feature

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |
| FR 1.2      | Users can create profiles successfully              | Unit      |                  |           |
| FR 1.2      | Users can create profiles successfully              | UI        |                  |           |
| FR 1.2      | Users can update their profiles                      | Unit      |                  |           |
| FR 1.2      | Users can update their profiles                      | UI        |                  |           |
| FR 1.2      | Users can delete their profiles                      | Unit      |                  |           |
| FR 1.2      | Users can delete their profiles                      | UI        |                  |           |

#### Authentication Feature

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |
| FR 1.3      | System authenticates legitimate user credentials   | Unit      |                  |           |
| FR 1.3      | System authenticates legitimate user credentials   | UI        |                  |           |
| FR 1.3      | System rejects illegitimate user credentials        | Unit      |                  |           |
| FR 1.3      | System rejects illegitimate user credentials        | UI        |                  |           |

#### Blood Donor Search Feature

| Requirement | Test Case Description                                         | Test Type | Person Responsible | Completed |
| ----------- | ------------------------------------------------------------- | --------- | ------------------ | --------- |
| FR 1.4      | Users can search for blood donors by location and blood type   | Unit      |                  |           |
| FR 1.4      | Users can search for blood donors by location and blood type   | UI        |                  |           |

#### Blood Donation Request Feature

| Requirement | Test Case Description                                      | Test Type | Person Responsible | Completed |
| ----------- | ---------------------------------------------------------- | --------- | ------------------ | --------- |
| FR 1.4      | Users can make blood donation requests to available donors | Unit      |                  |           |
| FR 1.4      | Users can make blood donation requests to available donors | UI        |                  |           |

#### Notification Feature

| Requirement | Test Case Description                           | Test Type | Person Responsible | Completed |
| ----------- | ----------------------------------------------- | --------- | ------------------ | --------- |
| FR 2.6      | Allow users to receive notifications            | Unit      |                  |           |
| FR 2.6      | Allow users to receive notifications            | UI        |                  |           |

#### Live Chat Feature

| Requirement | Test Case Description                      | Test Type | Person Responsible | Completed |
| ----------- | ------------------------------------------ | --------- | ------------------ | --------- |
| FR 1.8      | Live chat functionality for patients      | Unit      |                  |           |
| FR 1.8      | Live chat functionality for patients      | UI        |                  |           |

#### Emergency Contact Feature

| Requirement | Test Case Description                   | Test Type | Person Responsible | Completed |
| ----------- | --------------------------------------- | --------- | ------------------ | --------- |
| FR 1.9      | Emergency contact feature               | Unit      |                  |           |
| FR 1.9      | Emergency contact feature               | UI        |                  |           |

#### Donor Information Interface Feature

| Requirement | Test Case Description                                        | Test Type | Person Responsible | Completed |
| ----------- | ------------------------------------------------------------ | --------- | ------------------ | --------- |
| FR 2.1      | Simple user interface for entering and amending donor information | Unit      |                  |           |
| FR 2.1      | Simple user interface for entering and amending donor information | UI        |                  |           |

#### Blood Donation Appointment Feature

| Requirement | Test Case Description                                | Test Type | Person Responsible | Completed |
| ----------- | ---------------------------------------------------- | --------- | ------------------ | --------- |
| FR 2.2      | Make blood donation appointments available to donors | Unit      |                  |           |
| FR 2.2      | Make blood donation appointments available to donors | UI        |                  |           |

#### Chat or Message Tool Feature

| Requirement | Test Case Description                               | Test Type | Person Responsible | Completed |
| ----------- | --------------------------------------------------- | --------- | ------------------ | --------- |
| FR 2.3      | Permit contributors and recipients to interact      | Unit      |                  |           |
| FR 2.3      | Permit contributors and recipients to interact      | UI        |                  |           |

#### Critique and Grade Donations Feature

| Requirement | Test Case Description                             | Test Type | Person Responsible | Completed |
| ----------- | ------------------------------------------------- | --------- | ------------------ | --------- |
| FR 2.4      | Permit people to critique and grade their donations | Unit      |                  |           |
| FR 2.4      | Permit people to critique and grade their donations | UI        |                  |           |

#### Informational Materials Feature

| Requirement | Test Case Description                                       | Test Type | Person Responsible | Completed |
| ----------- | ----------------------------------------------------------- | --------- | ------------------ | --------- |
| FR 2.5      | Provide informational materials on the value of blood donation | Unit      |                  |           |
| FR 2.5      | Provide informational materials on the value of blood donation | UI        |                  |           |