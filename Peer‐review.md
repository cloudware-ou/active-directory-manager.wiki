# This is review of the project DigiDoc4Business as part of the course Software Project at the University of Tartu

## Issues found

### Installation
Installation is fine. Possible improvements could include specifying the minimal Java version as well as to put installation instructions for Backend first (in order to avoid possible confusion when user tries to run frontend without backend active).

### Frontend review
It is not documented that in order for application to work you have to change baseURL to your machine's IP address. Had to figure that out by inspecting the code. In fact (at least when testing both the server and the client on the same machine) `127.0.0.1` could be used.

Upon 'successful' signing the user is not sent back to the MyFiles screen and is stuck on the Verification screen. I solved this for myself by adding `<Stack.Screen name="MyFiles" component={MyFiles} />` line to the NavigationContainer. Drawer manu doesn't come back though.

If you want to cancel signing by hitting 'back' arrow on the verification screen you are logged out, which I assume is not an intended behavior.

### Backend review
Perhaps it would be better if backend, as a REST application, would always return data in JSON format when HTTP requests are made to it.

Appropriate HTTP status codes should be used (https://www.baeldung.com/rest-api-error-handling-best-practices) including on success. For example code 201 when file is uploaded. Consider using ResponseEntity for HTTP responses.

Some bussiness logic is in the Controller classes. It should be separated.
