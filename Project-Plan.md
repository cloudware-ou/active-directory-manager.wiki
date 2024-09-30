## Project Roles
**Arkadi**: Project Manager, Communication Lead, Developer
* **Iteration 1**: Product vision writing, VSC setup
* **Iteration 2**: Coding, DB design
* **Iteration 3**: Coding, testing
* **Iteration 4**: Final code development, test case creation and execution, requirements validation

**Nikita**: Developer, Requirements engineer, Documentation manager
* **Iteration 1**: User story writing, use case writing
* **Iteration 2**: Use case writing, coding
* **Iteration 3**: Coding
* **Iteration 4**: Final code development, test case creation and execution, requirements validation, release note writing

**Artemi**: Developer, DevOps engineer
* **Iteration 1**: Issue tracker setup, project plan writing
* **Iteration 2**: Coding, CI/CD pipeline set up
* **Iteration 3**: Coding, testing
* **Iteration 4**: Final code development, test case creation and execution, requirements validation

**Alina**: Developer, Tester
* **Iteration 1**: Project plan writing
* **Iteration 2**: Coding
* **Iteration 3**: Coding, testing
* **Iteration 4**: Final code development, test case creation and execution, requirements validation

## Communication Means
* Client: E-mail, in-person meeting
* Task Management, Team Communication: Messenger

## Scope
### Iteration 1
**1. Product Vision**
* Develop a clear product vision document ([#2](../issues/2))
* Priority: Must-have
* Estimate: 4 hours
* Actual: 4 hours

**2. Functional Requirements & Use Cases**
* High-Level User Stories
  * Create high-level user stories for core functionalities ([#3](../issues/3))
  * Estimate: 5 hours
  * Actual: 7 hours
* Use Case Specifications
  * Write detailed use case descriptions for key API functionalities ([#4](../issues/4))
  * Estimate: 5 hours
  * Actual: 3 hours
  
* Priority: Must-have

**3. Non-Functional Requirements**
* Define non-functional requirements ([#3](../issues/3))
* Priority: Must-have
* Estimate: 3 hour
* Actual: 2 hours

**4. Collaboration Infrastructure**
* Set up Wiki for documentation and GitLab for issue tracking and task management ([#1](../issues/1))
* Link the issue tracker to use cases and functional requirements
* Priority: Must-have
* Estimate: 4 hours
* Actual: 4 hours

**5. Project Plan**
* Define project roles, work processes, and communication methods
* Create and organize tasks in the issue tracker ([#42](../issues/42))
* Priority: Must-have
* Estimate: 7 hours
* Actual: 7 hours


### Iteration 2
**1. Core API Design**
* Create REST API for querying user accounts
  * Design and implement API endpoint for querying AD user accounts ([#5](../issues/5))
  * Estimate: 12 hours
  * Priority: Should-have
* Implement logic for retrieving user details from AD
  * Develop backend logic for pulling user details from Active Directory ([#6](../issues/6))
  * Estimate: 14 hours
  * Priority: Must-have
* Write validation rules for account creation
  * Validate inputs to ensure valid user account details are processed ([#9](../issues/9))
  * Estimate: 8 hours
  * Priority: Must-have
  

**2. Application Functionality**
* Implement REST API for creating user accounts in AD
  * Design API to create new users in AD ([#7](../issues/7))
  * Estimate: 12 hours
  * Priority: Should-have
* Implement logic for adding users to AD
  * Develop logic to execute AD commands for adding users ([#8](../issues/8))
  * Estimate: 14 hours
  * Priority: Must-have
* Design REST API for updating user details in AD
  * Create the API endpoint for updating user account information ([#10](../issues/10))
  * Estimate: 12 hours
  * Priority: Should-have
* Implement logic for user detail updates in AD
  * Build logic for updating AD user information and synchronizing changes ([#11](../issues/11), [#12](../issues/12))
  * Estimate: 14 hours
  * Priority: Must-have

**3. Group Management**
* Design REST API for creating groups in AD
  * Implement API to create groups in AD ([#19](../issues/19))
  * Estimate: 12 hours
  * Priority: Should-have
* Implement logic for adding groups to AD
  * Develop PowerShell integration to add groups to AD [#20](../issues/20)
  * Estimate: 12 hours
  * Priority: Must-have
* Validation for group creation
  * Add input validation for creating groups in AD
  * Estimate: 8 hours
  * Priority: Must-have

**4. Continuous Integration Setup**
* Automate build and deployment process, ensuring continuous integration works smoothly
* Priority: Must-have
* Estimate: 5 hours

**5. UI Wireframes/Examples**
* Create detailed input-output examples for key API endpoints
* Priority: Should-have
* Estimate: 5 hours

**6. Database Design & Integration**
* Design database schema to support AD command storage ([#26](../issues/26))
* Implement basic CRUD operations in the database
* Estimate: 15 hours
* Priority: Must-Have


### Iteration 3
1. **Complete Core Functionality**
* Create REST API for resetting passwords in AD ([#13](../issues/13))
* Design API for enabling/disabling user accounts ([#17](../issues/17))
* Implement logic for enabling/disabling user accounts in AD ([#18](../issues/18))
* Create API for group membership modifications
2. **Automated Testing**
* Automated Tests for core use cases
* Build testing framework for API and PowerShell execution

### Iteration 4
1. **Final Functionality & Bug Fixes**
* Implement final changes from customer feedback
* Resolve critical and high-priority bugs
2. **Testing & Verification**
* Internal acceptance testing
* Non-functional requirements verification (e.g., performance, usability)
* Stress-test the application for performance


## Work Process
Tasks and solutions are determined in collaboration with the client. Feedback and tasks completeness are also discussed with the client. Project roles are defined above. The progress is reported to the client, as well as mentors at the University of Tartu.