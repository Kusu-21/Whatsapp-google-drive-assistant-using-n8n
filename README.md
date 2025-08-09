 ##1.Create and Configure Twilio Account
We use Twilio Sandbox for WhatsApp to send and receive WhatsApp
messages.
Create Twilio Account
1. Go to Twilio Sign Up and create a free account.
2. https://www.twilio.com/try-twilio
3. Verify your email and phone number.
4. Once inside, go to Console Dashboard — here you’ll find:
○ Account SID
○ Auth Token
(you’ll need these in n8n credentials later)
Enable WhatsApp Sandbox in Twilio
From the Twilio Console menu, go to:
Messaging → Try it Out → Send a WhatsApp message
1. Click Sandbox Settings.
2. Follow the join instructions:
○ You’ll see a special number and a join code.
○ Send the join code via WhatsApp to that number to
connect your phone to the sandbox.
3. In the same Sandbox Settings page, you’ll see:
4. ○ "When a message comes in" — this is where you’ll paste
your n8n webhook URL later.


##2.Create Google Drive API Credentials
Refer u tube video :
https://youtu.be/ZTbUaN7LU2w?si=9f0rtMSlNmb5ds-n
Or:
We need Google Drive API so n8n can list, move, and delete files in
your Drive.
Set up Google Cloud Project
1. Go to Google Cloud Console.
2. Click Select a Project → New Project.
3. Give it a name and click Create.
4. Enable Required APIs
In your new project:
1. Go to APIs & Services → Library.
2. Enable:
○ Google Drive API
○ Google Sheets API (optional, only if logging commands to
Sheets)
3. Wait for confirmation.
Configure OAuth Consent Screen
1. In the left menu, click OAuth consent screen.
2. Select External.
3. Fill in:
○ App Name
○ User Support Email
○ Developer Contact Info
4. Add your Google account under Test Users.
Create OAuth Credentials
1. Go to APIs & Services → Credentials.
2. Click + Create Credentials → OAuth Client ID.
3. Application Type → Web Application.
4. Name it (e.g., n8n Google Drive).
5. In Authorized redirect URIs, you’ll need to paste the Redirect
URI from n8n:
○ In n8n, go to Credentials → Add Credential → Google
Drive API.
○ Copy the redirect URI shown there.
○ Paste it into Google Cloud before saving.
6. Click Create — copy:
○ Client ID
○ Client Secret



3.SUMMARY Command
1. Google Drive Search — searching file to summarize
2. ○ Finds the target PDF file.
2. Google Drive Download — Download file
○ Downloads the file from Google Drive.
3. Extract PDF Content — Extract from File
○ Extracts text from the PDF.
4. OpenAI Summary — OpenAI Summary
○ Summarizes the content in 3 bullet points.
5. Combine Summaries — Combine Summaries
○ Combines multiple summaries if multiple files were
processed.
6. Twilio WhatsApp Send — twilio whatsapp summary
○ Sends the summary back to the user
