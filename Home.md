
This app was created using the instructions available at [https://aws.amazon.com/getting-started/hands-on/build-react-app-amplify-graphql/](https://aws.amazon.com/getting-started/hands-on/build-react-app-amplify-graphql/)

I found that the time that it said it would take was optimistic.

I had an issue building after adding the backend and auth - CLI version needed to be set to latest in the Amplify Console > Build Settings > Build Image Settings.

I then had to reauthenticate to GitHub. I tried deleting the webhooks but that didn't help. I then deleted the Branch in the General Settings and tried reconnecting to the repo and it still failed.

This time I got the message: You do not have a role attached to your app

[https://docs.aws.amazon.com/amplify/latest/userguide/how-to-service-role-amplify-console.html](https://docs.aws.amazon.com/amplify/latest/userguide/how-to-service-role-amplify-console.html)

The rest of the instructions were straight forward and I have a working app with Notes functionality.

Overall a good experience, most of the instructions were clear and with a bit of persistence I resolved the build issues I had.


