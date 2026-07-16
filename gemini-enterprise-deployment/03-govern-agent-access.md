# Challenge Lab Guide: Govern Agent Access with Gemini Enterprise Agent Platform

This guide helps you complete the challenge lab: **Govern Agent Access with Gemini Enterprise Agent Platform**, part of the **Gemini Enterprise Deployment** certification path.

**Video Tutorial:** Coming soon

---

## 📌 Lab Overview
In this challenge lab, you will configure and govern access control permissions for a custom database agent (specifically, a BigQuery agent) deployed to the Agent Runtime environment. The core focus is to deploy the agent using **Agent Identity** (ensuring the agent runs under its own secure service identity instead of borrowing the developer's credentials) and grant it minimal required access privileges in BigQuery.

**Pass Threshold:** 80%+

---

## 🛠️ Environment & Prerequisites
- Run the lab in an **Incognito window** to prevent credentials collisions.
- Use only the temporary credentials provided in the lab's launch window.
- Keep the Cloud Shell Editor/Terminal and the Google Cloud Console tabs open side by side.

---

## 🚀 Step-by-Step Walkthrough

### Task 1 — Environment Setup

#### 1.1 Enable the API
- In the Cloud Console search bar, search for **Agent Engine** (or Agent Platform / Discovery Engine).
- Click on the service page and select **Enable APIs** if prompted.

#### 1.2 Pull the Starter Code
In your Cloud Shell **Terminal**, run:
```bash
gcloud storage cp -r STORAGE_BUCKET/bigquery_agent_installer .
```
> [!IMPORTANT]
> Replace `STORAGE_BUCKET` with the exact path provided in the lab's instructions page (looks like `gs://YOUR_PROJECT_ID-bucket/bigquery_agent_installer`).

#### 1.3 Install Dependencies
```bash
export PATH=$PATH:"/home/${USER}/.local/bin"
python3 -m pip install -r bigquery_agent_installer/requirements.txt
gcloud config set project YOUR_GCP_PROJECT_ID
```
> [!NOTE]
> If you are unsure whether your project is configured correctly, run `gcloud config get-value project` to verify.

#### 1.4 Write the Configuration Environment File
Create the `.env` file for the agent configuration:
```bash
cd ~/bigquery_agent_installer
cat << EOF > bigquery_agent/.env
GOOGLE_GENAI_USE_VERTEXAI=TRUE
GOOGLE_CLOUD_PROJECT=YOUR_GCP_PROJECT_ID
GOOGLE_CLOUD_LOCATION=global
MODEL=gemini-2.5-flash
EOF
```

---

### Task 2 — Deploy the Agent with Agent Identity

1. In the Cloud Shell Editor, make hidden files visible if needed (**View → Toggle Hidden Files**).
2. Open `deploy.py` in the editor.
3. Fill in the required placeholders with your lab-specific values:
   - `AGENT_NAME`: E.g., `invoice-agent` (or as specified in the lab instructions).
   - `STAGING_BUCKET_NAME`: The Cloud Storage bucket provided in the lab (starts with `gs://`).
   - `MODEL_VERSION`: `gemini-2.5-flash`.
   - `PROJECT_ID`: Your GCP Project ID.
   - `REGION`: The default region for your lab instance (e.g., `us-central1` - verify in the Lab Setup pane).
4. **Configure Identity Settings (Critical Grading Point)**:
   Modify the deployment identity line in `deploy.py` to specify agent identity:
   ```python
   identity_type=types.IdentityType.AGENT_IDENTITY
   ```
   *Note: Ensure the package imports `types` at the top of the file: `from vertexai import types`.*
5. Run the deployment script in the terminal:
   ```bash
   python3 deploy.py
   ```
   *Deployment takes ~5–10 minutes. Proceed to read Task 3 while this script executes.*

---

### Task 3 — Grant BigQuery Permissions to the Agent Identity

#### 3.1 Confirm Initial Query Fails
1. Go to the Cloud Console → **Agent Engine → Deployments**.
2. Click your newly deployed agent and navigate to the **Playground** tab.
3. Send this query:
   ```text
   What is the schema of the invoice table?
   ```
4. Confirm you get an **Access Denied** error. This verifies the agent does not run with your user privileges and has no BigQuery access yet.

#### 3.2 Grant Roles to Agent Principal
1. Go to your agent deployment page and open the **Identity** tab.
2. Copy the **Agent Principal** / **Agent Identity** value shown for the agent. It is a full principal identifier, not an email address, and looks similar to:
   ```text
   principal://agents.global.org-ORGANIZATION_ID.system.id.goog/resources/aiplatform/projects/PROJECT_NUMBER/locations/LOCATION/reasoningEngines/ENGINE_ID
   ```
3. Navigate to **IAM & Admin → IAM → Grant Access**.
4. Configure the grant:
   - **New principals**: *Paste the full Agent Principal / Agent Identity identifier*
   - **Roles**:
     - `BigQuery Data Editor` (`roles/bigquery.dataEditor`)
     - `BigQuery User` (`roles/bigquery.user`)
5. Click **Save** and wait 30–60 seconds for IAM permissions to propagate.

---

### Task 4 — Validate Agent Access in the Playground

Go back to **Agent Engine → Deployments → Playground** and run the following queries. Verify each returns a successful, non-error data output:

1. Request the table schema:
   ```text
   What is the schema of the invoice table?
   ```
2. Request total unpaid count:
   ```text
   What is the total number of unpaid invoices we currently have?
   ```
3. Query specific date-relative records:
   ```text
   What was the total sum of the invoice totals that arrived in [second-to-last month in the sample data]? What invoices are not paid?
   ```
   > [!TIP]
   > The sample data in the database is dynamically generated relative to the current date. Do not hardcode a specific month name (like "April"); read the data returned by the agent and ask for the relative month as instructed.

---

## ⚠️ Tips & Common Pitfalls
- **Access Denied persists**: Double-check the principal identifier. Ensure you granted the roles to the *Agent Principal* / *Agent Identity* shown in the Identity tab, and not to your own student email or a staging service account.
- **Identity Type Enum**: A common deployment script crash is due to specifying a string for `identity_type` or omitting imports. Always use the enum `types.IdentityType.AGENT_IDENTITY` and verify `from vertexai import types` is present.
- **Deployment Timeout**: If the deployment script hangs in Cloud Shell, check your session connection. You can stop and safely rerun `python3 deploy.py` (deployments are idempotent).
- **Environment Variables**: Ensure your `.env` contains the correct `GOOGLE_CLOUD_PROJECT` identifier.

---

## ✅ Verification Checklist
- [ ] Task 1: Agent Engine API enabled and installer files copied.
- [ ] Task 2: Agent deployed using the `AGENT_IDENTITY` type.
- [ ] Task 3: Agent Principal / Agent Identity granted BigQuery Data Editor and User roles.
- [ ] Task 4: Playground queries succeed and return valid data from BigQuery.
