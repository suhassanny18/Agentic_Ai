# Agentic AI Workshop

**Name:** Suhas | **Roll No:** 24B11CS049

Repository holding the daily assignments, step-by-step agent designs, and practical exercises for the Agentic AI course.

---

## Daily Progress Tracker

### [DAY 1] Basics & Your First API Request
- **Folder:** [`DAY1/`](file:///c:/Users/Suhas/AgenticAI/DAY1)
- **Full Walkthrough:** [`DAY1/README.md`](file:///c:/Users/Suhas/AgenticAI/DAY1/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY1/task.ipynb)
- **Business Scenario:** Sweet Crumbs Home Bakery
- **Ideas & Build:**
  - How an LLM works under the hood: next-token prediction, estimating tokens, temperature, context window limits, and statelessness.
  - Sending a first request to Groq through LangChain `ChatGroq` (`openai/gpt-oss-120b`).
  - Adding a safety layer with Meta Llama Prompt Guard (`meta-llama/llama-prompt-guard-2-22m`).
  - A notebook test panel with ready-made prompts.

---

### [DAY 2] Prompts, Memory, and Building an Agent
- **Folder:** [`DAY2/`](file:///c:/Users/Suhas/AgenticAI/DAY2)
- **Full Walkthrough:** [`DAY2/README.md`](file:///c:/Users/Suhas/AgenticAI/DAY2/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY2/task.ipynb)
- **Business Scenario:** BrightPage Stationery & Office Supplies
- **Ideas & Build:**
  - **4-Pillar System Prompt:** Tuning **Role**, **Facts** (catalogue prices, free delivery above ₹500, bulk discounts), **Rules** (fallback for unlisted items: *"I'll check with the store manager..."*), and **Format** (brief, under 60 words).
  - **Few-Shot In-Context Prompting:** A precise customer intent labeler that outputs exactly `order`, `inquiry`, or `complaint`.
  - **Structured JSON Output:** Converting free-form customer chat into JSON order records ready for a database.
  - **Python Basics for Agents:** Inventory dictionaries, type hints, docstrings, and a `@trace_call` logging decorator.
  - **Hand-Built Memory:** A multi-turn chat loop that trims history with a sliding window (`window_turns`) to stay inside the context window.
  - **Error Handling:** Wrapping API calls in `try / except` to handle `RateLimitError` (429) and dropped connections smoothly.
  - **Interactive Colab Dashboard:** An `ipywidgets` panel with live chat bubbles, quick policy shortcuts, an intent labeler, and JSON order extraction.
  - **Student's 10% Verification Suite:** Experiments on temperature ($T=0.2$ vs $T=1.2$), hallucination limits, and memory window size.

---

### [DAY 3] Prompt Templates, Memory, Evaluation & Agent Preview (Gemini API)
- **Folder:** [`DAY3/`](file:///c:/Users/Suhas/AgenticAI/DAY3)
- **Full Walkthrough:** [`DAY3/README.md`](file:///c:/Users/Suhas/AgenticAI/DAY3/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY3/task.ipynb)
- **Business Scenarios:** Sweet Crumbs Home Bakery & BrightPage Stationery & Office Supplies
- **Ideas & Build:**
  - **Gemini API Setup:** Moved from Groq to `ChatGoogleGenerativeAI` (`gemini-3.5-flash-lite`) using `langchain-google-genai`.
  - **LCEL Pipelines & Memory:** `ChatPromptTemplate`, `MessagesPlaceholder("chat_log")`, and `StrOutputParser()`.
  - **Automated Prompt Scoring:** A CSV-powered test harness (`tests.csv`, `brightpage_tests.csv`) that tracks pass rates across prompt revisions.
  - **Temperature & Consistency:** Comparing `temperature=0.3` with two runs at `temperature=1.0`.
  - **LangChain Agent Preview:** `from langchain.agents import create_agent`, plus sorting tasks into `plain code`, `one LLM call`, or `agent`.

---

### [DAY 4] Tools, Structured Records, Sheets & Agent Traces
- **Folder:** [`DAY4/`](file:///c:/Users/Suhas/AgenticAI/DAY4)
- **Full Walkthrough:** [`DAY4/README.md`](file:///c:/Users/Suhas/AgenticAI/DAY4/README.md)
- **Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY4/task.ipynb)
- **Business Scenarios:** Sweet Crumbs Home Bakery & BrightPage Stationery & Office Supplies
- **Ideas & Build:**
  - **Tool-Calling Agents:** `@tool` functions (`fetch_price`, `check_open`, `record_order`, plus BrightPage's `fetch_stationery_price`, `lookup_hours_and_fee`, `record_stationery_order`) connected to `create_agent` with `ChatGroq` (`openai/gpt-oss-20b`).
  - **Pydantic Validation & `with_structured_output`:** Enforced the `CakeOrder` and `StationeryRequest` schemas and tried structured extraction on 5 untidy BrightPage customer messages.
  - **Sheet Connection:** Linked Google Sheets through `gspread` in Colab, with a local CSV-based `LocalSheetMirror` fallback (`sweet_crumbs_orders.csv`, `brightpage_orders.csv`).
  - **Customer Corner-Case Tests:** Confirmed that `"donut"` (not on the menu), a missing pickup date, and `0 cupcakes` never produce invalid sheet rows, then appended them to [`DAY3/tests.csv`](file:///c:/Users/Suhas/AgenticAI/DAY3/tests.csv) (13/13 passing).
  - **Trace Reading & Break-It Test:** Counted model turns versus tool calls via `pretty_print()`, and showed how renaming `fetch_price` to `tool_one` (`"does stuff"`) breaks tool choice before putting it back.

---

## Setup & API Keys

- **Day 1, Day 2 & Day 4** rely on a **Groq API Key** (`GROQ_API_KEY`).
- **Day 3** relies on a **Google Gemini API Key** (`GOOGLE_API_KEY` from [Google AI Studio](https://aistudio.google.com/app/apikey)).
- **Google Colab:** Put `GROQ_API_KEY` / `GOOGLE_API_KEY` into Colab Secrets (the 🔑 key icon in the left sidebar) and switch **"Notebook access"** to **ON**.
- **Running Locally:** Keep all keys in one root `.env` file (found automatically by every day's notebook through `python-dotenv`). Copy `.env.example` to `.env` and fill in your keys.
