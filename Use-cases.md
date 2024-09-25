# Use case 1: Create New User Account in Active Directory

**Related User Story:** As an admin, I want to create new user accounts in AD through the REST API so that I can automate account management. (Priority: Must-have)

**Actors:** Admin

**Preconditions:**
- The system is connected to Active Directory.

**Postconditions:**
- A new user account is created in Active Directory.

**Main Flow**
1. **Initiate Account Creation:**
   - Admin sends a POST request to the REST API with the new user details (e.g., username, email, password).
   
2. **Validate Input:**
   - System checks if all required fields are provided and validates the format (e.g., email format).
   - If validation is successful, the command is saved to the database.
   - If validation fails, an error message is returned.

3. **Create User Account:**
   - System retrieves the command from the database and executes it in AD to create the user account.
   - System confirms creation and returns a success response with the new user ID and saves the result back to the database.

**Alternate Flows**
- **Invalid Input:**
  - If the input is invalid, the system returns an error message specifying the issues.

---

# Use Case 2: Execute Command on Active Directory

**Related User Story:** As a user, I want the system to execute commands in the correct order to ensure that dependent operations are handled correctly. (Priority: Must-have)

**Actors:** admin, system

**Preconditions:**
- Commands are queued for processing.

**Postconditions:**
- The command is executed successfully.

**Main Flow:**
1. **Submit Command:**
   - User sends a command request to the API (e.g., creating a new user, updating user details).

2. **Validate Command:**
   - System checks the command format.
   - If validation fails, an error message is returned.

3. **Queue Command:**
   - If valid, the system places the command in the processing queue based on priority.

4. **Execute Command:**
   - The system processes the command in the correct order.
   - System executes the command against Active Directory.

**Alternate Flows:**
- **Command Validation Failure:**
  - If the command is invalid, the system returns an error message detailing the issue.

- **Execution Error:**
  - If an error occurs during execution, the system logs the error and returns an appropriate error message to the user.
