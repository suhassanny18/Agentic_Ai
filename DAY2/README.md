# 📚 Day 2: Prompts, Memory & Building an AI Agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Suhas/agenticAI/blob/main/DAY2/task.ipynb)

A complete walkthrough of the ideas, setup, and code behind **Day 2** of the Agentic AI Workshop.

---

## 🎯 Assignment Summary
Create a full chat-based AI agent for **BrightPage Stationery & Office Supplies** from the ground up, with in-context few-shot intent labeling, structured JSON order extraction, sliding-window conversation memory, production-grade error handling, and an interactive Colab dashboard.

- **Main Notebook:** [`task.ipynb`](file:///c:/Users/Suhas/AgenticAI/DAY2/task.ipynb)
- **Business Scenario:** BrightPage Stationery & Office Supplies
- **Model Involved:** `openai/gpt-oss-120b` through the Groq API

---

## 🧠 Core Engineering Ideas

### 1. The 4-Pillar System Prompt
Each production-ready agent prompt rests on four tuned pillars:
- **ROLE:** Who the agent is and where its scope ends (*"You are BrightPage Assistant, helping customers with school and office stationery..."*).
- **FACTS:** Verified stock, pricing, delivery terms, and discounts:
  - Ballpoint Pen: ₹10 | Gel Pen: ₹25
  - A4 Ruled Notebook (200 pgs): ₹80 | Unruled Notebook (200 pgs): ₹75
  - Spiral Sketchbook (A4): ₹150 | Sticky Notes (3x3 inch, 100 sheets): ₹40
  - Free delivery above ₹500 (regular delivery takes 2-3 business days).
  - Bulk discount: 10% off when buying 10 or more notebooks.
- **RULES:** Operating guardrails:
  - Do not promise same-day delivery.
  - When an item is missing from FACTS (e.g., scientific calculators), answer: *"I will check with the store manager and update you."*
- **FORMAT:** Short, courteous, under 60 words, in English or Telugu.

### 2. In-Context Learning (Few-Shot Prompting)
Instead of trusting the model's instinct, the prompt includes labelled input-output samples so the model sorts messages into exactly three classes:
- `order`: The customer wants to buy something.
- `inquiry`: The customer asks about prices, availability, or policy.
- `complaint`: The customer reports a problem, damage, or lateness.

### 3. Structured Output Extraction (JSON)
Agents have to feed downstream APIs and databases. The model is told to turn natural-language customer orders into strict JSON schemas:
```json
{
  "items": [
    {"name": "A4 Ruled Notebook", "quantity": 5},
    {"name": "Gel Pen", "quantity": 10}
  ],
  "delivery_address": "Main Road, Kakinada",
  "contact_number": "9876543210"
}
```

### 4. Hand-Built Conversation Memory (Sliding Window)
Since LLMs are stateless, the calling code has to keep the message log:
- Every user turn adds `{"role": "user", "content": ...}`.
- Every assistant answer adds `{"role": "assistant", "content": ...}`.
- **Sliding-Window Trimming (`window_turns`):** As the conversation lengthens, the oldest turns are cut so the context window is not exceeded and token costs stay down.

### 5. Production-Grade Error Handling
Dropped connections and API rate limits (HTTP 429) can break long-running agent flows. API requests sit inside sturdy `try / except` blocks that catch `groq.RateLimitError` and reply with friendly recovery messages.

---

## 🏗️ Notebook Code Walkthrough

### Section 1: Setup & Environment
Installs `groq`, `python-dotenv`, and `ipywidgets`, then performs layered API key lookup.

### Section 2: 4-Pillar System Prompt & Basic Chat Loop
Defines the BrightPage stationery prompt and a simple `ask_stationery(question)` function.

### Section 3: Few-Shot Customer Intent Labeler
Implements `detect_intent(user_message)`, which returns exact labels:
```text
Customer: "I want to buy 10 gel pens and 2 spiral sketchbooks" -> [order]
Customer: "Do you have sticky notes in stock?"               -> [inquiry]
Customer: "I received a torn sketchbook in my delivery"        -> [complaint]
```

### Section 4: Structured JSON Order Parser
Implements `parse_order_to_json(order_text)` with JSON validation, producing records that are ready to insert into a database.

### Section 5: Python Basics for Agents
- An inventory dictionary with item lookup and a price calculator.
- Python type hints (`str`, `dict`, `list`) and docstrings.
- A custom `@trace_call` logging decorator that records call arguments and how long each call took.

### Section 6: Stateful Agent with Sliding-Window Memory
Implements a `BrightPageAgent` class that keeps state:
- `memory`: A list of message dictionaries.
- `window_turns`: The maximum number of turns kept (sliding window).
- `send(user_input)`: The multi-turn chat method.
- `clear_memory()`: Wipes the session context.

### Section 7: Interactive Colab Dashboard
A rich `ipywidgets` dashboard that offers:
- A chat bubble feed showing the multi-turn conversation.
- Policy-check shortcuts (bulk discount test, unlisted item test).
- A widget that runs intent labeling.
- A widget that performs structured JSON order extraction.

### Section 8: Student's 10% Verification Suite
Three thorough experiments:
1. **Temperature Comparison ($T=0.2$ vs $T=1.2$):** Shows that a low temperature keeps answers factual and compliant, while a high one yields inventive marketing taglines.
2. **Hallucination Limit Test:** Asks about an unlisted item (*"Do you sell scientific calculators?"*) to check the model follows the rule: *"I will check with the store manager..."*.
3. **Memory Window Test:** Gives a customer name in Turn 1, asks unrelated questions afterwards, and checks whether the agent remembers or forgets depending on the `window_turns` limit.

---

## 🚀 Running the Notebook

### On Google Colab
1. Press the **Open In Colab** badge above.
2. Save your `GROQ_API_KEY` under Colab **Secrets** with **Notebook access** switched **ON**.
3. Execute every cell (`Ctrl + F9`).

### On Your Own Machine
1. Make sure the root `.env` file has your `GROQ_API_KEY`.
2. Launch `DAY2/task.ipynb` in VS Code or JupyterLab.
3. Run all cells from first to last.
