# Project Plan

## Project Roles
**Arkadi**: Project Manager, Communication Lead, Developer

**Nikita**: Developer, Requirements Engineer, Documentation Manager

**Artemi**: Developer, DevOps Engineer

**Alina**: Developer, Tester

### Iteration 1
- **Arkadi:**
  - Write and finalize the product vision document.
  - Set up the version control system (VCS).
  - Initiate project kickoff meetings and establish communication channels.

- **Nikita:**
  - Write user stories based on the product vision.
  - Develop initial use cases to define user interactions with the system.
  - Document requirements and project objectives.

- **Artemi:**
  - Set up the issue tracker (e.g., Jira, Trello).
  - Write the initial project plan, outlining tasks and timelines.
  - Configure the development environment and ensure team members have access.

- **Alina:**
  - Collaborate in writing the project plan.
  - Identify initial testing requirements and outline testing strategies.
  - Conduct research on testing tools and frameworks suitable for the project.

### Iteration 2
- **Arkadi:**
  - Start implementing core functionality
  - Oversee the development process, ensuring timelines are met.
  - Conduct daily stand-up meetings to track progress.
  - Ensure alignment of coding efforts with the product vision.

- **Nikita:**
  - Set up the Continuous Integration/Continuous Deployment (CI/CD) pipeline.
  - Ensure the integration of development and testing environments
  - Begin coding the core functionalities as per the defined user stories.
  - Maintain documentation of development progress and update user stories.

- **Artemi:**
  - Write detailed use cases as required for functionality.
  - Continue coding based on the architecture defined.

- **Alina:**
  - Collaborate with the development team to begin coding.
  - Outline testing scenarios based on the functionalities being developed.
  - Prepare test data for upcoming testing phases.

### Iteration 3
- **Arkadi:**
  - Continue coding remaining functionalities.
  - Facilitate communication and coordination among team members.
  - Monitor progress and adjust timelines as necessary.
  - Lead code review sessions to ensure quality and adherence to standards.

- **Nikita:**
  - Continue coding remaining functionalities.
  - Collaborate with Arkadi on code reviews and implement feedback.
  - Update documentation to reflect any changes in requirements or implementation.

- **Artemi:**
  - Continue coding and begin testing integrations.
  - Monitor the CI/CD pipeline for issues and troubleshoot as necessary.
  - Support the testing team in setting up test environments.

- **Alina:**
  - Conduct unit testing on completed features.
  - Collaborate with Nikita to ensure testing aligns with user stories.
  - Document testing results and report any issues to the development team.

### Iteration 4
- **Arkadi:**
  - Oversee final code development and ensure all tasks are completed.
  - Validate that all acceptance criteria are met.
  - Facilitate the final review meeting with the client for project approval.

- **Nikita:**
  - Finalize code development and make necessary adjustments based on feedback.
  - Create and execute test cases based on updated requirements.
  - Prepare release notes and document final project deliverables.

- **Artemi:**
  - Conduct final testing of deployment processes and ensure smooth integration.
  - Validate the CI/CD pipeline and address any final issues.
  - Assist in documenting deployment processes for future reference.

- **Alina:**
  - Conduct comprehensive testing (system and user acceptance testing).
  - Document and report any final bugs or issues to the development team.
  - Validate that all test cases are executed and passed before the final release.

## Communication Means

- **Client Communication:**
  - **Methods:** E-mail, in-person meetings.
  - **Frequency:** Weekly check-ins via email and in-person meetings when needed to discuss progress and gather feedback.

- **Task Management and Team Communication:**
  - **Tools:** Messenger (for day-to-day communication).
  - **Frequency:** Daily updates on task progress.

## Work Process

### Customer Acceptance
- **Approach:** Establish formal sign-off processes after each development iteration.
- **Methods:** Schedule feedback sessions at the end of each iteration and conduct User Acceptance Testing with the client.

### Internal Development Process
- **Workflow:** 
  - **Task Assignment:** The Project Manager (Arkadi) assigns tasks based on priority and team member capacity.
  - **Code Reviews:** Conduct code reviews after each coding task.
  - **Testing Integration:** Implement unit tests during coding, followed by integration tests at the end of each iteration.

### Definition of Done
- Clearly define “DONE” as:
  - Code is complete and peer-reviewed.
  - Unit tests are executed and passed.
  - Documentation is updated.
  - Customer approval has been obtained.

### Feedback Gathering
- **Mechanisms:** 
  - Use direct interviews after each iteration to gather insights from the customer.
  - Establish a feedback loop where insights are documented and discussed in team meetings for iterative improvement.

# Project Scope

## Iteration 1

### 1. Product Vision
- Develop a clear product vision document (See [#2](../issues/2)
- **Priority:** Must-have
- **Estimate:** 4 hours
- **Actual:** 4 hours

### 2. Functional Requirements & Use Cases

#### High-Level User Stories
- Create high-level user stories for core functionalities (See [#3](../issues/3)
- **Priority:** Must-have
- **Estimate:** 5 hours
- **Actual:** 7 hours

#### Use Case Specifications
- Write detailed use case descriptions for key API functionalities (See [#4](../issues/4)
- **Priority:** Must-have
- **Estimate:** 5 hours
- **Actual:** 3 hours

### 3. Non-Functional Requirements
- Define non-functional requirements (See [#3](../issues/3)
- **Priority:** Must-have
- **Estimate:** 3 hours
- **Actual:** 2 hours

### 4. Collaboration Infrastructure
- Set up Wiki for documentation and GitLab for issue tracking and task management (See [#1](../issues/1)
- Link the issue tracker to use cases and functional requirements
- **Priority:** Must-have
- **Estimate:** 4 hours
- **Actual:** 4 hours

### 5. Project Plan
- Define project roles, work processes, and communication methods 
- Create and organize tasks in the issue tracker (See [#42](../issues/42)
- **Priority:** Must-have
- **Estimate:** 7 hours
- **Actual:** 7 hours

---

## Iteration 2

### 1. Core API Design
- Create REST API for querying user accounts
  - Design and implement API endpoint for querying AD user accounts (See [#5](../issues/5)
  - **Estimate:** 12 hours
  - **Priority:** Should-have

- Implement logic for retrieving user details from AD
  - Develop backend logic for pulling user details from Active Directory (See [#6](../issues/6)
  - **Estimate:** 14 hours
  - **Priority:** Must-have

- Write validation rules for account creation 
  - Validate inputs to ensure valid user account details are processed (See [#9](../issues/9)
  - **Estimate:** 8 hours
  - **Priority:** Must-have

### 2. Application Functionality
- Implement REST API for creating user accounts in AD
  - Design API to create new users in AD (See [#7](../issues/7)
  - **Estimate:** 12 hours
  - **Priority:** Should-have

- Implement logic for adding users to AD
  - Develop logic to execute AD commands for adding users (See [#8](../issues/8)
  - **Estimate:** 14 hours
  - **Priority:** Must-have

- **Task:** Design REST API for updating user details in AD
  - Create the API endpoint for updating user account information (See [#10](../issues/10)
  - **Estimate:** 12 hours
  - **Priority:** Should-have

- **Task:** Implement logic for user detail updates in AD
  - Build logic for updating AD user information and synchronizing changes (See [#11](../issues/11, [#12](../issues/12)
  - **Estimate:** 14 hours
  - **Priority:** Must-have

### 3. Group Management
- Design REST API for creating groups in AD
  - Implement API to create groups in AD (See [#19](../issues/19)
  - **Estimate:** 12 hours
  - **Priority:** Should-have

- **Task:** Implement logic for adding groups to AD
  - Develop PowerShell integration to add groups to AD (See [#20](../issues/20)
  - **Estimate:** 12 hours
  - **Priority:** Must-have

- **Task:** Validation for group creation
  - Add input validation for creating groups in AD 
  - **Estimate:** 8 hours
  - **Priority:** Must-have

### 4. Continuous Integration Setup
- Automate build and deployment process, ensuring continuous integration works smoothly
- **Priority:** Must-have
- **Estimate:** 5 hours

### 5. UI Wireframes/Examples
- Create detailed input-output examples for key API endpoints
- **Priority:** Should-have
- **Estimate:** 5 hours

### 6. Database Design & Integration
- Design database schema to support AD command storage (See [#26](../issues/26)
  - Implement basic CRUD operations in the database 
  - **Estimate:** 15 hours
  - **Priority:** Must-have

---

## Iteration 3

### Complete Core Functionality
- **Task:** Create REST API for resetting passwords in AD 
- **Task:** Design API for enabling/disabling user accounts 
- **Task:** Implement logic for enabling/disabling user accounts in AD 
- **Task:** Create API for group membership modifications 

### Automated Testing
- **Task:** Automated Tests for core use cases
- **Task:** Build testing framework for API and PowerShell execution 

---

## Iteration 4

### Final Functionality & Bug Fixes
- **Task:** Implement final changes from customer feedback
- **Task:** Resolve critical and high-priority bugs 

### Testing & Verification
- **Task:** Internal acceptance testing
- **Task:** Non-functional requirements verification (e.g., performance, usability)
- **Task:** Stress-test the application for performance 


