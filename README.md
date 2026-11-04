# FMS Flow Editor

Draw a process as a flowchart where every box carries What, Who, How and When, then build it in the BCI FMS sheet with the BMP Formulas menu, step by step.

- Everyone signs in with their own Google account.
- Each person's flows are saved in a private editor folder in their own Google Drive. Nobody sees anyone else's work.
- Each FMS tab is linked to that person's own copy of the BCI FMS template, made in the same Google account. The BMP Formulas stay untouched.
- The editor only gets access to the sheets a person picks, plus its own private folder. Google rates both of these permissions as non-sensitive.

Live address once set up: **https://azharaqazi.github.io/fms-flow-editor/**

---

## Setup (one time, about 20 minutes)

### Part 1. Put the files on GitHub

1. Go to https://github.com/new
2. Repository name: `fms-flow-editor`. Choose **Public**. Click **Create repository**.
3. On the next page click **uploading an existing file**. Drag in `index.html`, `config.js` and `README.md`. Click **Commit changes**.
4. Open **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder **/ (root)**. Click **Save**.
5. After a minute or two the site is live at https://azharaqazi.github.io/fms-flow-editor/ . It will say "not connected to Google yet" until Part 3 is done.

### Part 2. Create the Google sign-in (use azhar@precihole.com)

1. Open https://console.cloud.google.com and sign in with azhar@precihole.com.
2. Click the project picker at the top, then **New project**. Name it `FMS Flow Editor`. Click **Create**, then select the new project.
3. Go to **APIs & Services > Library**. Search for and **Enable** both:
   - Google Drive API
   - Google Picker API
4. Go to **Google Auth Platform** (in older consoles: **APIs & Services > OAuth consent screen**) and click **Get started**:
   - App name: `FMS Flow Editor`
   - User support email: your email
   - Audience: **External** (so BCI members outside Precihole can sign in)
   - Contact email: your email
   - Agree and click **Create**.
5. In **Data Access**, click **Add or remove scopes** and tick these (use the filter box):
   - `.../auth/drive.file`
   - `.../auth/drive.appdata`
   - `openid`, `.../auth/userinfo.email`, `.../auth/userinfo.profile`

   Click **Update**, then **Save**. All of these are listed as non-sensitive.
6. In **Clients**, click **Create client**:
   - Application type: **Web application**
   - Name: `FMS Flow Editor web`
   - Authorised JavaScript origins: add `https://azharaqazi.github.io`
   - Click **Create** and copy the **Client ID** (ends with `.apps.googleusercontent.com`).
7. Go to **APIs & Services > Credentials > Create credentials > API key**. Then edit the new key:
   - Application restrictions: **Websites**, add `https://azharaqazi.github.io/*`
   - API restrictions: **Restrict key**, tick **Google Picker API**
   - **Save**, and copy the key.
8. Go to **IAM & Admin > Settings** (or the project Dashboard) and copy the **Project number** (only digits).
9. Go to **Google Auth Platform > Audience** and click **Publish app** so it is **In production**. Until you do, only people you add as test users can sign in, and they have to sign in again every 7 days. Do not upload a logo for now: a logo triggers Google's brand review.

### Part 3. Connect the two

1. In the GitHub repository, open `config.js` and click the pencil icon to edit.
2. Paste the Client ID, API key and Project number in place of the three `PASTE_...` values. Keep the quotes.
3. Click **Commit changes**. Wait a minute, then open https://azharaqazi.github.io/fms-flow-editor/ and sign in.

These three values are safe to publish. Google only accepts them from the address you allowed in Part 2.

---

## Bringing in flows from the Claude version

1. In the Claude version of the editor, click **Export > Save all tabs as one file**.
2. In the GitHub version, click the list button at the bottom left, then **Bring in a flow file**, and pick that file.

---

## What every user sees

1. **Sign in with Google.** Use the account where the FMS sheets should live, usually the work account.
2. **First time only:** company name, office hours, working days, then the FMS tabs they need (Requirement, PO, Receipt and so on). Tabs work like Google Sheets tabs: add, rename, colour, reorder, hide, delete.
3. **Draw the flow.** Every box carries What, Who, How and When, and can be resized. Switch on Help in the top bar and hover anything to see what it does.
4. **Link a sheet for each tab:** click **Make a copy of the BCI template**, click Make a copy in Google, then **Pick my copy from Google Drive**.
5. **Build in Sheet:** the guide lists every BMP Formulas menu click and field value in order (Setup, Add First Step, one Add Step per box). If a box changes later, its card turns amber.

---

## If something goes wrong

| What you see | Fix |
|---|---|
| "not connected to Google yet" | `config.js` still has a `PASTE_...` value. |
| Google says "origin not allowed" or "invalid_client" | In the OAuth client, the JavaScript origin must be exactly `https://azharaqazi.github.io` with no slash or path. |
| "Access blocked" or only some people can sign in | The app is still in Testing. Publish it (Part 2, step 9). |
| The Google window does not open | The browser is blocking pop-ups. Allow them for azharaqazi.github.io. |
| The file picker says the developer key is invalid | Check the API key restrictions (Part 2, step 7) and that the Google Picker API is enabled. |
| The BMP Formulas menu is missing in a new copy | Close the sheet and open it again. The first menu click asks you to authorise the script: choose your account, Advanced, then Allow. |
