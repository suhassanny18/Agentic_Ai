# 🤖 Agentic AI Workshop

A practical learning repository focused on understanding and developing Agentic AI systems through daily exercises, progressive implementations, and hands-on experimentation.

---

## 📅 Daily Task Tracker

### 🔹 [DAY 1] LLM Fundamentals & First API Integration

- **📂 Directory:** [`DAY1/`](file:///c:/Users/ramuv/AgenticAI/DAY1)
- **📖 Detailed Guide:** [`DAY1/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY1/README.md)
- **📓 Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY1/task.ipynb)
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🧠 Studied the fundamental working principles of LLMs, including next-token prediction, token estimation, temperature, context window limitations, and statelessness.
- 🔌 Established the first Groq API connection using LangChain's `ChatGroq` with `openai/gpt-oss-120b`.
- 🛡️ Integrated Meta Llama Prompt Guard (`meta-llama/llama-prompt-guard-2-22m`) for input safety validation.
- 💻 Developed an interactive notebook interface with predefined prompts for testing model responses.

---

### 🔹 [DAY 2] Prompt Engineering, Memory & AI Agent Development

- **📂 Directory:** [`DAY2/`](file:///c:/Users/ramuv/AgenticAI/DAY2)
- **📖 Detailed Guide:** [`DAY2/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY2/README.md)
- **📓 Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY2/task.ipynb)
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 📝 Designed a four-pillar system prompt consisting of **Role, Facts, Rules, and Format** to establish the agent's identity, business knowledge, operational boundaries, and response structure.
- 🎯 Applied Few-Shot Prompting to develop a customer intent classifier that returns exact categories: `order`, `inquiry`, and `complaint`.
- 📦 Implemented structured JSON extraction to transform customer messages into database-ready order information.
- 🐍 Practiced Python concepts essential for agent development, including dictionaries, type hints, docstrings, and `@log_call` decorators.
- 🧠 Built a basic conversation memory system using a stateful chat loop and sliding-window history management (`MAX_TURNS`).
- ⚠️ Added exception handling for API rate limits (`429`), connection failures, and unexpected runtime errors.
- 📊 Created an interactive Google Colab dashboard featuring chat interfaces, policy testing, intent classification, and JSON extraction.
- 🧪 Conducted experiments comparing temperature values (`T=0.2` vs `T=1.2`), identifying hallucination boundaries, and examining memory limitations.

---

### 🔹 [DAY 3] Prompt Templates, Memory Management, Evaluation & Agent Introduction

- **📂 Directory:** [`DAY3/`](file:///c:/Users/ramuv/AgenticAI/DAY3)
- **📖 Detailed Guide:** [`DAY3/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY3/README.md)
- **📓 Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY3/task.ipynb)
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🔌 Integrated Google's Gemini API using LangChain's `ChatGoogleGenerativeAI` and `langchain-google-genai`.
- 🔄 Migrated the previous Groq-based implementation to Gemini (`gemini-3.5-flash-lite`).
- 🧩 Developed reusable prompt pipelines using `ChatPromptTemplate`, `MessagesPlaceholder("history")`, and `StrOutputParser()`.
- 📋 Created an automated prompt evaluation framework using CSV-based test datasets to measure response accuracy.
- 🌡️ Examined response consistency by comparing different temperature configurations (`0.3` and `1.0`).
- 🤖 Explored LangChain agent creation using `create_agent` and learned to differentiate between traditional programming, individual LLM calls, and agent-driven execution.

---

### 🔹 [DAY 4] Tool Calling, Structured Data, Google Sheets & Agent Monitoring

- **📂 Directory:** [`DAY4/`](file:///c:/Users/ramuv/AgenticAI/DAY4)
- **📖 Detailed Guide:** [`DAY4/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY4/README.md)
- **📓 Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY4/task.ipynb)
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🛠️ Created a tool-enabled AI agent using LangChain's `@tool` decorator.
- 🏷️ Implemented business functions for product pricing, store availability, delivery fee calculation, and order registration.
- 🔗 Connected the tools to an agent powered by `ChatGroq` (`openai/gpt-oss-20b`).
- 📐 Introduced Pydantic validation and `with_structured_output` to enforce the `StationeryOrder` data schema.
- 📊 Connected Google Sheets using `gspread` to maintain customer order records.
- 💾 Developed a CSV-backed `LocalWorksheet` implementation for local testing without requiring Google Sheets.
- 🧪 Tested exceptional customer requests, including unavailable products, missing delivery dates, and zero-quantity orders.
- 🚫 Implemented validation checks to prevent incomplete or invalid order records from being written to the spreadsheet.
- ✅ Expanded the evaluation dataset and achieved 13/13 successful test cases.
- 🔍 Examined agent execution traces using `pretty_print()` to understand model calls and tool execution sequences.
- 🧰 Experimented with tool naming and descriptions to understand their influence on the agent's tool-selection accuracy.

---

### 🔹 [DAY 5] Conversation Memory, RAG & Knowledge Retrieval

- **📂 Directory:** [`DAY5/`](file:///c:/Users/ramuv/AgenticAI/DAY5)
- **📖 Detailed Guide:** [`DAY5/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY5/README.md)
- **📓 Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY5/task.ipynb)
- **🏢 Domain:** BrightPage Stationery & Office Supplies + PDF-based RAG Lab

**🎯 Concepts & Implementation:**
- 🧠 Implemented thread-specific conversation memory using `InMemorySaver` and `thread_id`.
- 👥 Demonstrated isolated customer conversations using separate identifiers for different users.
- 📚 Developed a Retrieval-Augmented Generation (RAG) pipeline using ChromaDB and the `all-MiniLM-L6-v2` embedding model.
- 🗂️ Converted 16 BrightPage business policies and FAQs into searchable knowledge entries.
- 🔎 Integrated document retrieval into the AI agent through a custom `search_brightpage_faq` tool.
- 🔗 Combined knowledge retrieval with existing pricing, order-processing, and business tools.
- 📈 Evaluated the complete agent using 18 test scenarios and achieved **17/18 successful results (94%)**.
- 📄 Built an additional PDF-based RAG experiment using *The Whispering Umbrella*.
- ✂️ Practiced document extraction, text chunking, embedding generation, and vector database indexing.
- 🎯 Verified context-based question answering and tested the system's ability to reject questions unsupported by the available document.

---

### 🔹 [DAY 6] AI Workflows, Planning & LangGraph Implementation

- **📂 Directory:** [`DAY6/`](file:///c:/Users/ramuv/AgenticAI/DAY6)
- **📖 Detailed Guide:** [`DAY6/README.md`](file:///c:/Users/ramuv/AgenticAI/DAY6/README.md)
- **📓 Notebook:** [`task.ipynb`](file:///c:/Users/ramuv/AgenticAI/DAY6/task.ipynb)
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🔀 Transformed a traditional Python-based intent router into a LangGraph `StateGraph` workflow.
- 🏗️ Defined structured intent classification using `Intent` and established shared workflow data using `BrightPageState` (`TypedDict`).
- ⚙️ Created dedicated processing nodes for classification, agent interaction, FAQ responses, order handling, and general queries.
- 🔗 Configured conditional transitions using `add_conditional_edges` to control workflow execution.
- 🗺️ Generated Mermaid diagrams to visualize the workflow architecture.
- 🤖 Separated FAQ and order-processing agents to maintain independent responsibilities and tool permissions.
- 📡 Tested real-time workflow updates using `graph.stream(..., stream_mode="updates")`.
- 🌐 Validated eight customer interactions, including ambiguous queries, Telugu-English mixed messages, and general greetings.
- 🔄 Extended the workflow with an additional complaint-handling branch and a post-order review stage.
- 🚨 Introduced automated review conditions for bulk orders based on quantity (`qty >= 10`), discount, or total order value.
- 🖼️ Generated workflow diagrams to represent the extended execution architecture.

---

## 🔑 Setup & API Configuration

### 🔐 Required API Credentials

| Workshop Day | API Provider | Environment Variable |
|---|---|---|
| DAY 1 | Groq API | `GROQ_API_KEY` |
| DAY 2 | Groq API | `GROQ_API_KEY` |
| DAY 3 | Google Gemini API | `GOOGLE_API_KEY` |
| DAY 4 | Groq API | `GROQ_API_KEY` |
| DAY 5 | Groq API | `GROQ_API_KEY` |
| DAY 6 | Groq API | `GROQ_API_KEY` |

### ☁️ Google Colab Configuration

1. Open the **Secrets** panel from the left sidebar.
2. Add the required `GROQ_API_KEY` and/or `GOOGLE_API_KEY`.
3. Enable **Notebook access** for the configured credentials.
4. Access the keys securely from the notebook during execution.

### 💻 Local Environment Configuration

1. Locate the `.env.example` file in the repository root.
2. Create a `.env` file using it as the reference.
3. Insert the required API credentials into the environment file.
4. Use `python-dotenv` to load environment variables across the individual workshop directories.

⚠️ **Security Reminder:** Never expose API credentials in source code or upload your `.env` file to a public GitHub repository.

---

### 🔹 [DAY 7] Human-in-the-Loop, Task Hand-offs & Owner Approval

- **📂 Directory:** `DAY7/`
- **📖 Detailed Guide:** `DAY7/README.md`
- **📓 Notebook:** `task.ipynb`
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🤝 Explored Human-in-the-Loop (HITL) systems, where AI agents transfer important decisions to human users.
- 🔄 Implemented task hand-off mechanisms to pause agent execution and request human intervention when required.
- 👨‍💼 Introduced owner approval workflows for sensitive business operations and high-value orders.
- ⏸️ Studied how agent execution can be interrupted until the required approval is received.
- ✅ Implemented approval and rejection handling to determine whether an operation should proceed.
- 🛡️ Established human supervision to prevent unauthorized or unintended business actions.
- 🔍 Examined the interaction between autonomous agent execution and human decision-making.

---

### 🔹 [DAY 8] Multi-Agent Systems & Supervisor-Based Architecture

- **📂 Directory:** `DAY8/`
- **📖 Detailed Guide:** `DAY8/README.md`
- **📓 Notebook:** `task.ipynb`
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🤖 Explored multi-agent architectures where multiple specialized AI agents collaborate to complete complex tasks.
- 👨‍💼 Introduced the supervisor pattern to coordinate and manage multiple agents.
- 🧠 Designed specialized agents with separate responsibilities and capabilities.
- 🔀 Implemented task delegation, allowing the supervisor to assign work to the appropriate agent.
- 🔗 Studied communication and information sharing between different agents.
- 📋 Explored how the supervisor monitors agent responses and determines the next execution step.
- ⚙️ Examined coordinated decision-making and workflow execution in an AI workforce.
- 🎯 Understood how complex business operations can be divided into smaller tasks handled by specialized agents.

---

### 🔹 [DAY 9] External Integrations: Telegram, Google Sheets & Gmail

- **📂 Directory:** `DAY9/`
- **📖 Detailed Guide:** `DAY9/README.md`
- **📓 Notebook:** `task.ipynb`
- **🏢 Domain:** BrightPage Stationery & Office Supplies

**🎯 Concepts & Implementation:**
- 🔌 Explored connecting AI agents with external applications and third-party services.
- 💬 Introduced Telegram integration to enable users to interact with AI agents through a messaging interface.
- 📊 Connected Google Sheets to store, retrieve, and manage structured business information.
- 📧 Explored Gmail integration for handling email-related operations through AI agents.
- 🛠️ Studied how external services can be exposed as tools that agents can invoke when required.
- 🔄 Examined information exchange between the AI agent and connected applications.
- 🤖 Explored end-to-end automation by combining conversational AI with messaging, spreadsheet management, and email services.
- 🎯 Understood how AI agents can move beyond answering questions and perform actions across multiple external platforms.

---
