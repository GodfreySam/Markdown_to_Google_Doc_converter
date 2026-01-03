# Markdown to Google Doc Converter

This notebook converts markdown meeting notes into a well-formatted Google Doc using the Google Docs API.

## Step 1: Install Required Packages
## Step 2: Set Up Credentials Using Colab Secrets
   1. Click on the **key icon** in the left sidebar (or View → Table of contents → Secrets)
   2. Click **"+ Add new secret"**
   3. **Name:** `GOOGLE_CREDENTIALS_JSON`
   4. **Value:** `credentials.json`  content


### Authentication Note
When you run the conversion, you'll be asked to:
1. Visit a URL to authorize the app
2. Copy the authorization code
3. Paste it back into the notebook

This is a one-time process - the token will be saved for future use.

**Authentication Method:**
- Uses manual authorization flow (most reliable in Colab)
- Automatically reads redirect URI from your credentials file
- Simple process: Click link → Authorize → Copy code from URL → Paste code
- Works with both Desktop App and Web App credentials
- **Important:** The redirect URI from your credentials must be added to Google Cloud Console

## Step 3: Import Libraries
## Step 4: Define Markdown Content
## Step 5: Define Converter Class


## Try It Out!

**👉 [Open the notebook in Google Colab](https://colab.research.google.com/drive/18nd4AV_7gQyfsoLy1NA3YHgBIF7uFotT)**

