# Understand Google Cloud Agents

This training explores how to build and deploy AI agents that leverage the power of large language models (LLMs) and Google Cloud services. In this course, you learn to:

Describe agentic AI, differentiate it from traditional AI, and explain its benefits and enterprise-level considerations.

Identify and describe the essential components of an AI agent's architecture, including its memory systems and ability to use tools.

Understand the primary Google Cloud services and frameworks used for building, deploying, and managing agentic AI solutions.

Deploy an agent on Google Cloud and identify key use cases.

This course follows Cymbal Labs, a fictional biotechnology company facing a series of growing pains. Teams are currently suffering from fragmented operational data, slow internal support, and disconnected customer journeys.

Grounding and RAG

Grounding is the process of limiting the AI to a specific scope and verifiable sources of information. Providing the model with access to specific data sources tethers its output to real-world information, reducing the risk of invented content.

Grounding and RAG (retrieval augmented generation) are core mechanisms that anchor the agent's responses in factual, verifiable, real-time information. The process involves two key steps:

Retrieval: The agent searches connected data sources for the most relevant text snippets.

Augmentation: These snippets are passed to the model as explicit context, instructing the model to base its answer on the retrieved sources.

Key takeaway

AI Agents are advanced software systems defined by their capacity for autonomous action to achieve complex, specific goals, distinguishing them from simpler, rule-based assistants.

## The agent architecture

Agent Architecture: Key Training Summary
1. Core Components of an AI Agent

Every AI agent consists of three key components:

Model (Brain): Provides intelligence, reasoning and decision-making.
Tools: Allow agents to interact with external systems, APIs and data.
Memory / Context: Retains relevant information to support tasks and improve decisions.
2. Models and Reasoning
Thinking models can reason through complex problems before responding.
They can evaluate different approaches and refine their answers.
Particularly useful for complex, multi-step agent tasks.
3. Model Context Protocol (MCP)
MCP enables agents to discover and use external tools.
Similar to APIs, but provides additional context about how tools should be used.
Helps agents understand tool capabilities, inputs and outputs.
Supports better tool selection and integration.
4. Agent Memory and Context Management
Context window: Information currently available to the model.
Short-term memory: Information retained during ongoing tasks.
Long-term memory: Information stored and retrieved across interactions.

Key principle: Context must be actively managed.

Summarise or compress information.
Remove irrelevant context.
Retrieve additional memory when needed.
Keep context focused on the current objective.
5. Common Agent Architecture Patterns
Pattern 1: Simple Agent
Single agent connected to a model and optional tools.
No loops or additional agents.
Best for straightforward tasks with clear objectives.
Ideal starting point for agent development.
Pattern 2: Sub-Agent Pattern
Main agent delegates specialised tasks to other agents.
Sub-agents focus on specific responsibilities.
Only relevant context is passed to each sub-agent.
Example: An invoice-processing agent delegates document extraction to a specialist agent.
Pattern 3: Orchestrator / Router Pattern
A central agent routes requests to appropriate specialist agents.
Determines user intent before selecting an agent.
Enables multiple agents to work within a coordinated architecture.
Key challenge: Accurate and fast intent recognition.
6. Key Architecture Takeaways
Start simple: Use a single agent before introducing complexity.
Use specialised agents: Delegate tasks requiring specific expertise.
Manage context carefully: More context is not always better.
Use MCP for integration: Standardise how agents discover and interact with tools.
Choose the right pattern: Match architecture complexity to the task.
Prioritise routing accuracy: Multi-agent systems depend on selecting the correct agent.
