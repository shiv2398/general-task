# Day 01 Refresh — Core LangGraph (Lessons 1-6)

**Time:** 2 hours
**Goal:** Bring back everything from Lessons 1-6 — fast.
**Rule:** Read, then rewrite the code by hand. No copy-paste.

---

## SECTION 1: What is an Agent? (Lesson 1)

### The One-Line Answer

```
Agent = Brain (LLM) + Tools + Memory + Loop
```

### The Evolution

```
Normal Code  →  Fixed rules, no thinking
     ↓
LLM alone    →  Thinks but cannot DO anything (brain in a jar)
     ↓
Agent        →  Thinks AND acts (brain + hands + memory + persistence)
```

### Why This Matters for Your Project

| Agent Ability | What It Enables |
|---------------|----------------|
| Tools | Post to YouTube, call APIs, write files |
| Memory | Remember what content performed well |
| Loop | Keep running 24/7 without stopping |

### Quick Check — Answer Without Looking

> What's the difference between an LLM and an Agent?

---

## SECTION 2: What is LangGraph? (Lesson 2)

### The Three Building Blocks

```
StateGraph = State + Nodes + Edges
```

| Block | What It Is | Analogy |
|-------|-----------|---------|
| **State** | Shared data/memory everyone reads and writes | Whiteboard |
| **Nodes** | Functions that DO things | Workers |
| **Edges** | Connections between nodes | Roads |

### Minimal Graph Pattern

```python
from langgraph.graph import StateGraph, START, END
from typing_extensions import TypedDict

# 1. Define State
class MyState(TypedDict):
    message: str

# 2. Define Node
def my_node(state: MyState) -> dict:
    return {"message": "Hello from node!"}

# 3. Build Graph
builder = StateGraph(MyState)
builder.add_node("my_node", my_node)
builder.add_edge(START, "my_node")
builder.add_edge("my_node", END)

# 4. Compile and Run
graph = builder.compile()
result = graph.invoke({"message": ""})
```

### Quick Check — Answer Without Looking

> What does `builder.compile()` return and why do we need it?

---

## SECTION 3: Conditional Edges (Lesson 3)

### What They Do

Normal edges: always go from A → B
Conditional edges: decide WHERE to go based on state

```
              ┌──────────┐
              │   Node   │
              └────┬─────┘
                   │
             condition()
                   │
        ┌──────────┴──────────┐
        │                     │
       "yes"                 "no"
        │                     │
        ▼                     ▼
   ┌─────────┐          ┌─────────┐
   │ Node A  │          │ Node B  │
   └─────────┘          └─────────┘
```

### The Pattern

```python
# 1. Routing function — reads state, returns a string
def route(state: MyState) -> str:
    if state["score"] > 50:
        return "pass"
    return "fail"

# 2. Attach to graph
builder.add_conditional_edges(
    "checker",          # from this node
    route,              # call this function
    {
        "pass": "next_node",   # if "pass" → go here
        "fail": END            # if "fail" → go here
    }
)
```

### Quick Check — Answer Without Looking

> What does the routing function return — a node name or a key?

---

## SECTION 4: Adding LLM to Graph (Lesson 4)

### The Pattern

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage
from typing import Annotated
from langgraph.graph.message import add_messages

# State with messages
class AgentState(TypedDict):
    messages: Annotated[list, add_messages]

# LLM setup
llm = ChatAnthropic(model="claude-haiku-4-5-20251001")

# Node that calls LLM
def llm_node(state: AgentState) -> dict:
    response = llm.invoke(state["messages"])
    return {"messages": [response]}

# Build
builder = StateGraph(AgentState)
builder.add_node("llm", llm_node)
builder.add_edge(START, "llm")
builder.add_edge("llm", END)

graph = builder.compile()

# Run
result = graph.invoke({
    "messages": [HumanMessage(content="Hello!")]
})
print(result["messages"][-1].content)
```

### Key Concept: `add_messages`

```python
# WITHOUT add_messages → overwrites every time
messages: list          # old messages gone

# WITH add_messages → appends
messages: Annotated[list, add_messages]   # keeps history
```

### Quick Check — Answer Without Looking

> Why do we use `Annotated[list, add_messages]` instead of just `list`?

---

## SECTION 5: Tools (Lesson 5)

### The Three Steps

```
1. Define  →  @tool decorator on a function
2. Bind    →  llm.bind_tools([tools])
3. Execute →  ToolNode handles it in the graph
```

### Full Pattern

```python
from langchain_core.tools import tool
from langgraph.prebuilt import ToolNode

# Step 1: Define
@tool
def search_web(query: str) -> str:
    """Search the web for information."""
    return f"Results for: {query}"

tools = [search_web]

# Step 2: Bind
llm_with_tools = llm.bind_tools(tools)

# Step 3: Node + routing
def agent(state):
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}

def should_continue(state) -> str:
    last = state["messages"][-1]
    if last.tool_calls:
        return "tools"
    return "end"

# Graph
builder.add_node("agent", agent)
builder.add_node("tools", ToolNode(tools))
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {
    "tools": "tools",
    "end": END
})
builder.add_edge("tools", "agent")  # loop back!
```

### The Tool Call Flow

```
User message
     │
     ▼
   Agent (LLM)
     │
     ├── has tool_calls? → YES → ToolNode executes → back to Agent
     │
     └── has tool_calls? → NO  → END
```

### Quick Check — Answer Without Looking

> When the LLM decides to use a tool, what does it return — text or something else?

---

## SECTION 6: ReAct Pattern (Lesson 6)

### What It Is

ReAct = **Re**ason + **Act**

The agent thinks step by step before acting. Every loop is:

```
THINK → ACT → OBSERVE → THINK → ACT → OBSERVE → ... → DONE
```

### How It Maps to LangGraph

```
THINK   = Agent node (LLM reasons what to do)
ACT     = ToolNode (executes the chosen tool)
OBSERVE = Tool result added to messages (LLM sees it next turn)
```

### The ReAct Graph (same as Lesson 5 — tools IS ReAct)

```python
# This IS the ReAct pattern:
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {
    "tools": "tools",
    "end": END
})
builder.add_edge("tools", "agent")  # observe → think again
```

### In Practice

```
User: "Find the price of Bitcoin and add 10%"

Turn 1 — THINK:  "I need to search for Bitcoin price"
Turn 1 — ACT:    search_web("Bitcoin price today")
Turn 1 — OBSERVE: "Bitcoin is $95,000"

Turn 2 — THINK:  "Now I calculate 95000 * 1.10"
Turn 2 — ACT:    calculate("95000 * 1.10")
Turn 2 — OBSERVE: "104500"

Turn 3 — THINK:  "I have everything, answer the user"
Turn 3 — DONE:   "Bitcoin with 10% added is $104,500"
```

### Quick Check — Answer Without Looking

> What's the difference between ReAct and just calling a tool once?

---

## FULL PATTERN: Lessons 1-6 Combined

This is the complete picture — one agent that uses all 6 concepts:

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage
from langgraph.graph import StateGraph, START, END
from langgraph.prebuilt import ToolNode
from typing_extensions import TypedDict
from typing import Annotated
from langgraph.graph.message import add_messages

# LESSON 1: Agent = Brain + Tools + Memory + Loop
# LESSON 2: State + Nodes + Edges
class AgentState(TypedDict):
    messages: Annotated[list, add_messages]  # LESSON 4: add_messages reducer

# LESSON 5: Define tools
@tool
def calculate(expression: str) -> str:
    """Calculate a math expression."""
    return str(eval(expression))

@tool
def reverse_text(text: str) -> str:
    """Reverse any text string."""
    return text[::-1]

tools = [calculate, reverse_text]

# LESSON 4: LLM in graph
llm = ChatAnthropic(model="claude-haiku-4-5-20251001")
llm_with_tools = llm.bind_tools(tools)  # LESSON 5: bind tools

def agent_node(state: AgentState) -> dict:
    response = llm_with_tools.invoke(state["messages"])
    return {"messages": [response]}

# LESSON 3: Conditional edge routing
def should_continue(state: AgentState) -> str:
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "tools"
    return "end"

# LESSON 2: Build the graph
builder = StateGraph(AgentState)
builder.add_node("agent", agent_node)
builder.add_node("tools", ToolNode(tools))

builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {
    "tools": "tools",
    "end": END
})
builder.add_edge("tools", "agent")  # LESSON 6: ReAct loop

graph = builder.compile()

# Test
result = graph.invoke({
    "messages": [HumanMessage(content="What is 125 * 48?")]
})
print(result["messages"][-1].content)
```

---

## YOUR TASK (30 minutes)

Open `problems/05_problem.md` or `problems/06_react_problem.md` and redo it **from scratch** — no looking at your old solution.

If you get stuck on syntax, look at the code patterns in this file only.

---

## Self-Quiz (End of Day 1)

Come back to Claude and answer these without looking:

1. What are the 4 components of an agent?
2. What are the 3 building blocks of LangGraph?
3. What does `add_messages` do that a plain `list` doesn't?
4. What does `llm.bind_tools()` do?
5. In ReAct, what happens after a tool is executed?
6. Draw the flow of a ReAct agent from start to finish

Score 5+/6 → You're ready for Day 2.
Score below 5 → Tell me which ones you got wrong, we'll fix them.

---

## Key Imports Cheat Sheet

```python
# LangGraph core
from langgraph.graph import StateGraph, START, END
from langgraph.prebuilt import ToolNode

# State
from typing_extensions import TypedDict
from typing import Annotated
from langgraph.graph.message import add_messages

# Messages
from langchain_core.messages import HumanMessage, AIMessage, ToolMessage

# Tools
from langchain_core.tools import tool

# LLMs
from langchain_anthropic import ChatAnthropic
from langchain_openai import ChatOpenAI
```

---

**Read Time:** ~25 minutes
**Hands-on Time:** ~35 minutes (problems)
**Quiz Time:** ~5 minutes
**Total:** ~65 minutes — leaves time for review
