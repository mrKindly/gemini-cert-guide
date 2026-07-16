# Challenge Lab Guide: Accelerate Development with Antigravity

This guide helps you complete the challenge lab: **Accelerate Development with Antigravity**, part of the **Gemini Enterprise Agent Development** certification path.

**Video Tutorial:** [GENAI144 Challenge Lab — Accelerate Development with Antigravity | Google Cloud Skill Badge](https://www.youtube.com/watch?v=oPCTXWXuFeo)

---

## 📌 Lab Overview
In this challenge lab, you will configure a Cloud Workstation environment, register a logistics Model Context Protocol (MCP) server, author an autonomous agent skill with workspace rules, scaffold a Python-based agent application, test it locally, and deploy it to Agent Runtime.

**Timer Discipline:** This is a timed lab environment. Read through this entire guide before starting the lab timer. The total implementation time takes about 60–75 minutes.

---

## 🛠️ Environment & Prerequisites
- Open the lab using an **Incognito browser session** to prevent account collisions.
- Use only the student credentials provided in the Qwiklabs panel.
- Ensure you have a second screen/device to display this guide, as switching out of the Cloud Workstation in-browser window can be slow.

---

## 🚀 Step-by-Step Walkthrough

### Task 1 — Open Antigravity in the Cloud Workstation

1. In the Cloud Console, go to **Cloud Workstations → Overview → Launch** next to your workstation.
2. In the workstation desktop, open the applications menu (bottom-left) and select **Antigravity IDE**.
3. Authenticate: Click **Continue with Google** (or *Stay Signed Out* if prompted) and paste the student credentials.
4. Confirm authentication is successful and click **Open Antigravity - Xdg Open**.
5. Configure the IDE setup wizard:
   - **Theme**: Select your choice.
   - **Development Style**: Select **Review-driven** (safer for graded labs since you inspect changes before they apply).
   - **Build with Google**: Check **SecureCoder** + **Google Antigravity SDK**.
   - **Keybindings**: Select defaults.
6. Open your workspace: Click **Open Folder** → `/home/user/Documents` → Click **Open** (check *Trust the authors of all files...* and choose *Yes*).
7. **Configure Automation Permissions (Time-Saver)**:
   - Open the agent chat panel → Click `...` (options) → **User Settings → Permissions**.
   - Set **Review Policy** to `Always Proceed`.
   - Set **Terminal Command Auto Execution** to `Proceed in Sandbox`.
   *(This prevents the IDE from asking for permission on every command or change).*

---

### Task 2 — Configure the CymbalLogistics MCP Server

1. Open a terminal in the IDE (**View > Terminal** or `` CTRL+` ``).
2. Copy the MCP script from your lab's storage bucket and install dependencies:
   ```bash
   mkdir -p /home/user/Documents/genai144-challenge
   gcloud storage cp gs://<your-lab-bucket>-lab-scripts/cymbal_direct_mcp.py /home/user/Documents/genai144-challenge/
   cd /home/user/Documents/genai144-challenge
   pip3 install mcp[cli] fastmcp --break-system-packages
   ```
   > [!IMPORTANT]
   > Replace `<your-lab-bucket>` with your actual lab instance bucket name.
3. Open `cymbal_direct_mcp.py` to verify the three defined tools: `get_order_status`, `get_customer_loyalty_info`, and `issue_disruption_compensation`.
4. Register the MCP server:
   - Go to the agent chat panel → Click `...` → **MCP Servers → Manage MCP Servers**.
   - Click **View raw config** (opens `mcp_config.json`).
   - Add the server configuration to the JSON:
     ```json
     {
       "mcpServers": {
         "cymbal-logistics": {
           "command": "python3",
           "args": [
             "/home/user/Documents/genai144-challenge/cymbal_direct_mcp.py"
           ]
         }
       }
     }
     ```
   - Save the file, return to the Manage MCP Servers menu, click **Refresh**, and confirm that `cymbal-logistics` shows as enabled with 3 tools.
5. Verify the tool in the agent chat:
   ```text
   @mcp:cymbal-logistics What is the status of order CYM-EC-9921?
   ```
   *(Expect response: Order is delayed due to winter storm).*

#### Checkpoint Upload
Ask the agent chat:
> Please create a file named `summary_task2.md` in `/home/user/Documents/genai144-challenge/` listing the server name and the three tools: get_order_status, get_customer_loyalty_info, and issue_disruption_compensation.

Once created, upload it to the grading bucket in the terminal:
```bash
gcloud storage cp /home/user/Documents/genai144-challenge/summary_task2.md gs://<your-project-id>-grading/
```
*(Replace `<your-project-id>-grading` with your actual grading bucket shown in the lab panel).*

---

### Task 3 — Author an Agent Skill and Workspace Rule

#### 3.1 Create Workspace Rule (`GEMINI.md`)
In the agent chat, send:
```text
Add rules to a GEMINI.md file in the root of my workspace. The rules must be configured as always_on and enforce the following code organization rules:
1. All new python code files must start with a docstring at the top of the file explaining what the file does.
2. All new python code files must start with a commented copyright statement for "Cymbal Direct" at the top of the file.
3. All custom agent skills must be created in the root of the workspace under the .agent/skills/ directory.
```
*Approve the file creation in the IDE when prompted.*

#### 3.2 Create Custom Skill (`winter-storm-triage`)
In the agent chat, send:
```text
Create a new agent skill called winter-storm-triage. It should define the procedure for handling customers whose orders are delayed because of the severe winter storm. Before doing anything else it must call the MCP tools get_order_status and get_customer_loyalty_info to confirm the order and the customer's loyalty tier. Based on the tier, apply this compensation: Platinum gets a $100 credit and an upgrade to Next-Day Air; Gold gets $50 credit and Next-Day Air; Silver gets $25 credit and 3-Day Select; Member gets $10 credit and Priority Shipping. It must then call issue_disruption_compensation to actually issue that credit, and finally write a warm, empathetic message to the customer explaining what happened and what they're getting.
```
*Approve the diff and SKILL.md creation when prompted.*

Test the skill:
```text
/winter-storm-triage a customer's package (order CYM-EC-9921) is lost in the winter storm. Please find their customer ID and loyalty tier, and write a response to the customer.
```

#### Checkpoint Upload
Ask the agent chat:
> Create a file `summary_task3.md` in `/home/user/Documents/genai144-challenge/` detailing the rule file name, skill name, all four tier compensation rules, and the final response generated for order CYM-EC-9921.

Upload the file in the terminal:
```bash
gcloud storage cp /home/user/Documents/genai144-challenge/summary_task3.md gs://<your-project-id>-grading/
```

---

### Task 4 — Scaffold the Agent with Agents CLI

1. In the agent chat, send `/skills` to confirm that `winter-storm-triage` is visible.
2. Run in the workstation terminal:
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   export PATH="$HOME/.local/bin:$PATH"
   uvx google-agents-cli setup
   ```
3. In the agent chat, instruct the agent to scaffold the project:
   ```text
   Use your agents-cli skills to scaffold a new agent project. Name it winter-storm-triage and put it inside /home/user/Documents/genai144-challenge/. Configure it to use the gemini_flash_lite_model_id model.
   ```
4. Approve the implementation plan and configuration dialogs.
5. Test the scaffolded agent in the local playground:
   ```bash
   cd /home/user/Documents/genai144-challenge/winter-storm-triage
   agents-cli playground
   ```
6. Open the printed local URL (e.g., `http://127.0.0.1:8080`), select **app**, and query:
   ```text
   Where is my order CYM-EC-1002?
   ```
   *(Confirm response resolves to Platinum tier and $100 compensation).*
7. Exit playground: Press `CTRL+C` in the terminal.

#### Checkpoint Upload
Ask the agent chat:
> Create a file `summary_task4.md` containing the project name, the path to agent.py, the command to launch the playground, and the playground output for order CYM-EC-1002.

Upload the file in the terminal:
```bash
gcloud storage cp /home/user/Documents/genai144-challenge/summary_task4.md gs://<your-project-id>-grading/
```

---

### Task 5 — Deploy to Agent Runtime

1. In the agent chat, instruct the agent to deploy:
   ```text
   Deploy the winter-storm-triage agent to Agent Runtime in <YOUR_REGION>. Before you package it, make sure you copy cymbal_direct_mcp.py from the project root into the app/ directory so it's bundled with the deployment and the MCP server keeps working in production.
   ```
   *(Ensure you replace `<YOUR_REGION>` with the region from your lab instance).*
2. Approve the generated implementation plan. The deployment takes ~5–10 minutes.
3. Verify in Console: Navigate to **Agent Platform → Agents → Deployments** → Click `winter-storm-triage` → **Playground** and ask:
   ```text
   Where is my order CYM-EC-1002?
   ```

#### Checkpoint Upload
Ask the agent chat:
> Create a file `summary_task5.md` containing the deployed reasoning engine resource ID, region, and runtime service account email.

Upload the file in the terminal:
```bash
gcloud storage cp /home/user/Documents/genai144-challenge/summary_task5.md gs://<your-project-id>-grading/
```

---

## ⚠️ Tips & Common Pitfalls
- **Grading Bucket Name**: Ensure you use the exact grading bucket name provided on the live lab description pane.
- **Path Naming**: The lab checks for `.agent/skills/` (singular). Make sure you follow the lab instructions verbatim in `GEMINI.md` rules.
- **Copy MCP Script**: Do not skip copying `cymbal_direct_mcp.py` into the `app/` directory prior to deployment. If it's missing, the deployed agent will fail to contact the MCP server.
- **Review Settings**: Setting `Always Proceed` for the agent's review policy in Task 1 is highly recommended to prevent execution dialog fatigue.

---

## ✅ Verification Checklist
- [ ] Task 1: Antigravity IDE launched and configured.
- [ ] Task 2: Logistics MCP server configured and tested. `summary_task2.md` uploaded.
- [ ] Task 3: Rules and custom triage skill successfully created and tested. `summary_task3.md` uploaded.
- [ ] Task 4: CLI agent scaffolded, tested on local port. `summary_task4.md` uploaded.
- [ ] Task 5: Agent deployed to Agent Runtime and queried in Cloud console. `summary_task5.md` uploaded.
