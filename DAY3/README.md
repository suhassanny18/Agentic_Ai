# 🧩 Day 3: Prompt Templates, Memory, Evaluation & Agent Preview

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Suhas/24B11CS049_DriveReady_OPC_2026/blob/main/DAY3/task.ipynb)

A complete walkthrough of the ideas, setup, and code behind **Day 3** of the Agentic AI Workshop — modified to run on the **Google Gemini API** (`langchain-google-genai`).

---

## 🎯 Assignment Summary
Turn raw API calls into reusable **LangChain LCEL pipelines** using `ChatPromptTemplate`, `MessagesPlaceholder`, and `StrOutputParser`, score prompt quality methodically with a CSV test suite, and get a first look at LangChain's `create_agent`.

- **Main Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY3/task.ipynb)
- **Test Suites:**
  - [`tests.csv`](file:///c:/Users/Suhas/AgenticAI/DAY3/tests.csv) — Sweet Crumbs Home Bakery (10 test cases)
  - [`brightpage_tests.csv`](file:///c:/Users/Suhas/AgenticAI/DAY3/brightpage_tests.csv) — BrightPage Stationery & Office Supplies (10 test cases)
- **Model Involved:** `gemini-3.5-flash-lite` via the Google Gemini API (`ChatGoogleGenerativeAI`)

---

## 🧠 Core Engineering Ideas

### 1. Reusable LCEL Pipeline (`bakery_template | chat_model | StrOutputParser()`)
No more hand-building message lists and pulling out `.content` each time:
- **`ChatPromptTemplate.from_messages(...)`**: Neatly organizes the `system` text, earlier conversation (`chat_log`), and `human` input.
- **`MessagesPlaceholder("chat_log")`**: Drops the multi-turn conversation straight into the template.
- **`StrOutputParser()`**: Turns the model's `AIMessage` result into an ordinary Python `str`.

### 2. Automated Prompt Scoring (`tests.csv`)
Trying a prompt in just 1–2 chats lets regressions slip through. A CSV test suite pairs realistic customer `question` entries with fixed `must_include` checks, so every prompt edit produces a measurable pass rate (`hits / total`).

### 3. Temperature & Consistency (`0.3` vs `1.0`)
- **`temperature=0.3`**: Keeps prices, policies, and fallback wording steady from run to run.
- **`temperature=1.0`**: Adds variety to replies, which can make wording drift between identical test runs.

### 4. Agent Preview (`create_agent`)
`from langchain.agents import create_agent` bundles the model, system prompt, and tools into an agent loop. With `tools=[]` it acts like a regular pipeline; once tools (such as stock or price lookup) are added, it becomes a multi-step reasoning agent.

### 5. Picking the Right Approach: Plain Code vs One LLM Call vs Agent
| Business Task (BrightPage Stationery) | Approach | Reason |
| :--- | :--- | :--- |
| Work out cart subtotal, 10% bulk discount, and ₹40 delivery charge | **Plain code** | Deterministic arithmetic — exact, free, and immediate. |
| Tag a customer message as `order`, `inquiry`, or `complaint` | **One LLM call** | Language classification needs comprehension, not tool loops. |
| Look up stock, calculate bulk totals, and record an order from start to finish | **Agent** | Calls for multi-step reasoning and choosing which tools to use. |

---

## 🏗️ Notebook Code Walkthrough

1. **Cell 1 · Setup (Gemini API):** Installs `langchain` and `langchain-google-genai`, finds `GOOGLE_API_KEY` (Colab Secrets, `.env`, or a prompt), and creates `ChatGoogleGenerativeAI(model="gemini-3.5-flash-lite", temperature=0.3)`.
2. **Cell 2 · Template + Memory + Pipeline:** Builds the Sweet Crumbs assistant pipeline and the `ask_bakery()` helper with multi-turn memory.
3. **Customer Checks:** Tries eggless choices, same-day cake notice, local delivery rules, and the 6-cupcake calculation.
4. **Cell 3 · Automated Scoring (`tests.csv`):** Runs `score_prompt_set("tests.csv")` and prints pass/fail per row along with the overall pass rate.
5. **Cell 4 · Agent Preview:** Runs `create_agent(model=chat_model, tools=[], system_prompt=BAKERY_PROMPT)`.
6. **Your 30% (BrightPage Stationery & Office Supplies):**
   - Rewrites `BAKERY_PROMPT` for BrightPage's 10-item catalogue and policies.
   - Scores it against `brightpage_tests.csv` (10 customer questions).
   - Refines the prompt (`V1` → `V2`) and compares pass rates.
   - Moves to `temperature=1.0` and runs the tests twice to judge output stability.
   - Assigns 3 business tasks to `plain code`, `one LLM call`, or `agent`.

---

## 🚀 Running the Notebook

### On Google Colab
1. Open [`DAY3/task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY3/task.ipynb) in Google Colab.
2. Select **🔑 Secrets** in the left sidebar, create **`GOOGLE_API_KEY`** with your key from [Google AI Studio](https://aistudio.google.com/app/apikey), and switch **Notebook access** to **ON**.
3. Execute every cell (`Ctrl + F9`).

### On Your Own Machine
1. Put `GOOGLE_API_KEY=your_gemini_api_key_here` in the root [`.env`](file:///c:/Users/Suhas/AgenticAI/.env) file.
2. Install the packages: `pip install langchain langchain-google-genai python-dotenv`.
3. Launch `DAY3/task.ipynb` and run all cells.
