# This is review of the project DigiDoc4Business as part of the course Software Project at the University of Tartu

## Issues found
It is not documented that in order for application to work you have to change baseURL to your machine's IP address. Had to figure that out by inspecting the code.

The `<Stack.Screen name="MyFiles" component={MyFiles} />` line is missing from the navigator, effectively breaking the signing process, as it fails to go from verification screen back to signing screen. Also when on MyFiles screen the 'back' button shouldn't lead back to the verification screen.

If you want to cancel signing by hitting 'back' arrow on the verification screen you are logged out, which I assume is not an intended behavior.

