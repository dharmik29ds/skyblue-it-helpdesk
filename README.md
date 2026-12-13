# SKY BLUE IT Helpdesk Management System

A responsive employee ticket portal and IT admin dashboard, designed with the supplied SKY BLUE logo. Deployable to Vercel and backed by Google Sheets.

## Included
- Employee ticket form (no employee sign-in)
- Automatic ticket IDs
- Admin dashboard with search, status, assignee and notes
- Google Sheets storage in a `Tickets` tab
- Mobile-friendly blue/white design

## Before deployment
This ZIP is a ready project source, but it cannot connect to your private Google Sheet until you add your own Google service-account credentials and sheet ID. **No existing sheet is deleted or modified by this project.** The app creates/uses a tab named `Tickets` in the spreadsheet you configure. Use a new spreadsheet for a clean start and keep the old one as backup.

### 1. Create a new Google Sheet
Create a blank spreadsheet named `SKY BLUE IT Helpdesk`. Copy the ID from its URL:
`https://docs.google.com/spreadsheets/d/YOUR_SHEET_ID/edit`

### 2. Enable Google Sheets API and create a service account
1. Open Google Cloud Console and create/select a project.
2. Enable **Google Sheets API**.
3. Create a service account and generate a JSON key.
4. Copy the service account email (ends in `iam.gserviceaccount.com`).
5. Share your new spreadsheet with that email as **Editor**.
6. Keep the JSON key private. Never commit it to GitHub.

### 3. Push to GitHub
1. Create a new empty GitHub repository, e.g. `skyblue-it-helpdesk`.
2. Extract this ZIP.
3. Open the extracted folder in VS Code.
4. In the VS Code terminal run:

```bash
npm install
 git init
 git add .
 git commit -m "Initial SKY BLUE IT Helpdesk"
 git branch -M main
 git remote add origin https://github.com/YOUR-USERNAME/skyblue-it-helpdesk.git
 git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. If Git is already initialized, do not run `git init` again; add the remote and push as appropriate.

### 4. Deploy on Vercel
1. Sign in to Vercel using GitHub.
2. Import the `skyblue-it-helpdesk` repository.
3. Framework preset: **Other**; Build Command: leave empty; Output Directory: `.`.
4. Add these Environment Variables under Project Settings → Environment Variables:

| Key | Value |
|---|---|
| `GOOGLE_SHEET_ID` | ID of the new Google Sheet |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Entire service-account JSON on one line |
| `ADMIN_PASSWORD` | A strong, private admin password |

5. Deploy. Redeploy after changing environment variables.

### 5. Admin access
Open the deployed site and click **Admin / IT Team**. Enter the `ADMIN_PASSWORD` value. Do not share it with employees.

## Security notes
- Keep service-account JSON and admin password only in Vercel Environment Variables.
- Do not commit `.env` files or credentials to GitHub.
- Restrict GitHub repository access if the source is private/internal.
- The admin dashboard uses a shared password. For production with multiple IT staff, add individual accounts/roles before wider rollout.
- Google Sheets API quotas and access permissions apply.

## Local development
```bash
npm install
npx vercel dev
```
Set the environment variables in a local `.env` file (never commit it).
