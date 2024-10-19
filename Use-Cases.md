# Use Case 1: Create New User Account in Active Directory

**Related User Story:** As a user, I want to create new user accounts in AD through the REST API so that I can automate account management.

**Actors:** 
- User

**Preconditions:**
- The system is connected to Active Directory.

**Postconditions:**
- A new user account is created in Active Directory.

**Main Flow**
1. **Initiate Account Creation:**
   - User sends a POST request to the REST API with the new user details.
   
2. **Validate Input:**
   - System checks if all required fields are provided.
   - System checks if all required fields have a correct format.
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

**Related User Story:** As a user, I want the system to execute commands in the correct order to ensure that dependent operations are handled correctly.

**Actors:** 
- User 
- System

**Preconditions:**
- Commands are queued for processing.

**Postconditions:**
- The command is executed successfully.

**Main Flow:**
1. **Submit Command:**
   - User sends a command request to the API.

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

# Use Case 3: Query User Accounts in Active Directory

### Related User Story: As a user, I want to query user accounts in AD so that I can retrieve user details.

### Actors:
- User

### Preconditions:
- The system is connected to Active Directory.
- The user is authenticated and authorized to access user account details.

### Postconditions:
- User account details are retrieved and returned to the user.

### Main Flow:
1. **Initiate Query Request:**
   - User sends a GET request to the REST API, specifying the search criteria (e.g., username, email).

2. **Validate Input:**
   - System checks if the search criteria are valid.
   - If validation fails, an error message is returned.

3. **Query Active Directory:**
   - The system retrieves the command from the database and executes it in AD.
   - The AD returns user account details matching the criteria.

4. **Return Results:**
   - The system saves the result back to the database.
   - A success response with the user details is returned to the user.

### Alternate Flows:
- **Invalid Search Criteria:**
  - If the search criteria are invalid, the system returns an error message specifying the issue.
