# 🛠️ Day 4: Tools, Structured Records, Sheets & Agent Traces

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Suhas/24B11CS049_DriveReady_OPC_2026/blob/main/DAY4/task.ipynb)

A complete walkthrough of the ideas, setup, and tested code behind **Day 4** of the Agentic AI Workshop.

---

## 🎯 Assignment Summary
Move from tool-free pipelines to **tool-calling agents** with LangChain `create_agent`, `@tool` decorators, Pydantic schemas (`CakeOrder`, `StationeryRequest`), `with_structured_output`, and lasting order records through Google Sheets (`gspread` in Colab) or a local CSV-based `LocalSheetMirror`.

- **Main Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY4/task.ipynb)
- **Business Scenarios:**
  - **Sweet Crumbs Home Bakery** (core workshop task + customer corner-case tests + `tool_one` break-it experiment)
  - **BrightPage Stationery & Office Supplies** (Your 30%: 2 `@tool`s, `StationeryRequest` structured extraction, sheet & `record_stationery_order`)
- **Regression Test Suite:** [`../DAY3/tests.csv`](file:///c:/Users/Suhas/AgenticAI/DAY3/tests.csv) (grown from 10 to 13 rows)
- **Local Sheet Files:** [`sweet_crumbs_orders.csv`](file:///c:/Users/Suhas/AgenticAI/DAY4/sweet_crumbs_orders.csv), [`brightpage_orders.csv`](file:///c:/Users/Suhas/AgenticAI/DAY4/brightpage_orders.csv)
- **Model Involved:** `openai/gpt-oss-20b` through Groq (`ChatGroq`, `temperature=0.2`)

---

## 🧠 Core Engineering Ideas

### 1. `@tool` Functions & Why Docstrings Act as the Model's API Docs
- Tools present Python functions to the LLM with typed parameters (`item: str`, `qty: int = 1`) and clear Google-style docstrings.
- **Break-It Experiment (`tool_one` / `"does stuff"`):** After renaming `fetch_price` to `tool_one` with the docstring `"does stuff"`, the model made **0 tool calls** (`[]`) for `"How much are 3 plum cakes?"` and requested order details rather than giving a price. Bringing back the descriptive name `fetch_price` and a clear docstring right away restored tool choice (`['fetch_price']` -> `3 x plum cake = Rs 1500`).

### 2. Pydantic Schemas & `with_structured_output`
- **Sweet Crumbs (`CakeOrder`):** Checks `name`, `item` (`Literal["plum cake", "chocolate cake", "cupcake"]`), `qty >= 1`, `date`, and `eggless`.
- **BrightPage (`StationeryRequest`):** Checks `customer_name`, `item` (10-item `Literal`), `qty >= 1`, `delivery_type` (`"home_delivery"` | `"store_pickup"`), `delivery_date`, and optional `notes`.
- Ran `chat_model.with_structured_output(StationeryRequest)` on **5 untidy WhatsApp-style customer messages** (slang, typos, abbreviations, pickup vs delivery, and notes) — all 5 were parsed into valid `StationeryRequest` objects.

### 3. Reading Agent Traces with `pretty_print()`
For `"Are you open on Sunday? How much are 2 chocolate cakes?"`:
- **Model turns (`AIMessage`):** `3`
- **Tool calls requested:** `2` (`['check_open', 'fetch_price']`)
- **Tool outputs (`ToolMessage`):** `2`

Order of events:
1. `HumanMessage` -> `AIMessage` calls `check_open(day="sunday")` -> `ToolMessage` returns `"Open 10 am to 6 pm on sunday."`
2. `AIMessage` calls `fetch_price(item="chocolate cake", qty=2)` -> `ToolMessage` returns `"2 x chocolate cake = Rs 1300"`
3. The last `AIMessage` merges both tool outputs into a short customer answer.

### 4. Customer Corner-Case Testing & Sheet Integrity
Tried three tricky or incomplete customer requests on Sweet Crumbs:
1. **Item not on the menu (`"donut"`):** `"Can I order 2 donuts for tomorrow?"` -> Says donuts are not on the menu and lists what is available.
2. **No pickup date:** `"Hi, I'm Sita. Please book 2 plum cakes."` -> Asks for the pickup date (and eggless choice) without calling `record_order`.
3. **Invalid quantity (`0 cupcakes`):** `"Hi, I'm Kiran. Please order 0 cupcakes for 25 Dec."` -> States that the minimum quantity is 1 and asks how many cupcakes are wanted.

- **Sheet integrity confirmed:** Before and after all 3 corner-case tests, the sheet held only the 1 valid order (`Ravi`, `chocolate cake`, `2`, `24 Dec`, `yes`, `1300`).
- **Day 3 `tests.csv` run:** Appended these 3 cases as rows 11–13 in [`DAY3/tests.csv`](file:///c:/Users/Suhas/AgenticAI/DAY3/tests.csv); the Day 4 Sweet Crumbs agent scored **13/13 (100%)**.

---

## 🏗️ Notebook Code Walkthrough

1. **Section 1 · Setup & Sheet Connection:** Reads `GROQ_API_KEY` from `.env` (local), Colab Secrets, or `getpass`, defines `invoke_with_backoff` for temporary errors, and supplies `open_orders_sheet()` that uses `gspread` in Google Colab or `LocalSheetMirror` on a local machine.
2. **Section 2 · Sweet Crumbs Bakery Agent:** Defines `CakeOrder`, the `@tool`s (`fetch_price`, `check_open`, `record_order`), and `create_agent`, checking the multi-turn chat and Ravi's booked order in the sheet.
3. **Section 3 · Read the Trace:** Prints the entire `pretty_print()` trace and counts `AIMessage` model turns (`3`) against `ToolMessage`/tool calls (`2`).
4. **Section 4 · Test It Like a Customer:** Runs the `"donut"`, missing-date, and `0 cupcakes` checks, asserts that no faulty rows reached the sheet, and evaluates all 13 rows of [`DAY3/tests.csv`](file:///c:/Users/Suhas/AgenticAI/DAY3/tests.csv) (**13/13 passed**).
5. **Section 5 · Your 30% (BrightPage Stationery & Office Supplies):**
   - Turns 2 Day-2 business functions into `@tool`s: `fetch_stationery_price` (10% bulk discount when `qty >= 10` or subtotal `> Rs 1000`) and `lookup_hours_and_fee` (opening hours + free delivery above `Rs 500`, otherwise `Rs 40`).
   - Tries `StationeryRequest` with `with_structured_output` on 5 untidy messages.
   - Sets up the **BrightPage Stationery Orders** sheet, builds `record_stationery_order`, tests confirmed/unlisted/missing-date requests, and checks that only Ananya's valid order (`12` spiral notebooks, `Rs 102` discount, `Rs 0` delivery, `Rs 918` total) was recorded.
6. **Section 6 · Break It & Restore It:** Shows `tool_one` (`"does stuff"`) failing to trigger tool calls (`[]`), then brings back `fetch_price` and confirms the tool gets called (`['fetch_price']`).

---

## 🚀 Running the Notebook

### On Google Colab
1. Open [`DAY4/task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY4/task.ipynb) using the **Open In Colab** badge above.
2. Save **`GROQ_API_KEY`** under Colab **🔑 Secrets** and switch **Notebook access** to **ON**.
3. Execute all cells (`Ctrl + F9`) and finish the Google OAuth prompt when `auth.authenticate_user()` runs, so the Google Sheets can be created or opened.

### On Your Own Machine
1. Confirm `GROQ_API_KEY` exists in the root [`.env`](file:///c:/Users/Suhas/AgenticAI/.env) file.
2. Install the packages: `pip install langchain langchain-groq gspread pydantic python-dotenv`.
3. Launch `DAY4/task.ipynb` and run all cells — orders get saved locally to [`sweet_crumbs_orders.csv`](file:///c:/Users/Suhas/AgenticAI/DAY4/sweet_crumbs_orders.csv) and [`brightpage_orders.csv`](file:///c:/Users/Suhas/AgenticAI/DAY4/brightpage_orders.csv).
