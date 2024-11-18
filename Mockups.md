# User creation in Active Directory [#UC1](../wiki/Use-Cases#use-case-1-create-new-user-account-in-active-directory)

1. **UA 1**: An admin is making /users POST request to create a new user account through the SwaggerUI.
2. **UA 2**: An admin is providing payload in request for user creation.

`{
  "Name": "Aliwfededece Johnson",
  "GivenName": "Alifewce",
  "Surname": "Johnfewfsfeson",
  "SamAccountName": "ajofededewhnson012",
  "UserPrincipalName": "ajohnfewdedenson02@domain.com",
  "Path": "CN=Users,DC=Domain,DC=ee", 
  "Enabled": true,
  "AccountPassword": "ComplexP@ssw0rd4567"
}`

4. **SA 3**: The system saves command in the database.
5. **SA 4**: Powershell script retrieves command from database and executes it in Active Directory. [#UC2](../wiki/Use-cases#use-case-2-execute-command-on-active-directory)
6. **SA 5**: After successful execution command status is changed for completed and result is saved to database. [#UC19](../wiki/Use-Cases#use-case-19-update-command-status-in-database), [#UC21](../wiki/Use-Cases#use-case-21-store-command-results-in-database)
9. **SA 6**: The system sends a response for user with command execution results. (In this example the response is "No output from command.
" as user creation does not give output)

We can verify if the execution was successful by submitting a /users GET request with the following parameters:
`{
  "Filter": "*",
  "SearchBase": "DC=Domain,DC=ee"
}`
