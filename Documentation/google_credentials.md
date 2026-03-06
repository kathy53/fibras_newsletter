# Setting up Google Credentials for n8n

1. Google Cloud Console:
- Go to console.cloud.google.com.
- Create a New Project (e.g., "n8n-fibras").
- Go to APIs & Services > Library and search for "Gmail API". Click Enable.
- Go to OAuth consent screen: Choose External, fill in the App Name (e.g., "n8n") and your email, a contact email, check Terms and conditions, and click "Create". 



2. Create Credentials in the Google Cloud Console:

- On the left sidebar, click on Credentials.
- Click + Create Credentials at the top.
- Select OAuth client ID.
- Application type: Select Web application.
- Name: You can leave it as "Web client 1" or name it as you want.

Go to n8n and create a new credential.
- Click create credential
- Look for Gmail OAuth2 API
- Look for the field OAuth Redirect URL. It should look like https://<your-n8n-url>/rest/oauth2-credential/callback. Copy this URL.

Return to Google Cloud Console and paste the URL into the OAuth Redirect URL field.
- Scroll down to the Authorized redirect URIs section.
- Click + Add URI.
- Paste the URL you just copied from n8n.
- Click Create.
- A window will pop up with your Client ID and Client Secret.

Return to n8n 
Copy both and paste them into the corresponding fields in n8n, then click "Sign in with Google"

---
If **Sign in with Google** doesn't work, try this:
- Go to Google Cloud Console, go back to the OAuth consent screen.
- Go to Audience
- Search for "Test users" and click on Add user, enter your n8n email and click Save

Return to n8n and try again

- Check the box for: "Read, compose, and send emails from your Gmail account".

---

## Note on "Production" Status
- **Safety**: Setting the app to **"Production"** in Google Cloud does **NOT** make your data public. Only your n8n instance (which has your unique Client Secret) can use it.
- **Persistence**: You **MUST** set it to "Production" (click **"Publish App"**) so that the connection doesn't expire every 7 days. This allows the daily newsletter to run forever without you logging in again.
- **Verification**: You do **NOT** need to submit the app for verification. Google allows "Unverified" apps for private use indefinitely.