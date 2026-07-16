# AI, Agentic AI & MCP — QA/SDET Interview Guide

Source: *QA & SDET Practice Problems* (ShapeMyInterview) — the "AI Testing" problem set.
This guide answers **all 116 questions** from that set, grouped by topic (rather than the site's flat list) so concepts build on each other logically. Each answer includes a plain-language explanation plus a concrete example so it's understandable without prior AI background.

**Difficulty legend used on the source site:** Easy → Medium → Hard → Expert (roughly maps to: definitions → applied testing → strategy/design → enterprise architecture).

## Table of Contents

1. [AI, ML & LLM Fundamentals](#1-ai-ml--llm-fundamentals)
2. [Generative AI, Prompts & Prompt Engineering](#2-generative-ai-prompts--prompt-engineering)
3. [Model Context Protocol (MCP) Fundamentals](#3-model-context-protocol-mcp-fundamentals)
4. [Agentic AI Fundamentals](#4-agentic-ai-fundamentals)
5. [Building, Exposing & Securing MCP Servers](#5-building-exposing--securing-mcp-servers)
6. [MCP for Test Automation (API, DB, Logs)](#6-mcp-for-test-automation-api-db-logs)
7. [Playwright MCP & Natural-Language Browser Automation](#7-playwright-mcp--natural-language-browser-automation)
8. [Testing AI Chatbots & LLM-Backed Applications](#8-testing-ai-chatbots--llm-backed-applications)
9. [RAG (Retrieval-Augmented Generation) Testing](#9-rag-retrieval-augmented-generation-testing)
10. [Testing AI Agent Core Capabilities (Intent, Tool Selection, Reasoning)](#10-testing-ai-agent-core-capabilities-intent-tool-selection-reasoning)
11. [Testing Agent Memory & Context](#11-testing-agent-memory--context)
12. [Multi-Agent Systems & Complex Workflow Testing](#12-multi-agent-systems--complex-workflow-testing)
13. [Security Testing for AI & Agentic Systems](#13-security-testing-for-ai--agentic-systems)
14. [Non-Determinism, Streaming & Regression Testing](#14-non-determinism-streaming--regression-testing)
15. [Quality Metrics, Logging & Observability](#15-quality-metrics-logging--observability)
16. [Automation Frameworks & Enterprise QA Strategy](#16-automation-frameworks--enterprise-qa-strategy)

---

## 1. AI, ML & LLM Fundamentals

### 1.1 What is Artificial Intelligence (AI), and how does it differ from traditional software systems?

**Answer:** AI is software that performs tasks which normally require human intelligence — understanding language, recognizing patterns, making decisions under uncertainty — by learning from data rather than following hand-written rules for every case.

Traditional software is **deterministic and rule-based**: a developer writes explicit `if/else` logic, and the same input always produces the same output. AI systems (especially ML-based ones) are **probabilistic and data-driven**: they learn a model from training data and produce the *statistically most likely* output, which can vary with context.

**Example:**
- Traditional: `if (age >= 18) return "eligible";` — a fixed rule.
- AI: A model trained on thousands of loan applications predicts eligibility as "82% likely approved" based on patterns it learned — no one wrote that exact rule.

**Why it matters for QA:** you can't just assert `actual == expected` for AI outputs; you need tolerance bands, similarity scoring, and statistical evaluation instead of exact-match assertions.

---

### 1.2 What is the difference between AI, Machine Learning, Deep Learning, and LLMs?

**Answer:** These are nested subsets, each narrower than the last:

| Layer | Definition | Example |
|---|---|---|
| **AI** | Any system that mimics human intelligence (broadest term) | Rule-based chess engine, spam filter, chatbot |
| **Machine Learning (ML)** | AI that learns patterns from data instead of hard-coded rules | A model predicting house prices from historical sales data |
| **Deep Learning (DL)** | ML using multi-layered neural networks to learn complex patterns | Image recognition (CNNs), speech recognition |
| **LLM (Large Language Model)** | A deep learning model (transformer architecture) trained on massive text corpora to understand and generate human language | GPT-4, Claude, Gemini |

**Analogy:** AI is "vehicles," ML is "cars," DL is "electric cars," and LLMs are "a specific electric car model built for long-distance highway driving (language tasks)."

**Why it matters for QA:** the testing approach differs — a classic ML model (e.g., fraud scoring) is tested with precision/recall/confusion matrices; an LLM is tested with relevance, factuality, and safety evaluations because its output space (free text) is far larger.

---

### 1.3 What is a Large Language Model (LLM)?

**Answer:** An LLM is a deep neural network (usually a **transformer**) trained on vast amounts of text to predict the next word/token in a sequence. Through this simple training objective at massive scale, it learns grammar, facts, reasoning patterns, and coding ability. At inference time, you give it a prompt and it generates text one token at a time, each token conditioned on everything before it.

**Example:** Given the prompt *"The capital of France is"*, the LLM calculates probabilities over its entire vocabulary and picks the highest-probability next token, `"Paris"`, then continues generating from there.

**Key properties a tester must know:**
- **Context window** — the max tokens (input + output) it can process at once (e.g., 200K tokens for Claude).
- **Temperature** — controls randomness (0 = deterministic-ish, 1+ = more creative/varied).
- **Stateless by default** — each API call has no memory of previous calls unless you resend the conversation history.

---

### 1.4 What is Generative AI, and how is it different from predictive AI?

**Answer:**
- **Predictive AI** analyzes existing data to forecast a label or number — output is a classification or a value (e.g., "this transaction is 92% likely fraud").
- **Generative AI** creates *new* content — text, images, code, audio — that didn't exist before, by learning the underlying patterns/distribution of its training data.

**Example:**
- Predictive: A model outputs `spam` or `not spam` for an email.
- Generative: A model *writes* a reply email, a product description, or a snippet of Selenium code from a plain-English instruction.

**Why it matters for QA:** predictive AI has a finite output space you can enumerate and test with a confusion matrix; generative AI has a virtually infinite output space (any string of text), so testing shifts to **semantic/quality evaluation** (does this response meet criteria X, Y, Z?) instead of exact matching.

---

### 1.5 What are some commonly used LLMs in the industry today?

**Answer:** Commonly referenced LLM families as of 2026 include:

| Provider | Model family |
|---|---|
| Anthropic | Claude (Opus, Sonnet, Haiku, Fable) |
| OpenAI | GPT-4 / GPT-4o / o-series |
| Google | Gemini |
| Meta | Llama (open-weight) |
| Mistral AI | Mistral / Mixtral (open-weight) |
| Cohere | Command |
| xAI | Grok |

**Why it matters for QA:** different models have different context windows, latency, cost per token, and failure modes (hallucination rates, refusal behavior). When designing test strategy for a GenAI feature, you should test against the *specific* model(s) the product actually uses in production — behavior is not portable across model versions or vendors.

---

### 1.6 What do you understand by hallucinations in LLMs?

**Answer:** A hallucination is when an LLM generates text that is **fluent and confident but factually incorrect or fabricated** — e.g., citing a research paper that doesn't exist, inventing an API method that was never defined, or stating an incorrect date. It happens because LLMs generate the *statistically most plausible* next token, not a verified fact — they have no built-in mechanism to check truth against reality unless grounded (e.g., via RAG or tool calls).

**Example:** Asking an LLM "What method does the `PaymentGateway` class expose to refund a transaction?" when no such class exists in the codebase — the model may still confidently invent `refundTransaction()` because that *sounds* like a plausible method name.

**How QA tests for it:**
- Build a "known-false-premise" test set (questions about things that don't exist) and check the model refuses or flags uncertainty instead of fabricating.
- Cross-check factual claims against a trusted source (RAG documents, a knowledge base, or a search API) — this is called **fact-grounding verification**.
- Track a "hallucination rate" metric across regression runs.

---

## 2. Generative AI, Prompts & Prompt Engineering

### 2.1 What is a prompt in the context of Generative AI?

**Answer:** A prompt is the input text (instructions, question, context, examples) you send to a generative model to steer what it produces. It's the only "control surface" you have over a model's behavior at inference time — there's no separate configuration UI; everything is expressed in natural language (plus a few numeric parameters like temperature).

**Example:**
```
System: You are a QA assistant. Only answer questions about software testing.
User: Write 3 boundary-value test cases for an age field that accepts 18-65.
```
The system prompt sets the persona/constraints; the user prompt gives the specific task.

**Why it matters for QA:** prompts are effectively "test inputs" for the AI feature. Testing a GenAI application means systematically varying prompts (edge cases, adversarial phrasing, ambiguous requests) the same way you'd vary parameters in traditional input testing.

---

### 2.2 What is prompt engineering?

**Answer:** Prompt engineering is the practice of crafting and iterating on prompts to reliably get the output quality/format/behavior you want from an LLM, without changing the model itself. It includes techniques like:

- **Zero-shot** — just ask directly.
- **Few-shot** — give 2-3 examples of desired input/output pairs in the prompt.
- **Chain-of-thought** — ask the model to "think step by step" to improve reasoning accuracy.
- **Role/system prompting** — set persona and constraints ("You are a senior SDET...").
- **Output formatting constraints** — "Respond only in valid JSON matching this schema: ..."

**Example (few-shot for test-case generation):**
```
Example 1:
Field: Email → Test: "test@" (invalid, missing domain)
Example 2:
Field: Password → Test: "" (invalid, empty)

Now generate 3 similar tests for field: "Phone Number"
```

**Why it matters for QA:** as a tester, you often *are* the prompt engineer for internal AI tooling (e.g., an AI test-case generator), and you also need to test whether an application's prompts are robust — a poorly engineered system prompt is a common root cause of inconsistent AI behavior in production.

---

## 3. Model Context Protocol (MCP) Fundamentals

### 3.1 What is MCP (Model Context Protocol), and what problem does it solve?

**Answer:** MCP is an **open standard** (introduced by Anthropic) that defines a common protocol for connecting LLMs/AI applications to external data sources and tools — databases, APIs, file systems, browsers, SaaS apps — in a consistent way.

**The problem it solves:** before MCP, every AI application that wanted to use, say, a GitHub integration or a database connector had to build a **custom, one-off integration**. This is the classic "N×M integration problem" — N AI apps × M tools = N×M custom connectors. MCP standardizes the interface (like USB-C standardized device charging/data cables), so any MCP-compatible AI client can talk to any MCP-compatible server without bespoke glue code.

**Example:** Without MCP, connecting Claude Desktop to your company's Postgres database and to Slack would require two separate custom plugins. With MCP, both the Postgres and Slack teams publish an MCP server following the same spec, and any MCP client (Claude Desktop, Cursor, a custom agent) can use both immediately.

---

### 3.2 How is MCP different from traditional API integrations between an LLM and external tools?

**Answer:**

| Aspect | Traditional API Integration | MCP |
|---|---|---|
| Discovery | Developer hard-codes which endpoints exist and how to call them | Client dynamically **discovers** available tools/resources at runtime via `list_tools`, `list_resources` |
| Reusability | Custom code per LLM app × per tool (N×M problem) | One MCP server works with *any* MCP client |
| Schema | Ad-hoc, defined however the developer wants | Standardized JSON schema for tool definitions, inputs, outputs |
| Context sharing | You manually stuff data into the prompt | Server exposes "resources" the model can pull into context on demand |
| Invocation | Regular function/HTTP call orchestrated by your app code | The **LLM itself decides** which tool to call and with what arguments, based on the user's natural-language request |

**Example:** Traditionally, your app code decides "call `getWeather(city)` because the user typed the word 'weather'" using string matching. With MCP, you just expose a `getWeather` tool with a schema; the LLM reads the user's message ("what's it like outside in Boston right now?"), reasons that this maps to the `getWeather` tool, and calls it with `{"city": "Boston"}` — no manual intent-routing code needed.

---

### 3.3 What are the main components of an MCP architecture (MCP Client, MCP Server, Resources, Tools, Prompts)?

**Answer:**

- **MCP Host/Client** — the AI application the user interacts with (e.g., Claude Desktop, Cursor, VS Code, or a custom agent). It embeds an LLM and talks to one or more MCP servers.
- **MCP Server** — a lightweight process that exposes capabilities to the client over the protocol (via stdio or HTTP/SSE transport). It doesn't run the LLM itself — it just serves data/actions.
- **Tools** — functions the LLM can *invoke* to take action (e.g., `createUser`, `runQuery`, `sendEmail`). Each tool has a name, description, and a JSON-schema of expected arguments — this is how the model knows when/how to call it.
- **Resources** — read-only data the client can pull into context (e.g., a file's contents, a database schema, a log file) — think of these as "GET"-style data the model can reference.
- **Prompts** — reusable, parameterized prompt templates the server exposes, so common workflows (e.g., "summarize this ticket") are consistent across clients.

**Example architecture:**
```
User → Claude Desktop (MCP Client) → MCP Server "jira-server"
                                        ├── Tool: createTicket(title, description)
                                        ├── Resource: jira://project/QA-123 (ticket details)
                                        └── Prompt: "triage-bug" template
```

---

### 3.4 What is an MCP Server?

**Answer:** An MCP server is a standalone process (can be written in any language — Python, TypeScript/Node, Java, etc.) that implements the MCP spec and exposes a defined set of **tools**, **resources**, and **prompts** over a transport channel (typically stdio for local servers, or HTTP+SSE/streamable-HTTP for remote ones). It acts as a bridge between the LLM and a specific system — e.g., a "Postgres MCP server" exposes safe, well-defined ways to query a database; a "Playwright MCP server" exposes browser actions.

**Example (conceptual Node.js MCP server registering one tool):**
```js
server.registerTool("getUserById", {
  description: "Fetch a user record by ID",
  inputSchema: { id: "string" }
}, async ({ id }) => {
  const user = await db.query("SELECT * FROM users WHERE id = ?", [id]);
  return { content: [{ type: "text", text: JSON.stringify(user) }] };
});
```
Any MCP client can now discover `getUserById` and let the LLM call it when a user asks "look up user 4521."

---

### 3.5 What is an MCP Client (e.g. Claude Desktop, Cursor, VS Code, AI Agents)?

**Answer:** The MCP client is the application that hosts the LLM conversation and connects out to one or more MCP servers. It's responsible for:
1. Discovering what tools/resources/prompts each connected server offers.
2. Passing that catalog to the LLM as part of its context, so the model knows what's available.
3. When the LLM decides to call a tool, routing that call to the correct server and returning the result back into the conversation.

**Examples of MCP clients:** Claude Desktop, Cursor IDE, VS Code (via extensions), and custom-built AI agents/frameworks that embed an MCP client library.

**Analogy:** the MCP client is like a web browser, and MCP servers are like websites — the browser doesn't know in advance what any given website contains; it renders whatever the site (server) exposes, following a shared protocol (HTTP/HTML ≈ MCP/JSON-RPC).

---

### 3.6 What advantages does MCP provide over traditional automation frameworks?

**Answer:**

| Traditional automation (e.g., raw Selenium/RestAssured script) | MCP-based automation |
|---|---|
| Test steps are hard-coded (`click(loginButton)`, `fill(username, "x")`) | Test steps can be **natural-language instructions** ("log in as a standard user and verify the dashboard loads") that the LLM translates into actions dynamically |
| Brittle to UI/locator changes | Can be more resilient — the model can re-interpret "click login" even if the DOM structure shifts (self-healing potential) |
| One integration per tool | A single MCP server (e.g., Playwright MCP, DB MCP) is reusable across any MCP-compatible client, including non-test tooling |
| No built-in reasoning | The LLM can combine multiple tools intelligently (e.g., decide to query the DB to verify a UI result) without you writing that orchestration logic explicitly |

**Caveat a good QA candidate should mention:** these advantages come with trade-offs — non-determinism, higher latency, and harder debugging (see Section 7's discussion of Playwright MCP limitations). MCP complements, but doesn't yet fully replace, traditional deterministic automation for regression suites that need to be 100% stable and fast in CI.

---

## 4. Agentic AI Fundamentals

### 4.1 What is an AI Agent, and how is it different from a traditional chatbot?
*(Asked at Easy/Medium/Hard difficulty in the source set — phrased as: "In the Agentic AI context, what is an AI Agent..."; "What is an AI Agent, and how is it different from a traditional chatbot?"; and "...(plans, reasons, uses tools, executes actions)?")*

**Answer:** A traditional chatbot takes a message and returns a text reply — a single input→output turn with no ability to act on the world. An **AI Agent** is an LLM wrapped in a loop that can **perceive → reason/plan → act using tools → observe the result → repeat**, autonomously, until it achieves a goal.

**The agent loop (ReAct-style pattern):**
```
1. Perceive:  Read the user's goal + current state
2. Reason:    "To answer this, I need the user's order history"
3. Act:       Call tool getOrderHistory(userId)
4. Observe:   Receive the tool's result
5. Reason:    "Now I have the data, I can draft the refund"
6. Act:       Call tool issueRefund(orderId, amount)
7. Respond:   Tell the user the refund was processed
```

**Example contrast:**
- **Chatbot:** User: "What's your refund policy?" → Bot replies with static/generated text. It cannot actually process a refund.
- **Agent:** User: "Refund my last order, it arrived broken." → Agent looks up the order (tool call), checks the return policy (resource lookup), decides it qualifies, calls `issueRefund()`, and confirms — multiple autonomous steps toward a goal, not just one reply.

**Key differentiators to state in an interview:** *planning*, *tool use*, *multi-step execution*, *memory across steps*, and *autonomy* (the agent decides *what* to do next, not just *what to say*).

---

### 4.2 How does an AI Agent differ from a Retrieval-Augmented Generation (RAG) application?

**Answer:** RAG and Agents solve different problems and are often combined:

| | RAG application | AI Agent |
|---|---|---|
| Goal | Ground LLM answers in *your* documents to reduce hallucination | Autonomously complete multi-step tasks |
| Flow | Fixed pipeline: retrieve relevant docs → stuff into prompt → generate answer | Dynamic loop: reason → choose a tool → act → re-reason (no fixed pipeline) |
| Action-taking | No — it only retrieves and answers, it doesn't *do* anything | Yes — it can call APIs, write to a database, send an email |
| Example | "What does our refund policy say about damaged goods?" → retrieves the policy PDF section → answers from it | "Refund this damaged order" → looks up policy (could use RAG internally), decides eligibility, and actually executes the refund |

**In short:** RAG is about *better answers*; an Agent is about *taking action*. A sophisticated agent often *uses* RAG as one of its tools/resources when it needs to look something up.

---

### 4.3 What are the key components of an Agentic AI system?

**Answer:**

1. **LLM (the "brain")** — does the reasoning/planning.
2. **Planner/Orchestrator** — breaks a goal into steps (can be the LLM itself via chain-of-thought, or an explicit planning module).
3. **Tools** — functions the agent can call (APIs, DB queries, browser actions, MCP tools).
4. **Memory** — short-term (current conversation) and long-term (persisted facts/preferences across sessions).
5. **Retrieval/Knowledge base** — for grounding answers in real data (often via RAG).
6. **Guardrails/Policy layer** — validates actions before execution (e.g., "don't allow `deleteUser` without confirmation").
7. **Execution/Feedback loop** — observes the result of each action and decides the next step.

**Example:** A customer-support agent = LLM (Claude) + tools (CRM API, email sender) + memory (past ticket history) + retrieval (knowledge-base articles) + guardrails (can't issue refunds over $500 without human approval).

---

### 4.4 What is Retrieval-Augmented Generation (RAG), and why is it used?

**Answer:** RAG is a technique where, before generating an answer, the system **retrieves relevant documents/chunks** from an external knowledge base (via semantic search) and inserts them into the LLM's prompt as context. The LLM then answers *using that retrieved content*, rather than relying solely on what it memorized during training.

**Why it's used:**
- Reduces hallucination — answers are grounded in real, current documents.
- Lets the model answer about private/proprietary data it was never trained on (e.g., your internal wiki).
- Cheaper and faster than retraining/fine-tuning the model every time your data changes — you just update the document index.

**Example flow:**
```
User: "What's our company's PTO carryover policy?"
 → Retriever searches the HR-policy vector index → finds the "PTO Policy v3" chunk
 → Prompt = [retrieved chunk] + [user question]
 → LLM answers strictly from the retrieved chunk, citing "PTO Policy v3"
```

---

### 4.5 What role do vector databases play in AI applications?

**Answer:** A vector database stores **embeddings** — numeric representations of text (or images) that capture semantic meaning — and supports fast **similarity search** (find the N chunks most semantically similar to a query). This is the retrieval engine behind RAG.

**How it works:**
1. Documents are split into chunks and converted to embedding vectors (via an embedding model).
2. Vectors are stored in the vector DB (e.g., Pinecone, Weaviate, pgvector, Chroma).
3. At query time, the user's question is also embedded, and the DB returns the chunks whose vectors are "closest" (e.g., by cosine similarity) — these are semantically related even if they don't share exact keywords.

**Example:** A query "How do I get my money back for a damaged item?" can retrieve a document chunk titled "Refund Eligibility for Defective Products" even though it shares almost no exact words — because their *meanings* are close in vector space. Traditional keyword search (`LIKE '%money back%'`) would likely miss it.

**Why QA cares:** testing RAG means testing the *retrieval* step (are the right chunks coming back?) separately from the *generation* step (did the LLM use them correctly?) — see Section 9.

---

## 5. Building, Exposing & Securing MCP Servers

### 5.1 How would you create your own MCP Server (define tools, resources, prompts, expose capabilities)?

**Answer:** Steps to build an MCP server:

1. **Pick an SDK** — official SDKs exist for TypeScript/Node, Python, Java, etc.
2. **Define tools** — functions with a name, a natural-language description (critical: this is what the LLM reads to decide *when* to call it), and a JSON-schema for inputs.
3. **Define resources** — read-only data sources exposed by URI (e.g., `db://schema/users`).
4. **Define prompts** — reusable templates for common tasks.
5. **Choose a transport** — `stdio` for a local server the client launches as a subprocess, or HTTP/SSE for a remote server.
6. **Implement the handlers** and wire them to your real system (DB driver, REST client, browser driver, etc.).
7. **Test it** with an MCP client (e.g., the MCP Inspector CLI) before wiring it into a real agent.

**Example (Python, using the official MCP SDK, conceptual):**
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("qa-tools")

@mcp.tool()
def run_sql(query: str) -> str:
    """Execute a read-only SQL query against the QA database."""
    return str(db.execute(query))

mcp.run(transport="stdio")
```

---

### 5.2 How would you build an MCP Server for API Testing (e.g. createUser / deleteUser / getUser tools)?

**Answer:** Wrap your existing API test client (e.g., RestAssured/HTTP client) as MCP tools, one per operation, so an LLM/agent can call your API test actions through natural language.

**Example tool definitions:**
```json
{
  "name": "createUser",
  "description": "Creates a user via POST /api/users and returns the created user ID",
  "inputSchema": { "name": "string", "email": "string", "role": "string" }
},
{
  "name": "getUser",
  "description": "Fetches a user by ID via GET /api/users/{id}",
  "inputSchema": { "id": "string" }
},
{
  "name": "deleteUser",
  "description": "Deletes a user by ID via DELETE /api/users/{id}",
  "inputSchema": { "id": "string" }
}
```
Each tool's handler calls the actual API, checks the status code, and returns a structured result (status, response body, latency) so the LLM/agent can reason about pass/fail. A tester (or an agent) could then say: *"Create a user, verify it exists, then delete it and confirm it's gone"* — the LLM sequences the three tool calls and reports the outcome, effectively an English-language test script.

---

### 5.3 How would you build an MCP Server for Database Testing (e.g. executeQuery / compareRecords tools)?

**Answer:** Expose safe, scoped database operations as tools, plus the schema as a resource:

```json
{
  "name": "executeQuery",
  "description": "Runs a read-only SQL SELECT against the QA database",
  "inputSchema": { "sql": "string" }
},
{
  "name": "compareRecords",
  "description": "Compares a record from the source DB against the target DB by primary key",
  "inputSchema": { "table": "string", "id": "string" }
}
```
**Guardrails to build in (important for an interview answer):**
- Only allow `SELECT` statements (reject `INSERT/UPDATE/DELETE/DROP` at the handler level, not just by asking the LLM nicely).
- Enforce row limits and query timeouts.
- Point at a QA/staging DB, never production, with least-privilege credentials.

**Use case:** an agent testing "checkout flow" can call `executeQuery` to verify the order row was created in the `orders` table, then `compareRecords` to confirm the UI's displayed total matches the DB's stored total — bridging UI and DB validation in one automated flow.

---

### 5.4 How would you create an MCP Server that can execute Selenium or Playwright tests?

**Answer:** Wrap your existing automation framework's driver actions as MCP tools — `navigate`, `click`, `type`, `assertText`, `screenshot` — each backed by real Selenium/Playwright calls.

```json
{ "name": "click", "description": "Clicks an element identified by a CSS/text description", "inputSchema": { "selector": "string" } },
{ "name": "assertText", "description": "Asserts visible text on the page contains the given string", "inputSchema": { "expected": "string" } }
```
The handler for `click` runs `driver.findElement(By.cssSelector(selector)).click()` (Selenium) or `await page.click(selector)` (Playwright) under the hood. This is exactly how **Playwright MCP** itself is built (see Section 7) — it's Playwright, wrapped as MCP tools, so an LLM can drive a real browser from natural-language instructions instead of hard-coded script steps.

---

### 5.5 How would you expose your Selenium framework as an MCP Server?

**Answer:** Same pattern as 5.4, applied specifically to an existing Selenium framework:
1. Keep your existing Page Object Model / driver setup untouched.
2. Add a thin MCP server layer on top that maps each supported action (`login`, `search`, `addToCart`, `checkout`) to a tool that internally calls your existing Page Object methods.
3. Expose page state as a resource (e.g., current URL, page title, last screenshot) so the LLM has context to reason about what happened.
4. Register the server with an MCP client and let the LLM orchestrate calls to your existing, already-validated Selenium methods.

**Why this is valuable:** you don't rewrite your automation — you make your *existing, battle-tested* framework consumable by an AI agent, which can now compose your reliable low-level actions into flexible, natural-language-driven test flows ("run through the checkout flow with an expired coupon code").

---

### 5.6 How would you expose a Postman Collection as MCP tools?

**Answer:** A Postman Collection is already structured (each request has a name, method, URL, headers, body) — you can programmatically iterate through the collection JSON export and auto-generate one MCP tool per request.

```
For each request in collection.json:
  tool.name = request.name (sanitized)
  tool.description = request.description (or auto-generated from method+URL)
  tool.inputSchema = derived from {{variables}} used in the request
  tool.handler = executes the request via Postman's Collection Runner SDK (newman) or a raw HTTP client, substituting inputSchema values for {{variables}}
```
**Example:** A Postman request named "Get Order By ID" with URL `{{baseUrl}}/orders/{{orderId}}` becomes:
```json
{ "name": "getOrderById", "inputSchema": { "orderId": "string" } }
```
This lets an LLM say "get order 4521 and tell me its status" and have it correctly map to the right Postman request with the right parameter — turning your whole API test collection into an agent-usable toolset with no manual re-coding of each endpoint.

---

### 5.7 How would you expose SQL queries as MCP resources?

**Answer:** Resources are for **read-only, referenceable data** — so pre-defined, parameterizable SQL queries (schema views, common lookups) are exposed by URI rather than as callable "actions."

```
Resource URI: db://schema/orders          → returns the orders table's column definitions
Resource URI: db://query/daily-order-count → returns today's order count (a saved query result)
```
Handler:
```python
@mcp.resource("db://schema/{table}")
def get_schema(table: str) -> str:
    return db.execute(f"SELECT column_name, data_type FROM information_schema.columns WHERE table_name = '{table}'")
```
**Distinction from tools:** a *tool* like `executeQuery` is something the LLM actively *calls* with new arguments to take an action; a *resource* is more like a **file the model can read for context** — e.g., exposing the DB schema as a resource means the LLM always has accurate column names/types available when it later constructs a query via the `executeQuery` tool, reducing hallucinated column names.

---

### 5.8 How would you secure an MCP Server (auth, permissions, audit, rate limits)?

**Answer:** MCP servers can execute real actions (delete data, send emails), so they need production-grade security controls, not just "the LLM will behave":

- **Authentication** — require API keys/OAuth tokens for remote MCP servers (stdio/local servers inherit OS-level user permissions).
- **Authorization/permissions** — scope each tool to least privilege (e.g., a "read-only" MCP server for reporting shouldn't even expose a `deleteRecord` tool); use role-based access if multiple users/agents share a server.
- **Input validation** — never trust the LLM's tool arguments blindly; validate/sanitize them server-side (e.g., reject SQL that isn't a `SELECT`, even if the LLM was "asked nicely" to only send SELECTs) — this defends against prompt-injection-driven misuse (see Section 13).
- **Audit logging** — log every tool call: who/which agent invoked it, arguments, result, timestamp — essential for after-the-fact investigation of any unwanted action.
- **Rate limiting / quotas** — cap calls per minute/user to prevent runaway agent loops from hammering downstream systems or racking up cost.
- **Confirmation for destructive actions** — require human-in-the-loop approval for high-risk tools (e.g., `deleteUser`, `issueRefund` above a threshold).

**Example:** a `deleteUser` tool handler should independently re-check "does the caller's token have `admin` role?" server-side — it must never rely on the LLM having decided that on its own.

---

### 5.9 What testing challenges would you consider while building an MCP Server (authentication, permissions, timeouts, error handling, observability)?

**Answer:** Building an MCP server is a software-engineering task, so it needs its own QA strategy independent of "is the AI smart":

| Challenge | What to test |
|---|---|
| **Authentication** | Invalid/expired tokens are rejected; valid tokens work; no auth bypass via malformed requests |
| **Permissions** | User/agent with role A cannot invoke tools scoped to role B; least-privilege is actually enforced, not just documented |
| **Timeouts** | Slow downstream calls (e.g., a hung DB query) don't hang the whole server; the client receives a clean timeout error instead of an indefinite wait |
| **Error handling** | Malformed tool arguments (wrong type, missing required field, out-of-range values) return structured errors, not stack traces or silent failures |
| **Concurrency** | Multiple simultaneous tool calls from one or more agents don't corrupt shared state (e.g., two agents both calling `createUser` at once) |
| **Observability** | Every call is logged with enough detail (tool name, args, latency, result) to debug a bad agent decision after the fact |
| **Schema correctness** | The tool's declared JSON-schema actually matches what the handler accepts — mismatches cause confusing LLM-side failures |

**Example test case:** call `getUser` with `{"id": 12345}` (a number) when the schema expects a string — assert the server returns a clear validation error rather than crashing or executing an unintended query.

---

## 6. MCP for Test Automation (API, DB, Logs)

### 6.1 How can MCP be used in Test Automation (browser, API, database, log analysis, test data generation)?

**Answer:** MCP turns each automation domain into an agent-callable tool, letting a single LLM-driven agent orchestrate across all of them in one natural-language-driven test flow instead of you writing glue code between separate scripts:

| Domain | MCP server exposes | Example agent instruction |
|---|---|---|
| Browser | `navigate`, `click`, `assertText` (Playwright MCP) | "Log in and verify the dashboard shows the user's name" |
| API | `createUser`, `getOrder`, `deleteOrder` | "Create an order and confirm the confirmation email tool was triggered" |
| Database | `executeQuery`, `compareRecords` | "Check that the order row exists with status = 'shipped'" |
| Logs | `searchLogs(keyword, timeRange)` | "Find any ERROR-level logs in the last 5 minutes for service X" |
| Test data | `generateTestUser(role)`, `seedOrder(state)` | "Create a test user with an expired subscription" |

**End-to-end example:** "Create a new order via the API, verify it appears correctly in the UI, confirm the DB row matches, and check there are no error logs" — a single agent call chains the API, browser, DB, and log-search tools, something that traditionally required a hand-written integration test script.

---

### 6.2 How would you use MCP to automate API Testing?

**Answer:** Register each API operation as an MCP tool (as in 5.2), then let an agent execute test scenarios expressed in plain language, or use the MCP tools as callable steps from your existing test framework's step definitions.

**Concrete example flow:**
```
Agent instruction: "Verify that creating a user with a duplicate email returns a 409 conflict"
 → Agent calls createUser({email: "existing@test.com", ...})
 → Observes response: { status: 409, body: {...} }
 → Agent asserts status == 409 and reports pass/fail with reasoning
```
**Why this helps QA:** exploratory API testing (edge cases a human tester dreams up on the fly — "what if I send a negative price?") can be executed immediately by describing the scenario, without writing a new test method each time. For regression suites you still want deterministic, coded assertions — MCP-driven agents are best for exploratory/ad-hoc coverage and rapid scenario execution, not for replacing your stable CI regression pack.

---

### 6.3 How would you use MCP for Database Testing (execute SQL, compare records, validate API vs DB)?

**Answer:** Using the `executeQuery` and `compareRecords` tools from 5.3:

1. **Direct validation:** "Run a query to confirm the `orders` table has exactly one row for order ID 4521 with status 'PAID'."
2. **Cross-layer validation (API vs DB):** "Call `getOrder(4521)` via the API, then query the DB directly for the same order, and confirm the total amount matches in both."
3. **Data integrity checks:** "Check that no `orders` row has a `NULL` customer_id" — a broader data-quality sweep expressed as one instruction.

**Example test:**
```
Step 1: apiResult = getOrder("4521")           // via API tool
Step 2: dbResult  = executeQuery("SELECT * FROM orders WHERE id=4521")  // via DB tool
Step 3: assert apiResult.total == dbResult.total
```
This closes a common test gap — verifying that what the API *returns* actually matches what's *persisted*, which catches bugs like a caching layer serving stale data.

---

### 6.4 How would MCP help in Root Cause Analysis of failed test cases?

**Answer:** When a test fails, root-causing it traditionally means a human manually checking logs, DB state, and UI screenshots across several tools. An MCP-based agent can be given access to all of those as tools/resources and asked to investigate autonomously.

**Example:**
```
Prompt to agent: "Test 'checkout_with_coupon' failed with assertion error
'expected total=90, got total=100'. Investigate the root cause."

Agent's autonomous steps:
 1. Calls searchLogs("checkout") around the test's timestamp
 2. Finds a log line: "Coupon SAVE10 not applied — expired 2026-07-01"
 3. Calls executeQuery("SELECT * FROM coupons WHERE code='SAVE10'")
 4. Confirms expiry date in DB matches the log
 5. Reports: "Root cause: test data used an expired coupon (SAVE10 expired 2026-07-01).
    Fix: refresh the test coupon's expiry date in test data setup."
```
This doesn't replace engineering judgment, but it dramatically speeds up the "gather evidence across systems" phase of debugging, especially for flaky/intermittent failures where the human would otherwise need to reproduce the issue manually.

---
