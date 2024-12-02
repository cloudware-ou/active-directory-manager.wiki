It is not documented that in order for application to work you have to change baseURL to your machine's it address. Had to figure that out by inspecting the code. In fact `127.0.0.1` works perfectly fine for me so I don't understand why not just use it.

The `<Stack.Screen name="MyFiles" component={MyFiles} />` line is missing from the navigator, effectively breaking the signing process, as it fails to go from verification screen back to signing screen.

If you want to cancel signing by hitting 'back' arrow on the verification screen you are logged out.

