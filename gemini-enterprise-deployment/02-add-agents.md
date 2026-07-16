# Challenge Lab Guide: Add Agents to Gemini Enterprise

This guide helps you complete the challenge lab: **Add Agents to Gemini Enterprise**, part of the **Gemini Enterprise Deployment** certification path.

**Video Tutorial:** Coming soon

---

## 📌 Lab Overview
In this challenge lab, you will configure and deploy custom agents to the Gemini Enterprise platform. Specifically, you will build and run a surfer-dude-toned **Brand Voice** agent (using the ADK config and Agent Runtime) and a news-tracking **Agent Designer** agent (configured inside Gemini Enterprise), and then connect both into one Gemini Enterprise application.

**Pass Threshold:** 80%+

---

## 🛠️ Environment & Prerequisites
- Open the lab in an **Incognito window** to avoid account collisions.
- Use only the student credentials from the Lab Setup pane.
- Keep the Cloud Shell Editor/Terminal and the Google Cloud Console tabs open side by side.

---

## 🚀 Step-by-Step Walkthrough

### Task 1 — Set up Cloud Shell as your IDE

1. Click **Activate Cloud Shell** in the console title bar → **Continue** → **Authorize**.
2. Open Cloud Shell in a new window (top-right icon), and click the **Editor (pencil)** icon to switch to the IDE view.
3. Open the **Explorer**, click **Open Folder**, and accept the default student home folder.
4. Close any tutorial or Gemini side panels to maximize screen space.
5. In the Cloud Shell **Terminal**, run the following commands to copy the lab files and install dependencies:
   ```bash
   gcloud storage cp -r gs://YOUR_GCP_PROJECT_ID-bucket/adk_challenge_lab .
   cd adk_challenge_lab
   ```
   ```bash
   export PATH=$PATH:"/home/${USER}/.local/bin"
   python3 -m pip install -r requirements.txt
   gcloud config set project YOUR_GCP_PROJECT_ID
   ```
   > [!IMPORTANT]
   > Replace `YOUR_GCP_PROJECT_ID` with your actual GCP Project ID from the lab setup panel.

---

### Task 2 — Deploy a No-Code ADK Agent to Agent Runtime

#### 2.1 Scaffold the Agent
Run the following command to scaffold a new config-based ADK agent:
```bash
adk create \
  --type=config \
  --project YOUR_GCP_PROJECT_ID \
  --region global \
  --model gemini_flash_model_id \
  brand_voice
```
This creates a `brand_voice/` directory containing `.env` (auth configurations) and `root_agent.yaml` (no-code configurations).

#### 2.2 Edit `root_agent.yaml`
1. In the Cloud Shell Editor, make hidden files visible via **View → Toggle Hidden Files**.
2. Open `brand_voice/root_agent.yaml`. Keep the auto-generated `name` and `model` fields, and update the `description` and `instruction` fields to the following:
   ```yaml
   description: Rewrites content into the Cymbal Pools brand voice.

   instruction: >
     Rewrite text provided to you into the laid-back tone
     of a surfer dude. Include pool puns where possible.
     End each message with a goal of getting outside into
     the sun and water. Periodically add reminders to
     stay hydrated and wear sunscreen.
   ```
   > [!WARNING]
   > The `>` character folds the multi-line block into one string. Keep consistent indentation under `instruction:` or the YAML file will fail to parse.

#### 2.3 Deploy to Agent Runtime
Run the deployment command:
```bash
adk deploy agent_engine \
  --project YOUR_GCP_PROJECT_ID \
  --display_name "Cymbal Pools Brand Voice" \
  --region YOUR_REGION \
  brand_voice
```
- *Note: Replace `YOUR_GCP_PROJECT_ID` and `YOUR_REGION` with the values specified in the lab instructions.*
- The deployment takes ~5–10 minutes. Do not wait for it to finish; proceed to Task 3 in parallel.
- Once the deployment finishes, copy the **resource name** from the terminal output (or find it in **Agent Platform → Agents → Deployments → Cymbal Pools Brand Voice**):
  ```text
  projects/YOUR_PROJECT_NUMBER/locations/YOUR_REGION/reasoningEngines/YOUR_ENGINE_ID
  ```
  You will paste this resource name in Task 6.

---

### Task 3 — Configure OAuth Consent Screen & Client

#### 3.1 Create OAuth Consent Screen
Go to **Google Auth Platform / APIs & Services → OAuth consent screen** and configure:
- **App name**: `Cymbal Pools Auth`
- **User support email**: *Your student lab email address*
- **Audience**: **Internal**
- **Contact information**: *Your student lab email address*

#### 3.2 Create OAuth Client
Go to **APIs & Services → Credentials → Create Credentials → OAuth client ID**:
- **Application type**: Web application
- **Name**: `Gemini Enterprise Client`
- **Authorized redirect URIs**: Copy and paste the redirect URI(s) from the Gemini Enterprise documentation page linked in the lab.

#### 3.3 Save Client Credentials
Copy and save the following values for Task 6:
- **Client ID**
- **Client Secret**

---

### Task 4 — Deploy Gemini Enterprise App & Enable Agent Designer

1. Go to the **Gemini Enterprise** console page.
2. Click **Start 30-day free trial** and select **Continue** to activate the API.
3. Click **Create App** and configure:
   - **Name**: `Cymbal Pools GE`
   - **Location**: `Global`
   - **Company name**: `Cymbal Pools`
4. Set the identity provider to **global Google Identity**.
5. Once the app is created, toggle/enable the **Agent Designer** feature.

---

### Task 5 — Create a No-Code Agent via Agent Designer

1. Open the **web app preview** of your Gemini Enterprise app.
2. Go to the left navigation bar → **Agents** → create a new agent using the Agent Designer. Set the system prompt/instruction to:
   ```text
   Keep me informed of the meaningful updates and differences between models in new pool robot innovations.
   ```
3. Open a chat with this new agent and confirm that the **Google Search connector** is enabled.
4. Test the agent by sending:
   ```text
   What is the latest in pool robot technology, and is it a meaningful improvement over last year's robots?
   ```

---

### Task 6 — Wire the ADK Agent into Gemini Enterprise

#### 6.1 Build the Authorization URI
1. Open `adk_challenge_lab/construct_auth_uri.py` in the Cloud Shell Editor.
2. Find the placeholder `YOUR_CLIENT_ID` and replace it with the **Client ID** you saved in Task 3.
3. Save the file and run it in the terminal:
   ```bash
   cd ~/adk_challenge_lab
   python3 construct_auth_uri.py
   ```
4. Copy the printed encoded URL (begins with `accounts.google.com/o/oauth2/v2/auth?...`).

#### 6.2 Add the Agent to Gemini Enterprise
1. Go to your Gemini Enterprise app panel → **Agents** → click **Add Agent** and choose **Custom agent via Agent Runtime**.
2. Configure **Authorization**:
   - **Authorization name**: `Brand Voice Auth`
   - **Client ID**: *Your Client ID from Task 3*
   - **Client secret**: *Your Client Secret from Task 3*
   - **Token URI**: `https://oauth2.googleapis.com/token`
   - **Authorization URI**: *Paste the URL generated in 6.1*
3. Configure the **Agent**:
   - **Agent name**: `Brand Voice Agent`
   - **Agent description**: `Rewrites content into the Cymbal Pools brand voice.`
   - **Agent Engine reasoning engine**: *Paste the reasoning engine resource name you saved in Task 2*
4. Once the agent appears in the list, set its **User Permissions** to **All Users**.

---

### Task 7 — Chat with the Deployed Agent

1. Refresh your Gemini Enterprise web app preview tab and navigate to the **Agents** page.
2. Click the three-dot menu next to **Brand Voice Agent** and select **Pin** to add it to the left navigation bar.
3. Chat with the agent by sending `hello`.
4. An **Authorize** button will appear. Click it, choose your student account on the consent screen, and click **Allow**.
5. Test the surfer-dude rewrite functionality by sending:
   ```text
   Please rewrite in our brand voice: The part we needed to fix your pool filter has arrived.
   ```

---

## ⚠️ Tips & Common Pitfalls
- **Hidden Files**: Remember to enable hidden files in the editor; otherwise, you won't be able to edit the `.env` file for configurations.
- **YAML Indentation**: Always double-check your spacing under `instruction: >` in `root_agent.yaml`. An incorrect indent will trigger parser errors during deployment.
- **Region Matching**: Verify that you are using the same region string across `adk create`, `adk deploy agent_engine`, and the Gemini Enterprise app configuration.
- **Reasoning Engine Resource Name**: If you forget to copy this during the deployment output, you can recover it by navigating to **Agent Platform → Agents → Deployments**.
- **OAuth Redirect URL**: A mismatch in the OAuth client's redirect URI will prevent the authorization step in Task 7 from succeeding.
- **Extra Whitespace**: Ensure no spaces are accidentally copied alongside the Client ID in the Python helper script.

---

## ✅ Verification Checklist
- [ ] Task 2: No-code ADK agent deployed to Agent Runtime.
- [ ] Task 3: OAuth consent screen and credentials generated.
- [ ] Task 4: Gemini Enterprise app deployed and Agent Designer enabled.
- [ ] Task 5: News-tracking search agent created and tested in the web app preview.
- [ ] Task 6: Custom Agent Runtime agent added and configured with OAuth.
- [ ] Task 7: Deployed agent successfully responds in surfer-dude tone after authorization.
