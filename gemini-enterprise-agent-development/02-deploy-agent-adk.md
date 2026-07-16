# Challenge Lab Guide: Deploy an Agent with Agent Development Kit (ADK)

This guide helps you complete the challenge lab: **Deploy an Agent with Agent Development Kit (ADK)**, part of the **Gemini Enterprise Agent Development** certification path.

**Video Tutorial:** [Deploy an Agent with Agent Development Kit (ADK) – Challenge Lab | GENAI129](https://www.youtube.com/watch?v=9ILwkWbKkb8)

---

## 📌 Lab Overview
In this challenge lab, you will configure an Agent Search app with a PDF datasheet data store, set up ADK inside Cloud Shell, debug a multi-tool agent that throws client-side errors, implement state management using session values, deploy the agent to Agent Runtime, and verify it via a custom Chainlit user interface.

**Pass Threshold:** 80%+

---

## 🛠️ Environment & Prerequisites
- Open the lab in an **Incognito window** to prevent authentication overrides.
- Keep the Google Cloud Console and the Cloud Shell Editor tabs open side by side.
- Copy your GCP Project ID from the lab's instructions panel and keep it in a scratchpad note.

---

## 🚀 Step-by-Step Walkthrough

### Task 1 — Create the Agent Search App & Data Store

1. Go to **Agent Platform → Agents → Search**.
2. Create the **Search App**:
   | Field | Value |
   |---|---|
   | App type | Custom search (general) |
   | App name | `Paint Search` |
   | Company name | `Cymbal Shops` |
   | Location | `global` |
   | Pricing model | `General` |
3. Create the **Data Store**:
   | Field | Value |
   |---|---|
   | Data source | Cloud Storage |
   | Data type | Documents |
   | Folder or File | File |
   | File to import | `YOUR_GCP_PROJECT_ID-bucket/Cymbal_Shops_Paint_Datasheets.pdf` |
   | Location | `global` |
   | Data store name | `Cymbal Paint` |
   | Document parser | Layout Parser |
   | Enable table annotation | Enabled |
   | Include ancestor headings | Enabled |
   | Pricing model | `General` |
4. **Grading Check**: Ingestion takes a few minutes. Click **Check my progress** to save points for this task, and proceed to Task 2/3 while the document status indexes.

---

### Task 2 — Install ADK and Environment Setup

1. Open Cloud Shell and switch to the **Editor** view.
2. In the terminal, fetch the project files and install requirements:
   ```bash
   gcloud storage cp -r gs://YOUR_GCP_PROJECT_ID-bucket/adk_challenge_lab .

   export PATH=$PATH:"/home/${USER}/.local/bin"
   python3 -m pip install -r adk_challenge_lab/requirements.txt
   python3 -m pip install chainlit==2.11.1
   ```
3. Locate your search engine ID in **Agent Platform → Agents → Search → Apps** (e.g., `paint-search_1756...`).
4. Build the configuration `.env` file:
   ```bash
   cd ~/adk_challenge_lab
   cat << EOF > .env
   GOOGLE_GENAI_USE_VERTEXAI=TRUE
   GOOGLE_CLOUD_PROJECT=YOUR_GCP_PROJECT_ID
   GOOGLE_CLOUD_LOCATION=GCP_LOCATION
   RESOURCES_BUCKET=YOUR_GCP_PROJECT_ID-bucket
   MODEL=gemini_flash_model_id
   SEARCH_ENGINE_ID=YOUR_ID
   EOF

   cp .env paint_agent/.env
   ```
   *(Be sure to replace placeholders with your project ID, location, model ID, and search engine ID)*.

---

### Task 3 — Debug the Paint Agent

1. Run the initial agent in the terminal to observe the crash:
   ```bash
   adk run paint_agent
   ```
2. Type `hello`, then `yes` when prompted. You will hit an invalid argument exception:
   ```text
   google.genai.errors.ClientError: 400 INVALID_ARGUMENT. {'error': {'code': 400, 'message': 'Multiple tools are supported only when they are all search tools.', 'status': 'INVALID_ARGUMENT'}}
   ```
   > [!NOTE]
   > **Why this happens**: The root agent mixes sub-agents (which register a transfer tool) and function tools. One of the sub-agents (`search_agent`) uses a `VertexAiSearchTool`. In Gemini, if any active tool is a search tool, all active tools must be search tools.
3. **The Fix**: Wrap `search_agent` inside an `AgentTool` object so the root agent interfaces with it as a standard function tool rather than as a control-transfer sub-agent.
4. Open `adk_challenge_lab/paint_agent/agent.py` in the editor.
5. Import `AgentTool` and update the `root_agent` configuration:
   - Remove `search_agent` from the `sub_agents` list.
   - Wrap and insert it into the `tools` list:
     ```python
     from google.adk.tools.agent_tool import AgentTool
     from .sub_agents.search_agent.agent import search_agent

     root_agent = Agent(
         # ... existing config
         sub_agents=[room_planner],  # search_agent removed from here
         tools=[
             AgentTool(agent=search_agent, skip_summarization=False),
             # ... other existing tools
         ],
     )
     ```
6. Re-run and verify the fix:
   ```bash
   adk run paint_agent
   ```
   *Verify it successfully answers queries about paint names and prices (e.g. EcoGreens).*
7. Exit the local agent by typing `exit`.

---

### Task 4 — Implement Session State & Templating

#### 4.1 Update `tools.py`
1. Open `adk_challenge_lab/paint_agent/tools.py`.
2. Find `set_session_value` and update it to store the parameters inside the session state dictionary and return the confirmation status:
   ```python
   def set_session_value(key: str, value: str, tool_context: ToolContext) -> str:
       tool_context.state[key] = value
       return f"stored '{value}' in '{key}'"
   ```

#### 4.2 Fix Coverage Calculator Templates
1. Navigate to the nested sub-agent: `sub_agents/room_planner/sub_agents/coverage_calculator/agent.py`.
2. Locate the instruction string containing the static uppercase placeholders (`SELECTED_PAINT` and `COVERAGE_RATE`).
3. Replace them with ADK's optional templating syntax to safely parse dynamic session values:
   ```text
   # Before
   "The user selected SELECTED_PAINT with a coverage rate of COVERAGE_RATE."

   # After
   "The user selected {SELECTED_PAINT?} with a coverage rate of {COVERAGE_RATE?}."
   ```
   *(Note the `?` character, which prevents ADK from crashing if the state keys are not initialized yet)*.

#### 4.3 Test Local Chat Flow
1. Start the local web agent:
   ```bash
   adk web --allow_origins "regex:https://.*\.cloudshell\.dev"
   ```
2. Open the printed Dev UI link, select `paint_agent`, and verify this conversation path:
   - Prompt: `hello`
   - Prompt: `yes` (Agent returns EcoGreens, Forever Paint, etc.)
   - Prompt: `I'd like to use EcoGreens` (Verify the "State" tab updates with `SELECTED_PAINT`)
   - Prompt: `Just one room, my office`
   - Prompt: `Deep Ocean`
   - Prompt: `3m by 4m. 3m high. 1 door, 2 windows.`
   - Prompt: `Two coats.` (Confirm it returns a calculation of **74 sq meters**).
3. Exit the test server in the terminal using `Ctrl+C`.

---

### Task 5 — Deploy to Agent Runtime

1. Package and deploy the agent to the runtime service:
   ```bash
   cd ~/adk_challenge_lab
   adk deploy agent_engine --display_name "Paint Agent" .
   ```
2. While the deployment executes (~5–10 min), go to **IAM & Admin** in the console.
3. Find the deploying service account email from the deployment log and grant it two roles:
   - **Agent Platform User**
   - **Discovery Engine User**
4. Copy the resource ID printed in the deployment confirmation logs.

---

### Task 6 — Test the Deployed Agent in Chainlit

1. Open `adk_challenge_lab/chainlit_ui/app.py` in the Editor.
2. Locate the line fetching the agent, and paste your copied resource ID:
   ```python
   agent = client.agent_engines.get(name='YOUR_AGENT_RESOURCE_NAME')
   ```
3. Run the Chainlit application:
   ```bash
   cd ~/adk_challenge_lab/chainlit_ui
   chainlit run app.py
   ```
4. Click the URL `http://localhost:8000` and walk through a two-room testing sequence:
   - Select **Forever Paint**
   - Room 1 (Living Room): 5×4×2.5m, 1 door, 3 windows, 2 coats. (*Confirm: 77 sq meters*).
   - Room 2 (Baby's Room): 3×3×2.5m, 1 door, 1 window, 2 coats. (*Confirm: 53 sq meters*).

---

## ⚠️ Tips & Common Pitfalls
- **Search Tool Restriction**: Combining standard tools/agents and search agents without using `AgentTool` triggers a Bad Request API error.
- **Optional Templating Syntax**: Do not forget the `?` suffix in `{SELECTED_PAINT?}`. Otherwise, if the state is queried before the paint is selected, the application will crash.
- **IAM Permissions**: If the deployed agent returns errors when querying the datasheet, ensure the runtime service account has the **Discovery Engine User** and **Agent Platform User** roles.

---

## ✅ Verification Checklist
- [ ] Task 1: Paint Search app created and datasheet indexing is complete.
- [ ] Task 2: Required Python dependencies and Chainlit are installed.
- [ ] Task 3: Root agent imports `AgentTool` and wraps `search_agent`.
- [ ] Task 4: State storage and optional instruction templates are configured.
- [ ] Task 5: Agent deployed to Agent Runtime and IAM permissions are assigned.
- [ ] Task 6: Chainlit UI tests return 77 sq m and 53 sq m calculations.
