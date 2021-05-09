# Integrating auth into the program
Since I have no intention of deploying this as a verified desktop app, setup instructions are as follows:
1. [Set up an account with Google Cloud Platform](https://developers.google.com/workspace/guides/create-project).
2. Then, [configure the OAuth consent screen](https://developers.google.com/workspace/guides/create-credentials#configure_the_oauth_consent_screen) for your project. Be sure to add yourself as a test user.
3. Next [create an OAuth client ID credential](https://developers.google.com/workspace/guides/create-credentials#create_a_oauth_client_id_credential). You will be [creating Desktop application credentials](https://developers.google.com/workspace/guides/create-credentials#desktop).
4. Download the created credentials JSON file and save it as credentials.json inside the top level of your local copy of this repository.
5. When you run the program, it will prompt you to authorize it to access your Google account.

# Example of a valid screenshot
The screenshot should include the scheduled shifts (not the punched shifts) and their dates, like this:
![](https://github.com/hkcountryman/teamworks-grabber/blob/assets/tmp.png)