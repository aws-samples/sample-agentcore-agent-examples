# Agent Memory Examples

Simple Python examples demonstrating Amazon Bedrock AgentCore Memory and Strands Agents SDK.

## Prerequisites

- AWS Account with Bedrock access
- AWS credentials configured
- Python 3.10+
- uv package manager

## Setup

Dependencies are already installed via uv. The project includes:
- `strands-agents` - Strands Agents SDK
- `bedrock-agentcore` - Amazon Bedrock AgentCore SDK
- `boto3` - AWS SDK for Python

## Examples

### Example 1: Basic Strands Agent
**File:** `example_1_basic_agent.py`

A simple agent with a time tool and CLI interface.

```bash
uv run example_1_basic_agent.py
```

Commands:
- Type questions to interact with the agent
- Type `messages` to see the conversation history
- Type `quit` to exit

### Example 2: Create Memory Resource
**File:** `example_2_create_memory.py`

Creates an AgentCore Memory resource using Boto3.

```bash
uv run example_2_create_memory.py
```

Creates `memory_config.json` with memory ID for other examples.

**Note:** Memory creation takes 2-3 minutes to become active.

### Example 3: Add and Retrieve Events
**File:** `example_3_add_retrieve_events.py`

Demonstrates adding events to memory and retrieving them using Boto3.

```bash
uv run example_3_add_retrieve_events.py
```

### Example 4: Agent with Memory Session Manager
**File:** `example_4_agent_with_memory.py`

Agent using the built-in `AgentCoreMemorySessionManager` from bedrock-agentcore to automatically save/load conversations.

```bash
uv run example_4_agent_with_memory.py
```

This demonstrates the proper integration between Strands and AgentCore Memory.

### Example 5: Add Long-Term Strategies to Existing Memory
**File:** `example_5_add_longterm_strategy.py`

Adds long-term strategies (summary, user preference, semantic) to the existing memory created in Example 2.

```bash
uv run example_5_add_longterm_strategy.py
```

Updates the existing memory with long-term memory capabilities.

### Example 6: Query Long-Term Memories
**File:** `example_6_query_longterm_memory.py`

Adds events and retrieves top K relevant long-term memories using semantic search with Boto3.

```bash
uv run example_6_query_longterm_memory.py
```

**Note:** Long-term memory extraction happens asynchronously and may take several minutes.

### Example 7: Agent with Long-Term Memory
**File:** `example_7_agent_with_longterm_memory.py`

Complete agent using `AgentCoreMemorySessionManager` with long-term memory retrieval enabled.

```bash
uv run example_7_agent_with_longterm_memory.py
```

The agent automatically retrieves relevant long-term memories for each user query.

### Example 9: Clean Up Memory Resource
**File:** `example_9_cleanup_memory.py`

Deletes the memory resource created in Example 2 and removes the configuration file.

```bash
uv run example_9_cleanup_memory.py
```

Run this when you're done with the examples to clean up AWS resources.

## Running Order (Kinda obvious :) )

1. Run Example 1 to see a basic agent without memory (optional)
2. Run Example 2 to create the memory resource
3. Run Example 3 to add initial conversation events about tea preferences
4. Run Example 4 to interact with an agent that uses memory (session-2)
5. Run Example 5 to add long-term strategies to the existing memory
6. Run Example 6 to add more diverse conversation and query long-term memories (session-3)
7. Run Example 7 to interact with an agent using long-term memory retrieval (session-2)
8. Run Example 9 to clean up the memory resource when done

## Key Concepts

- **Short-term memory**: Raw conversation events stored for a session
- **Long-term memory**: Extracted insights (summaries, preferences, facts) from conversations
- **Memory strategies**: Define how long-term memories are extracted and organized
  - Summary: Session summaries
  - User Preference: User preferences and likes
  - Semantic: Facts and information
- **Namespaces**: Organize memory records by actor, session, or custom patterns
- **AgentCoreMemorySessionManager**: Built-in integration for Strands agents
- **Actor ID**: Identifies the user (e.g., "user-1")
- **Session ID**: Identifies conversation sessions (e.g., "session-1", "session-2")
- **Region**: All examples use us-west-2

## Implementation Approaches

The examples show two approaches:

1. **Direct Boto3 API** (Examples 2, 3, 6): Direct control over memory operations
2. **AgentCore SDK Integration** (Examples 4, 7): Automatic memory management with Strands agents

## Notes

- These are simplified examples for illustration purposes
- Not intended for production deployment
- Memory resources persist in AWS and may incur costs
- Memory creation can take 2-3 minutes to become active
- Long-term memory extraction is asynchronous and may take several minutes
- Run Example 9 to clean up resources when done testing
