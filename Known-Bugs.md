##### `Login Failed` after clicking the `Authorize with GitHub` button
First seen in v0.1.1, became more frequent in v0.2.0  
If the message is simply `Login Failed` with no extra information it means Tangerine did not receive a valid response from the GitHub OAuth API. This could mean the connection failed or the code received from GitHub is invalid or expired.

The occurrence of this particular error sometimes blocks a user from accessing the web interface. If this happens after clicking the `Authorize` button multiple times you can continuously refresh the `Login Failed` page if the `code=...` parameter is in the pages URL. If the code is valid it will work after a few refreshes (meaning there is a connection error).