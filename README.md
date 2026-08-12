# LangGraph Persistence Demo (Joke Generator)

A hands-on demo of LangGraph's persistence layer — checkpointing, time travel, and state updates — using a simple pizza joke-generation graph.

## Overview
This project shows how LangGraph saves, inspects, replays, and edits graph execution state using a checkpointer. Every node execution is saved as a snapshot, enabling debugging and branching instead of a plain one-shot run.

## Tech Stack
- LangGraph — graph orchestration + persistence (StateGraph, InMemorySaver)
- LangChain Core — LLM interface
- Groq (via langchain-groq) — free LLM inference
-=

## Installation
pip install langgraph langchain-core langchain-groq python-dotenv

## Setup
GROQ_API_KEY = "your_key_here"
(get a free key from console.groq.com/keys)

## How It Works
A simple 2-node graph runs: generate_joke -> generate_explanation
It is compiled with an InMemorySaver checkpointer, so every node's output is automatically saved as a snapshot under a thread_id.

workflow = graph.compile(checkpointer=checkpointer)
config1 = {"configurable": {"thread_id": "1"}}
workflow.invoke({'topic': 'pizza'}, config=config1)

## Threads and Isolation
Different thread_ids create fully independent, isolated runs. For example thread_id "1" for pizza and thread_id "2" for pasta never mix histories.

## Time Travel
Every past checkpoint (with its own checkpoint_id) can be retrieved using get_state_history(). You can also resume execution from any past checkpoint instead of the latest one.

workflow.get_state({"configurable": {"thread_id": "1", "checkpoint_id": "..."}})
workflow.invoke(None, {"configurable": {"thread_id": "1", "checkpoint_id": "..."}})

## Updating State
Past state can be manually edited (not just viewed), creating a new checkpoint branch that can be resumed forward. For example, changing topic from "pizza" to "samosa" mid-history and regenerating the downstream joke and explanation.

workflow.update_state(
    {"configurable": {"thread_id": "1", "checkpoint_id": "...", "checkpoint_ns": ""}},
    {'topic': 'samosa'}
)

## Key Concepts Demonstrated
- Automatic state checkpointing after every node execution
- Thread-based isolation of independent graph runs
- Inspecting full execution history with get_state_history()
- Time travel: resuming from any past checkpoint
- Manually editing past state and branching execution

## Output Objects
- invoke() returns a plain dict of final state values
- get_state() returns a single StateSnapshot (latest checkpoint, with metadata)
- get_state_history() returns a list of all StateSnapshots (full timeline, newest first)

## Possible Extensions
- Swap InMemorySaver for a persistent backend (SQLite, Postgres) so state survives kernel restarts
- Add human-in-the-loop approval using interrupts
- Build a multi-turn chatbot using thread-based persistence for conversation memory
- Visualize checkpoint history as a tree/graph diagram
