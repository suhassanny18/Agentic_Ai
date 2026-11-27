# 🧁 Day 1: Inside Large Language Models & Making Your First API Request

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Suhas/agenticAI/blob/main/DAY1/task.ipynb)

A complete walkthrough of the ideas, setup, and code behind **Day 1** of the Agentic AI Workshop.

---

## 🎯 Assignment Summary
Create your first customer-facing AI helper for **Sweet Crumbs Home Bakery** using the Groq API, LangChain's `ChatGroq` wrapper, and Meta's Llama Prompt Guard.

- **Main Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY1/task.ipynb)
- **Business Scenario:** Sweet Crumbs Home Bakery
- **Models Involved:**
  - `openai/gpt-oss-120b` (chat completions & the bakery helper)
  - `meta-llama/llama-prompt-guard-2-22m` (safety classifier for prompt injection & jailbreak attempts)

---

## 🧠 Core Concepts

### 1. What an LLM Actually Does
An LLM is not a database, a search engine, or a thinking mind; it is an **autoregressive next-token predictor** running in a loop. Given the tokens that came before, it computes a probability distribution over its vocabulary and picks the next token from it.

### 2. Tokens: The Basic Building Block
- **Analogy:** The Lego pieces of language.
- $1 \text{ token} \approx 0.75 \text{ words}$ (roughly $4$ characters of English text).
- The token count drives:
  1. Billing (input tokens + output tokens).
  2. Response time (each extra output token needs another sequential forward pass).
  3. How much of the context window is used up.

### 3. Temperature: The Creativity Knob
- **Low Temperature ($T \approx 0.0 - 0.2$):** A sharply peaked distribution. The model reliably chooses the highest-ranked tokens. Best for prices, stock levels, policy answers, and other factual questions.
- **High Temperature ($T \approx 0.8 - 1.2$):** A flatter distribution. The model is willing to sample less likely tokens, which suits creative writing, marketing ideas, and slogan generation.

### 4. Statelessness (The Model Remembers Nothing)
Each API request to an LLM stands entirely on its own. The model keeps no state between calls. To hold a multi-turn conversation, your code must send the full conversation history again on every turn.

### 5. Context Window: The Size of the Desk
The hard cap on how many tokens an LLM can handle in one call (user input + system prompt + generated output). When the input is larger than the window, tokens have to be cut off or condensed.

### 6. Hallucinations & The 4-Pillar Prompt
LLMs can produce fluent text that is simply wrong. To keep answers grounded, we design a **4-Pillar System Prompt**:
1. **ROLE:** The identity and persona (e.g., the Sweet Crumbs assistant).
2. **FACTS:** Verified reference details (prices, 24-hour advance notice, eggless cakes).
3. **RULES:** Clear policy limits (never commit to a delivery time; defer to the owner).
4. **FORMAT:** Constraints on length and language (under 50 words, courteous, English/Telugu).

---

## 🏗️ Notebook Code Walkthrough

### Cell 1: Environment & Package Setup
Installs the needed libraries quietly, without pip version warnings:
```python
!pip install -q --disable-pip-version-check langchain_groq groq python-dotenv ipywidgets
```

### Cell 2: Library Imports
Brings in `ChatGroq` from LangChain along with the official `Groq` client:
```python
from langchain_groq import ChatGroq
from groq import Groq
```

### Cell 3: Layered API Key Lookup
Reliable credential loading that works both locally and in the cloud:
1. `os.environ.get("GROQ_API_KEY")`
2. A root-level `.env` file located through `find_dotenv()` and relative path checks.
3. Google Colab Secrets through `google.colab.userdata.get("GROQ_API_KEY")`.
4. A hidden-input prompt via `getpass.getpass(...)` as a last resort, so the notebook never fails with an unhandled error.

### Cell 5 & 6: 4-Pillar System Prompt & LangChain Call
```python
SYSTEM = """ROLE:   You are the assistant for Sweet Crumbs Home Bakery.
FACTS:  We bake to order. Orders need 24 hours' notice. All cakes have eggless versions.
        Plum cake Rs 500. Chocolate cake Rs 650. Cupcake Rs 80.
RULES:  Never promise a delivery time. If the answer isn't in FACTS, say "I'll check with the owner."
FORMAT: Under 50 words, friendly, English or Telugu matching the customer."""

def ask(question):
    return llm.invoke([("system", SYSTEM), ("human", question)]).content
```

### Cell 7: Sanity-Check Tests
- **Test 1:** Confirms the advance-notice policy (`"Can I get my order tomorrow?"`).
- **Test 2:** Confirms how a same-day eggless cake request is handled (`"Can I get an eggless cake today evening?"`).

### Cell 8: Native Groq API Call with Token Report
Uses the Groq SDK directly and prints how many tokens were consumed:
```text
📊 Token Usage:
  Prompt Tokens:     186
  Completion Tokens: 161
  Total Tokens:      347
```

### Cell 9: Meta Llama Prompt Guard
Flags hostile inputs and prompt-injection attempts (`meta-llama/llama-prompt-guard-2-22m`):
- Score $\ge 0.5$: Unsafe / likely injection.
- Score $< 0.5$: Safe customer message.

### Cell 11: Interactive Control Panel
An `ipywidgets` interface that offers:
- A selector to switch between **Bakery LLM** and **Prompt Guard**.
- A free-text box for any customer message.
- Ready-made test buttons:
  - *Sample 1:* Eggless cake notice
  - *Sample 2:* Cake price enquiry
  - *Sample 3:* Prompt injection attack test

---

## 🚀 Running the Notebook

### On Google Colab
1. Press the **Open In Colab** badge above.
2. In Colab, open the **🔑 Secrets** tab in the left sidebar.
3. Create a secret called `GROQ_API_KEY`, paste in your Groq API key, and switch **Notebook access** to **ON**.
4. Execute every cell (`Ctrl + F9` or `Runtime -> Run all`).

### On Your Own Machine
1. Clone the repository:
   ```bash
   git clone https://github.com/Suhas/24B11CS049_DriveReady_OPC_2026.git
   cd agenticAI
   ```
2. Duplicate `.env.example` as `.env` and fill in your `GROQ_API_KEY`:
   ```bash
   cp .env.example .env
   ```
3. Launch `DAY1/task.ipynb` in VS Code or JupyterLab and run all the cells.
