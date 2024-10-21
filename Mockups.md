# User creation in Active Directory [#UC1](../wiki/Use-Cases#use-case-1-create-new-user-account-in-active-directory)

1. **UA 1**: An admin is making POST request to create a new user account through the SwaggerUI.
2. **UA 2**: An admin is providing payload in request for user creation.

`{`
  `"command": "New-ADUser -Name 'Alice Johnson' -GivenName 'Alice' -Surname 'Johnson' -SamAccountName 'ajohnson013' -UserPrincipalName 'ajohnnson03@domain.com' -Path 'CN=Users,DC=Domain,DC=ee' -AccountPassword (ConvertTo-SecureString 'ComplexP@ssw0rd4567' -AsPlainText -Force) -Enabled $true"`
`}`

4. **SA 3**: The system saves command in the database.
5. **SA 4**: Powershell script retrieves command from database and executes it in Active Directory. [#UC2](../wiki/Use-cases#use-case-2-execute-command-on-active-directory)
6. **SA 5**: After successful execution command status is changed for completed and result is saved to database. [#UC19](../wiki/Use-Cases#use-case-19-update-command-status-in-database), [#UC21](../wiki/Use-Cases#use-case-21-store-command-results-in-database)
9. **SA 6**: The system sends a response for user with command execution results. (In this example the response is "No output from command.
" as user creation does not give output)

We can verify that the execution was successful by submitting another request with payload `{"command": "Get-ADUser -Filter * -SearchBase \\"DC=Domain,DC=ee\\""}`
