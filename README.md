# HITL — Human-in-the-Loop Stock Purchasing bot

A comparison of two LangGraph-powered stock trading chatbots:

* **`chatbot_with_hitl.py`** — requires human approval before executing any stock purchase (`purchase_stock` tool).
* **`chatbot_without_hitl.py`** — executes purchases automatically without human intervention.

Both bots can fetch real-time stock prices (via Alpha Vantage) and simulate stock purchases. The project demonstrates how to add a Human-in-the-Loop (HITL) gate to an agentic workflow using LangGraph's `interrupt()` / `Command(resume=...)`.

---

## Project Structure

```
HITL/
├── README.md
├── requirements.txt
├── .env                    # NVIDIA_API_KEY (do not share)
├── chatbot_with_hitl.py    # Human approval required before buying
├── chatbot_without_hitl.py # Automatic execution, no human gate
├── hitl.ipynb              # Jupyter notebook walkthrough
└── hitl_env/               # Python virtual environment
```

---

## Features

| Feature | With HITL | Without HITL |
|---------|-----------|--------------|
| Fetch stock prices | ✅ | ✅ |
| Simulate stock purchases | ✅ | ✅ |
| Human approval before purchase | ✅ | ❌ |
| LangGraph state persistence (MemorySaver) | ✅ | ✅ |
| Resume after human decision (`Command`) | ✅ | ❌ |

---

## Prerequisites

* Python 3.9+
* A `.env` file containing your NVIDIA API key:

```bash
NVIDIA_API_KEY=your-nvidia-api-key-here
```

> ⚠️ Never commit or share your `.env` file — it contains your API key.

---

## Installation

1. **Clone or open** this project folder.
2. **Create and activate a virtual environment** (optional but recommended):

   ```bash
   python -m venv hitl_env
   .\hitl_env\Scripts\activate      # Windows
   # source hitl_env/bin/activate   # macOS / Linux
   ```

3. **Install dependencies**:

   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

### With Human-in-the-Loop (recommended)

```bash
python chatbot_with_hitl.py
```

Example session:

```text
You: What is the price of AAPL?
Bot: The current price of AAPL is ...

You: Buy 10 shares of TSLA
HITL: Approve buying 10 shares of TSLA? (yes/no)
Your decision: yes
Bot: Purchase order placed for 10 shares of TSLA.

You: Buy 5 shares of NVDA
HITL: Approve buying 5 shares of NVDA? (yes/no)
Your decision: no
Bot: Purchase of 5 shares of NVDA was declined by human.

You: exit
Goodbye!
```

When you answer `yes`, the purchase is confirmed. Anything else cancels the order.

### Without Human-in-the-Loop

```bash
python chatbot_without_hitl.py
```

Purchases are executed immediately without asking for confirmation.

---

## How It Works

Both bots are built with **LangGraph** state machines:

1. **`chat_node`** — calls the NVIDIA Nemotron LLM, which can either reply directly or request a tool call.
2. **`tools`** — a `ToolNode` that executes tools (`get_stock_price`, `purchase_stock`).
3. **`tools_condition`** — routes from `chat_node` to `tools` when a tool call is requested, otherwise ends.
4. **`MemorySaver`** — checkpointer that persists conversation state per `thread_id`.

### HITL difference

In `chatbot_with_hitl.py`, the `purchase_stock` tool calls LangGraph's `interrupt()`:

```python
decision = interrupt(f"Approve buying {quantity} shares of {symbol}? (yes/no)")
```

This pauses the graph and returns control to the CLI. The user types `yes` or `no`, and the graph resumes with:

```python
result = chatbot.invoke(
    Command(resume=decision),
    config={"configurable": {"thread_id": thread_id}},
)
```

In `chatbot_without_hitl.py`, `purchase_stock` simply returns a success message immediately — no interruption, no human gate.

---

## Requirements

See [`requirements.txt`](requirements.txt):

* `langchain`
* `langgraph`
* `langchain-nvidia-ai-endpoints`
* `python-dotenv`
* `aiosqlite`
* `ipykernel`

---

## License

This is a learning/demonstration project. The stock purchase is simulated — no real brokerage API or money is involved.

---

## Notes

* `chatbot_with_hitl.py` and `chatbot_without_hitl.py` both import as `backend.py` at the top (legacy comment), but they are standalone scripts.
* The Alpha Vantage API key is embedded in the source for demo purposes. In production, move it to `.env` as well.
* Conversation memory is in-memory only (`MemorySaver`); it resets when the script restarts.