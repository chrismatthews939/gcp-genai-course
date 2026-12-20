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


Categorizing agents by business impact

Customer service agents
Customer service agents deliver highly personalized customer experiences by understanding and resolving customer needs. They often utilize Conversational Agent features like Generative Responses and Generative Playbooks to quickly build virtual agents.

Employee productivity agents
Employee productivity agents boost productivity by streamlining processes, managing repetitive tasks, answering employee questions, as well as editing and translating critical content and communications.

Gemini facilitates these actions through a unified platform that supports employees in executing complex tasks like generative search, workflow automation, and content synthesis from a single conversational interface.

Creative agents
Creative agents supercharge the design and creative process by generating content, images, and ideas, assisting with design, writing, personalization, and campaigns.

Code agents
Code agents accelerate software development with AI-enabled code generation and coding assistance, and help developers ramp up on new languages and code bases. Many organizations are seeing significant gains in productivity, leading to faster deployment and cleaner, clearer code.

Data agents
Data agents are built for complex data analysis. They have the potential to find and act on meaningful insights from data, while grounding results in source data.

Security agents
Security agents strengthen security posture by mitigating attacks or increasing the speed of investigations. They can oversee security across various surfaces and stages of the security life cycle: prevention, detection, and response.

## Developing agents with Google Cloud

Google's AI Agent development offerings

Professional code frameworks and tools
Google has tools that empower business experts to build AI Agents directly. AppSheet enables users to transform a simple spreadsheet into a fully functional app. You can simply describe the app you need, and AppSheet builds it automatically with the help of Gemini for App Creation(opens in a new tab).

Agent creation can also be streamlined using tools like Agent (opens in a new tab)Designer(opens in a new tab) (part of Gemini) and the ADK Visual Agent Builder, both of which feature a visual workflow designer.

For customer service, Customer Engagement Suite and Google Cloud Contact Center as a Service lets business users visually build powerful virtual agents, specifically with Conversational Agents(opens in a new tab).

Building faster with assistance

Google offers several enterprise-ready tools designed for occasional developers who need to build faster or with more assistance. These include key services like Agent Search(opens in a new tab) and Gemini(opens in a new tab). Each tool supports no-code and low-code solutions for gen AI agents, backed by state-of-the-art embeddings and hybrid search.

Hundreds of connections to global scale and governed data sources and tools are facilitated through application integrations(opens in a new tab). These console based interfaces allow you to setup full agents or workflows or mix-and-match, often resulting in a hybrid of code and configured services.

Professional code frameworks and tools
For professional software engineers who need more control, Google Cloud supports code-first agent development via ADK and Genkit(opens in a new tab). Built on an open-source, open-tool foundation, ADK enables developers to construct complex multi-agent architectures using multi-language SDK support (including Python, Go, and Java).

Engineering teams can build, scale, govern, and optimize AI agents in one place with Gemini platform.(opens in a new tab)

Development workflows can be further accelerated using developer productivity tools such as Gemini Code Assist, Jules, and Firebase Studio.

Off-the-shelf (SaaS)
Gemini provides the software as a service (SaaS) experience for users to simply use agents off-the-shelf. It includes tools like enterprise connectors, a knowledge graph, along with pre-built and custom agents. It also has mechanisms for policy enforcement and agent discoverability.


Business users
Business users can build agents without code using the Conversational Agents platform, which is a part of the Customer Engagement Suite. This layer enables business users to build and manage agents without writing code, featuring a fully managed runtime, integrated analytics and continuous integration and continuous delivery (CI/CD) capabilities. It also offers the ability to mix deterministic flows with powerful LLMs and platform integrations.


Developer platform
Gemini platform also provides an agent development platform that helps developers create agents with their desired level of abstraction. It offers several capabilities, including the Agent Development Kit (ADK), agent garden, agent runtime, and the Gemini API.

ADK provides a comprehensive set of tools for developers, including tools and integrations through agent garden and core capabilities for the outer-loop orchestration of agents.

Agent runtime is the fully managed runtime for the developer platform, offering infrastructure services like monitoring, trace logging, long-term memory, and session management. It also features the Example Store to manage few-shot examples (small data sets used to guide the model), alongside the Agentic Autorater for quality assurance and performance evaluation.

The Gemini API gives developers access to core technological components, including the multimodal intelligence engine and the agent's inner-loop tools (like code interpreters and search), all powered by models that are specifically optimized for advanced agentic reasoning and planning.


Enterprise governance
Google Cloud's agent platforms provide enterprise governance features ensuring agents operate securely, reliably, and in compliance with organizational policies. Whether agents are built with no-code tooling by business users or developed with complex logic by engineers, they are subject to these governance controls.

Choosing the right Google Cloud agent platform for your project

There are many Google Cloud platforms for developing agents. However, the best agent platform for your project depends primarily on who is building it and the required level of control and complexity.

Business users looking to build employee-facing tools can leverage Gemini, while those aiming to build agents that directly interact with customers have options like Conversational Agents. These tools allow for the creation of agents with deterministic workflows and the configuration of basic generative AI capabilities. To build these user-facing interactions, you can choose from multiple interfaces, such as:

Text-based chat bots

Custom web and mobile applications

Video-based experiences (e.g., using the Gemini Live API(opens in a new tab))

Gemini is a great choice when you need out-of-the-box agents or a simple way to create employee productivity agents with chat and search functionality. This is the simplest entry point for internal team use cases.

Conversational Agents provides a low-code, fully managed enterprise conversation for building customer service voice or chat bots, or assisting human agents. It's ideal for customer engagement use cases where structured, multi-turn conversations are key.

Customer Experience (CX) Agent Studio is a low-code environment for building generative-first customer experience agents. Because it's built on ADK, teams can coordinate multiple agents that share context across a conversation, connect them to business systems, and add code when they need more control.

Choose CX Agent Studio when customer conversations are open-ended or span several steps and systems. Choose Conversational Agents when you need predictable, structured flows that you can extend with generative features.

Developers who need to build and deploy customized agents or otherwise want to use code to define aspects of the agent's logic can select Gemini platform. Among its many capabilities, Gemini platform enables developers to build agents using ADK, an open-source agent development framework, to customize agent behavior and easily access Google Cloud's tooling. Once created, agents can be deployed on Google Cloud using agent runtime.

Agents available in Gemini

Agents can be pre-built or customized, and you can choose the option that best suits your needs.

Premade agents: These are ready-to-use agents developed by Google, providing immediate functionality for common tasks like deep research, idea generation, and data analysis.

No-code agents: If you prefer to build your own, you can create custom agents without writing any code using Agent Designer. The agents you build can be made available for users across departments, and accessed via the Agent Gallery.

Custom agents: For more complex or specialized needs, developers can build highly customized agents with ADK.

Partner-made agents: Gemini also supports integration with agents developed by third-party partners, expanding the range of available functionalities. You can find partner-made agents for your specialized needs with the AI agent finder.

Google-built agents

Google-built agents in Gemini provide immediate, out-of-the-box functionality. Built directly by Google to streamline complex workflows, these ready-to-use agents include:

1
The assistant: Provides conversational assistance, answers complex questions, and generates text. You can choose between different models. 

2
Gemini Notebook: Acts as an AI-powered research and knowledge assistant to summarize, extract, and write based on your provided sources.

3
Deep Research: Performs extensive searches across the web and enterprise data to create comprehensive reports.

## Lab

Used Gemini enterprise

created agents
deep learning
slide generation
read internal data via gdrive


## Introduction to Conversational Agents on Google Cloud

What is a conversational agent?

A conversational agent is a virtual agent that can have natural language conversations with users via text or voice to provide self-service and support. Similar to other agents you've learned about, they can be built using a mix of predefined logic and advanced generative AI and are designed to handle a wide range of tasks like customer service inquiries, e-commerce, and internal support.

Multilingual agents
Conversational Agents is designed to handle global customer service needs by supporting multiple languages. With the language selector, you can provide language-specific data for things like user phrases, intents, entities, and agent responses for each language you add.

Visualized flows for conversation design
The Conversational Agents console is a user interface that allows users to create interactive agents using both deterministic flows and generative features like playbooks and data stores. The visual development offerings in Conversational Agents make agent creation and maintenance more efficient and scalable.

Visual Flow Builder

With the Visual Flow Builder the entire agent logic is presented as a state-machine diagram. This helps transform complex, multi-turn dialogue paths into an easy-to-understand visual graph, allowing developers and designers to quickly see, edit, and share the conversation structure.

The visual interface also helps speed up the debugging process, as it allows developers to visually trace the active path and page, simplifying the identification of logic errors.


Reusable Intents

An intent categorizes the user's ultimate goal for one turn (e.g., "I want to cancel my order"). As a reusable resource, the same Intent can trigger a different action depending on the active page or flow.

### CI/CD integration and scalability

Testing and quality assurance
The platform offers specific tools to ensure agent quality throughout the development lifecycle:

Continuous testing and deployment: This core feature allows for automated quality checks that can be integrated into the deployment pipeline, ensuring that every change is validated before reaching users.

Test cases: Developers can define and manage Test cases directly within the platform. These structured tests are crucial for regression testing and verifying that the agent's expected conversational paths and business logic remain intact after new updates.


Version and environment management
Sophisticated controls enable safe and consistent deployment across different stages:

Versions and environments: Conversational Agents natively support the creation of multiple deployment environments (e.g., Development, Staging, Production). This allows teams to test changes in isolation.

Snapshots: The ability to take a snapshot of flow and playbook versions provides a crucial safety net, acting as immutable release candidates that can be promoted through environments or quickly rolled back if an issue is discovered. This is the foundation of version control for conversational logic.


Code and asset management
The platform facilitates external and automated management of agent configurations through Git export/restore. This functionality supports true code versioning and management by allowing agent configurations to be exported to and restored from a Git repository. This is a critical component for integrating with external CI/CD systems, enabling collaboration, and maintaining a clear history of all changes.


Omnichannel support
The platform is designed to deploy a single agent model across numerous customer touchpoints. Agents can be seamlessly integrated into websites via chat widgets, mobile apps, popular social messaging platforms, and Contact Center AI systems for IVR (Interactive Voice Response) and voicebots. This ensures a consistent conversational experience and brand voice, regardless of the channel the user chooses for interaction.

## Lab used Google Conversational agents to create an agent for booking a flight

Included dialogue, routines and intents to move through a process of booking a flight

## Introduction to Customer Experience (CX) Agent Studio

Customer Experience (CX) Agent Studio is Google's managed, low-code conversational agent tool for external agents built on ADK. The platform uses AI and an agent builder user interface to guide you through the process of creating agent applications. 

### CX Agent Studio pillars

CX Agent Studio uses gen AI for logic and creation, accelerating the agent development process and making it more intuitive.



Click to flip
This architecture lets multiple specialized AI agents work together to handle complex conversations.



Click to flip
It easily connects AI with external tools which act as the agent's bridge to the outside world, allowing it to interact with other systems.

Benefits of CX Agent Studio

CX Agent Studio is built for speed and scale that can help shorten your time to value, lower operating costs, and provide end users with seamless omnichannel engagement.

Expand each of the four items to learn more about CX Agent Studio benefits.


Build instantly
From strategy to agent in hours. Forget complex coding. You can ground the agent in your business vision simply by uploading strategy documents or past chat transcripts. The AI-powered builder guides you through the process, generating prompts and configurations automatically.


Deploy everywhere
Once built, your agent establishes a single, consistent brand voice that can be deployed across every channel (web, mobile, and social) in just a few clicks. It integrates with your core business systems to ensure context-aware responses regardless of where the customer is chatting.


Control quality
Moving to AI doesn't mean losing control. CX Agent Studio includes testing to validate responses before deployment and provides continuous feedback loops using live conversation insights. You can automatically generate evaluation datasets to ensure your agent stays on-brand and compliant.


Sound natural
CX Agent Studio uses advanced models to make your CX agent sound natural and respond quickly. This includes Gemini's native audio model for low-latency audio to audio conversations.

Key takeaway

CX Agent Studio is a managed, low-code platform that enables enterprises to quickly build, scale, and deploy sophisticated conversational agents without managing complex infrastructure. By combining a generative-first, multi-agent approach with enterprise-grade security and debugging tools, it allows developers to focus entirely on user experience, creating natural-sounding assistants that balance creative AI flexibility with strict business logic.

CX Agent Studio uses a generative-first, multi-agent architecture to manage complex, open-ended customer journeys. While Conversational Agents handles structured, high-volume support within a single system, CX Agent Studio connects separate support and sales functions. By coordinating specialized agents that share context, the platform automatically routes pre-qualified leads to the human sales team alongside their complete conversation history, protecting high-value accounts without making customers start over.

## Introduction to building agents with Gemini

Gemini provides a comprehensive platform for developers to build, orchestrate, and deploy production-ready AI Agents, connecting them to enterprise data and a fully managed runtime environment. It is specifically tailored to meet the needs of enterprises by providing developers with components for developing, running, and managing custom agents that can interact with proprietary data and systems.

Core development considerations

For an agent to succeed in production, its intelligence must be backed by a robust, operational platform. We'll now examine the features that can help you with quickly developing sophisticated agent logic and providing security, scaling, and management.

Design
Agent garden is a centralized library with pre-built agent samples and reusable features, providing blueprints and source code for specific use cases.

Development
ADK is an open-source framework for agent development designed to make agent creation feel more like traditional software development.

Deployment
Agent runtime provides the infrastructure to run agents reliably and at scale, serving as a managed environment to handle complex, ongoing processes.

### Agent garden

Agents
The agents in agent garden are pre-built, end-to-end solutions for specific use cases. For example, you might find an agent designed for customer service, data analysis, or creative writing. These agents are ready to be used and can be customized to fit your needs. To use an agent from the garden, you can select it and deploy it to your project.

Tools
Tools are the individual components that you can add to your own agents. They provide specific functionalities, like interacting with a database, calling an external API, or performing a search. You can browse the available tools in the agent garden and integrate them into your agents built with ADK. This allows you to extend your agent's capabilities without having to build these functionalities from scratch.

## Lab Develop an App with Gemini API








## Agent Development Kit

As the open-source framework for agent creation, ADK provides the tools developers need to define how their agents reason and interact.

•
Tool and model use: ADK provides the foundational logic for your agent to intelligently select and utilize external tools (like APIs) and choose the appropriate underlying Gemini model for any given task. This is the logic that transforms a passive system into an active, decision-making agent.

•
Orchestration: Achieving complex goals requires breaking tasks into a sequence of steps. The orchestration capability within ADK manages multi-step workflows, ensuring agents follow a logical plan, handle errors, and coordinate with specialized sub-agents.


Agent runtime

After using ADK to build and test your agents locally, you need to move your agent into a live, production-ready environment that can handle millions of users, maintain session memory, and meet enterprise security standards. Once an agent's code is ready, agent runtime provides the infrastructure to run it reliably and at scale, serving as the production environment.

Tracking, logging, and operations
Provides full visibility into your agent's performance, execution path, and usage logs which are essential for debugging and continuous optimization in production.


Sessions and short term memory
Maintains context within the current conversation, allowing the agent to remember what was just discussed for natural, multi-turn interactions.


Long term memory bank
Stores and recalls information from past interactions, user preferences, and learned knowledge, enabling deep personalization and improvement across different sessions.


Code execution and simulation
Enables the agent to run code (e.g., Python) to perform calculations or actions, and allows developers to safely test agent behavior before deployment.


Security, identity management, and scaling
Handles all the essential infrastructure: automatic scaling to handle high traffic, secure access controls, and identity management for enterprise compliance.

## Enterprise connectivity and the model ecosystem

Agents are defined by their ability to interact with external systems and utilize advanced intelligence. This lesson will explore the Gemini platform components that give the agent its knowledge and its ability to act in the real world. This involves connecting to enterprise data, integrating with external systems, and leveraging the most powerful large language models (LLMs).

Data and tools for enterprise connectivity

Gemini platform helps connect agents to knowledge across your entire enterprise environment. This includes various data sources, external tools, and APIs, giving your agents the full context and capabilities they need to succeed.

This comprehensive approach to integrating data and tools is often referred to as 'grounding' the model. One of the most powerful ways to connect your agent to this enterprise knowledge is through a technique that allows the model to dynamically retrieve and utilize up-to-date, proprietary data, a capability known as Retrieval-augmented generation, or RAG.

Retrieval Augmented Generation (RAG)

Gemini platform simplifies access to a wide range of data sources for grounding. This includes public data, which accesses real-time information via services like Google Search and Google Maps. It also covers enterprise data, connecting directly to your internal documents, databases, and proprietary knowledge bases, leveraging tools like BigQuery Data Agents and others.

By connecting agents to trusted sources, Gemini platform helps reduce hallucinations and improve the accuracy of your agent's outputs.

our AI Agent must be able to integrate deeply with your existing business systems and data sources to perform real-world actions. Gemini platform provides a robust set of tools and connectivity options to make your agent a powerful extension of your enterprise.

Ecosystem tools

Gemini platform supports an open, flexible approach by integrating seamlessly with popular frameworks and industry standards. This allows you to leverage existing developer knowledge and open-source innovation through:

•
Framework support: Gemini platform works with leading open-source frameworks, including LangChain, LangGraph, LlamaIndex, and CrewAI.

•
Interoperability standards: Agents communicate securely using open protocols like model context protocol (MCP) and the agent-to-agent (A2A) protocol used for interoperability.


Retrieval: The RAG agent first searches a secure, proprietary knowledge base to find the most relevant factual information. This knowledge base can include Cymbal Labs' internal pricing rules, historical sales data from the CRM/ERP, and real-world device performance logs.

•
Augmentation (grounding): The agent then passes these retrieved facts, evidence, to the LLM along with a query (e.g., "Calculate the 3-year ROI for customer X with this configuration").

•
Output: The LLM uses the retrieved, verified internal data to formulate the final solution design and financial justification. This helps ensure the calculations are accurate and avoid generating plausible but incorrect or generic information.

•
Specialization: This RAG process is critical for the ROI agent because it ensures that the customized solution designs and profit projections are based strictly on Cymbal Labs' approved, internal data and algorithms.

## Introduction to Agent Development Kit

Agent Development Kit (ADK) is an open-source, flexible, and modular framework for developing, evaluating, and deploying AI Agents. It shifts agent creation from basic prompt engineering to a more structured, code-first software development approach, providing developers with the precise control needed to build complex, enterprise-ready multi-agent systems.

Core features and benefits of ADK

ADK was built to simplify the end-to-end development of agents, making it feel more like traditional software development. It can be used with popular LLMs and open-source generative AI tools and is designed with a focus on tight integration with the Google ecosystem.

ADK's features are designed around four core pillars, providing the stability and control required for production-ready applications.

Flexible orchestration
ADK helps you precisely control how your agents work. You can set up predictable pipelines using workflow agents (sequential agents, parallel agents, and loop agents). For complex situations, you can leverage LLM-driven dynamic routing, which allows the agent to dynamically adapt its strategy based on real-time information.


Multi-agent architecture
Instead of a single complex agent you can create multiple specialized agents and organize them in a hierarchy with ADK. This allows a primary agent to delegate tasks based on each agent's specific, specialized role, making the whole system more reliable and easier to scale.


Rich tool ecosystem
Agents can utilize pre-built tools (e.g., Google Search, Code Execution), integrate with custom APIs and enterprise systems, or incorporate functions from third-party libraries (like LangChain). The system also supports using other agents as tools for a highly modular design.

Integrated developer experience

Code-first and modular design: Agent logic, tools, and orchestration are defined directly in code (supported languages include Python, Go, and Java), promoting modularity, testability, and version control.

Integrated tooling: ADK includes a command-line interface (CLI) tool and a web-based UI so developers can easily run, test, and debug agents locally.

Built-in evaluation: ADK includes tools to test your agent's performance against predefined scenarios. The built-in feature evaluates the quality of the final answer and the step-by-step reasoning (also known as execution trajectory) which the agent used to reach that answer.

### Development options
Containerization support in ADK provides three main deployment routes.

Managed runtime: Deploying with agent runtime offers a fully managed, auto-scaling service specifically built for agents, minimizing operational overhead.

Serverless: Deploying to Cloud Run provides a scalable, serverless container platform for more custom needs.

Custom infrastructure: Deploying to Google Kubernetes Engine (GKE) or any other container platform gives maximum control over the environment.

### native streaming

ADK offers built-in support for bidirectional audio and video streaming, handling live two-way sound and video simultaneously. This low-latency capability enables the responsiveness required for advanced conversational applications.

### safety and security

ADK allows developers to implement necessary security and safety patterns directly within the agent's design. This defense includes explicit action authorization, in-tool guardrails to strictly limit system access, and sandboxed code execution. Additionally, ADK integrates with Google Cloud network controls (such as VPC Service Controls) to prevent data exfiltration.

### Multi-agent communication with ADK

When an enterprise workflow spans multiple specialized domains—such as researching data, evaluating compliance, and drafting client deliverables—a single monolithic model prompt struggles with reliability. ADK solves this challenge by enabling developers to assemble teams of modular, single-responsibility agents coordinated by a centralized orchestrator.

Agent-to-Agent (A2A) protocol

For distributed agents to collaborate across different servers or programming languages, they require a universal communication standard. ADK uses A2A. Every A2A-compliant agent exposes a self-describing capability contract at /.well-known/agent.json. The contract defines:

The agent's identity and description.

The input arguments it accepts.

The structured output schema returned by the agent.

This decoupling allows orchestrators to call remote agents over standard web protocols using URLs without importing their underlying application code.

Beyond A2A: Open standards and integrations

Cross-framework collaboration
Because A2A is framework-agnostic, an ADK agent can publish its capabilities and a LangChain agent can call them over the protocol—no shared code required.


Model Context Protocol (MCP)
ADK supports MCP, which standardizes how agents access external data sources and connects them to enterprise data and knowledge systems that follow the same standard.


Tool wrapping
ADK can consume tools built in popular open-source frameworks such as LangChain, LangGraph, CrewAI, and LlamaIndex. Once wrapped, an external capability works as a native tool that ADK's orchestrating agents can discover and use in their decision-making.

Stateless specialists, stateful orchestrator

Once agents share a common language, they need a manager to coordinate them. In an ADK system, that manager is the orchestrator agent, which holds the centralized session state—the running record of everything that has happened so far.

Specialist agents, such as a researcher or a judge, stay stateless. They receive a task, complete it, and return the result. If a specialist crashes and restarts, no progress is lost, because the orchestrator still holds the state. Before you write code, define exactly what the state needs to capture—for example, research findings and judge feedback.


Orchestrating multi-agent workflows with ADK

With a common communication standard in place, the next challenge is coordination: deciding which agent runs, when, and under what conditions. In this lesson, you learn the two orchestration strategies ADK provides, how to combine gen AI decisions with deterministic code, and how an orchestrator runs a complete workflow while streaming progress to client applications.

ADK orchestration patterns

ADK offers two strategies for multi-agent workflows: deterministic patterns for structured paths (such as order fulfillment) and LLM-driven dynamic routing for flexible coordination (such as live chat).

Deterministic workflow patterns

When task flow must be predictable, repeatable, and governed by strict business logic, use deterministic patterns. Specialized workflow agents handle these patterns without using an LLM to make routing decisions.

Agent type

Purpose

Use case

Sequential agent

Runs a list of sub-agents in a fixed, linear order.

A fixed process like "validate input → retrieve data → generate report."

Parallel agent

Runs multiple independent sub-agents concurrently.

Fetching financial data, market news, and competitor analysis simultaneously to minimize latency.

Loop agent

Runs a sub-agent repeatedly until a specific condition is met or a maximum iteration count is reached.

Iteratively refining a piece of generated code based on unit test feedback.

LLM-driven dynamic routing

Not every workflow can be mapped in advance. When the right next step depends on what the user asks, ADK relies on the LLM agent, which uses a model's reasoning to coordinate the work.

Dynamic delegation: When an LLM agent receives a request, it reasons over its instructions and the user's query, then decides which tool or specialized sub-agent should handle the task.

Hierarchical composition: Agents can contain other agents, enabling nested, multi-level delegation. For example, a root agent might delegate a research task to a research agent, which then uses a parallel agent to run multiple searches concurrently. Each sub-agent has one parent, so the resulting hierarchy works like an organizational chart.

Combining gen AI with deterministic code

LLMs Flexibility
Handles tasks that thrive on ambiguity and fluid reasoning. Examples: interpreting user requests, summarizing research findings, or selecting the right tools.

Deterministic code (reliability)
Handles critical actions, such as calling secured APIs, writing to databases, or validating calculations. Uses pre-approved, testable Python code governed by strict workflow rules.

Workflow orchestration
Controls the precise sequence of operations, allowing flexible agents to analyze data while deterministic logic governs when processes end.

## Lab Agent Development Kit ADK




### Google Cloud's enterprise-grade security framework for agents

The ability of AI Agents to autonomously execute code and interact with external services poses security challenges related to prompt injection, unauthorized actions, and control over external systems. Thus, deploying AI Agents in a production environment requires a robust security strategy to protect your agent, its data, and the interactions it handles.

Security challenges of how AI Agents work

AI Agents are systems designed to perceive their environment, make decisions, and take autonomous actions to achieve a user-defined goal. Unlike LLMs that only generate content, agents act by leveraging AI reasoning to interact with other systems like APIs, databases, or even web browsers.

Input, perception, and personalization
Agents begin by receiving input like typed commands, voice queries, or contextual data gathered from the environment. The input, which can be multimodal (text, image, audio), is processed and perceived by the agent and often transformed into a format the AI model can understand.

Agents must know the difference between commands they should follow and other data they can't trust. If an agent can't tell the difference, it opens the door to prompt injection attacks, where hidden, malicious instructions can take control of the system.


System instructions
The agent’s core model operates on a combined input in the form of a structured

prompt. This prompt integrates predefined system instructions (which define the agent’s purpose, capabilities, and boundaries) with the specific user query and various data sources like agent memory or externally retrieved information.

To prevent prompt injection attacks, it's important to separate safe system instructions from unsafe user data or external information.


Reasoning and planning
The processed input, combined with system instructions defining the agent’s purpose and capabilities, is fed into the core AI model. This model reasons about the user’s goal and develops a plan—often a sequence of steps involving information retrieval and tool usage—to achieve it.

This planning can be iterative, refining the plan based on new information or tool feedback. However, each reasoning cycle introduces opportunities for flawed logic, divergence from intent, or hijacking by malicious data, potentially compounding issues.


Orchestration and action execution (tool use)
To execute its plan, the agent interacts with external systems or resources via “tools” or “actions.” These could be through APIs for sending emails, querying databases, accessing file systems or controlling smart devices, or even interacting with web browser elements.

Each tool gives the agent a specific power. If the agent's planning is compromised, unrestricted access to high-impact actions, such as deleting files or making purchases, becomes a serious risk.

Secure orchestration requires robust authentication and authorization for tool use, ensuring the agent has appropriately constrained permissions (reduced privilege) for the task at hand.


Agent memory
Many agents maintain some form of memory to retain context across interactions, store learned user preferences, or remember facts from previous tasks.

If malicious data containing a prompt injection is processed and stored in memory (for example, as a “fact” summarized from a malicious document), it could influence the agent’s behavior in future, unrelated interactions.


Response rendering
If the application renders agent output without proper sanitization or escaping based on content type, vulnerabilities like Cross-Site Scripting (XSS) or data exfiltration (from maliciously crafted URLs in image tags, for example) can occur.


### Key risks associated with AI Agents

The inherent design of AI Agents, combined with their powerful capabilities, exposes users to two major risks:

1
Rogue actions: Unintended, harmful, or policy-violating behaviors. This often stems from prompt injection, where malicious data tricks the agent into executing attacker commands using the user's privileges.

2
Sensitive data disclosure: The agent improperly revealing private or confidential information. Attackers exploit actions (data exfiltration) or output generation to trick the agent into leaking secrets via a URL or an insecurely rendered response.

Core principles for agent security

Google advocates for three fundamental principles to guide secure agent development.

Principle 1: Agents must have well-defined human controllers. This ensures accountability, user control, and prevents agents from acting autonomously in critical situations without clear human oversight or attribution.

Principle 2: Agent powers must have limitations. Enforcing appropriate, dynamically limited privileges, ensures agents have only the capabilities and permissions necessary for their intended purpose and cannot escalate privileges inappropriately.

Principle 3: Agent actions and planning must be observable. Effective observability requires transparency and auditability through robust logging of inputs, reasoning, actions, and outputs, enabling security decisions and user understanding.

Google's hybrid defense-in-depth approach

Since LLMs are non-deterministic and susceptible to manipulation, neither purely rule-based systems nor purely AI-based judgment are sufficient alone. Google employs a hybrid defense-in-depth strategy which combines traditional, deterministic measures with reasoning-based defense strategies.

Traditional deterministic measures
This layer uses dependable security mechanisms, providing runtime policy enforcement that operates outside the AI model's reasoning.

Function: Intercepts agent actions (tool use) before execution.

Action: Evaluates the request against predefined, auditable rules (e.g., "Block any purchase action over $500," or "Require user confirmation for high-risk actions").

Benefit: Provides reliable, predictable hard limits and confines the potential impact of an agent malfunction.

Reasoning-based defense
This layer uses AI models to evaluate inputs, outputs, or internal reasoning for potential risks, making the agent core more resilient, providing model hardening and guardrails.

Function: Makes the LLM resistant to manipulation.

Techniques:

Adversarial training: Exposing the model to various prompt injection attacks to train it on the desired safe response (e.g., ignore the malicious instructions).

Specialized guard models (classifiers): Smaller AI models trained to function as security analysts, examining inputs or outputs for subtle signs of attack that static rules might miss.

Benefit: Handles dynamic and novel malicious patterns, increasing the attacker's difficulty and cost.

### Securing AI applications with Model Armor

Model Armor is a Google Cloud service designed to enhance the security and safety of AI applications. It is configured for integration with Google Cloud services like Gemini platform.

By proactively screening large language model (LLM) prompts (inputs) and responses (outputs), Model Armor protects the agents built with Gemini platform against critical risks.

Prompt injection and jailbreak attacks

Model Armor proactively identifies and blocks malicious inputs designed to manipulate the LLM's system instructions or behavior, ensuring the AI agent operates as intended.

Prompt injection risk mitigation
Risk: Attempting to override system instructions or alter the model's objective.

How you can mitigate this risk: Implement a guardrail to detect and filter prompts attempting to bypass, ignore, or rewrite the model's safety and system instructions.

How Model Armor can help you: Model Armor uses a multi-layered defense system combining heuristic rules (pattern-based detection), machine learning models, and contextual analysis to detect the structure and intent of manipulative prompts. It automatically blocks, sanitizes, or flags these inputs before they reach the model, preventing the LLM from executing the unintended command.


Jailbreak attack risk mitigation
Risk: Techniques used to bypass the safety controls and restrictions built into the LLM.

How you can mitigate this risk:  Use an input guardrail with advanced detection (ML models, contextual analysis) to identify and block sophisticated jailbreaking attempts before the core LLM processes them.

How Model Armor can help you: Model Armor specifically targets and mitigates sophisticated jailbreak attempts by continuously monitoring the model's input-output chain. It uses a specialized LLM-based detector to identify patterns indicative of known jailbreak techniques (e.g., role-playing, preambles) and intercepts the malicious query, protecting the integrity of the AI agent's safety guardrails.

Sensitive data leakage

Model Armor mitigates the risk of leaking sensitive data like intellectual property (IP) and personally identifiable information (PII) in prompts or responses.

Sensitive data in prompts
Risk: User input (prompt) containing sensitive data that should not be processed or stored by the LLM.

How you can mitigate this risk: Implement an input filtering mechanism to scan and remove or obscure sensitive data.

How Model Armor can help you: Model Armor uses the Cloud Data Loss Prevention service to scan all incoming user prompts for defined sensitive data types (e.g., credit card numbers and email addresses). It can be configured to automatically mask, tokenize, or redact this data in real-time before it's processed by the LLM, protecting the underlying data from exposure during the session.


sensitive data in responces
Risk: An LLM may inadvertently generate and reveal sensitive data in its response, which is known as unintended disclosure.

How you can mitigate this risk: Implement an output filtering mechanism to scan the LLM's generated response for sensitive data and mask or redact the data before the final response is delivered to the user.

How Model Armor can help you: Model Armor scans the LLM-generated responses before they are returned to the user. If the response contains sensitive data, Model Armor blocks the response or redacts the sensitive data, ensuring the final output presented to the end-user adheres to compliance and privacy standards.

Content safety

The risk: LLM outputs can be unpredictable and potentially harmful, so they need to be reviewed.

How you can mitigate this risk: To utilize this technology safely and responsibly, it is also important to consider other risks specific to your use case, users, and business context in addition to built-in technical safeguards.

We recommend taking the following steps:

1
Assess your application's security risks.

2
Perform safety testing appropriate to your use case.

3
Configure safety filters if required.

4
Solicit user feedback and monitor content. 

You can use existing tooling for safety filtering. The Gemini API, for example, provides adjustable controls over content generation across harm dimensions like harassment, hate speech, and dangerous content through its safety settings(opens in a new tab).

How Model Armor mitigates this risk: Model Armor serves as another layer of defense to filter content against safety categories, such as dangerous content, ensuring responsible AI outputs. Model Armor leverages a pre-trained safety classifier which analyzes the semantic meaning and context of both the prompt and the response against a configurable set of safety categories and thresholds. If a response from the model exceeds the risk threshold for a given category, Model Armor automatically blocks the response or returns a customized safety message.

## Authentication and authorization for AI Agents

Imagine your AI Agent is a new employee. Before they can start working (e.g., retrieving data, calling an external API, or saving a file), they need proper credentials and permissions. If you give them too much access, it creates a security risk. If you give them too little, they can't do their job.

This lesson explores verifying credentials and managing permissions for AI Agents in Google Cloud to control what they can and cannot do after deployment.


### Authentication vs. authorization

The security of AI Agents in Google Cloud relies on a dual-faceted access control system, and every access request made by your agent involves these two distinct security steps:

Authentication (AuthN): Who are you? This is the process of verifying the agent's identity using its credentials (the Service Account, API Key, or OAuth Client ID). Once verified, the agent is considered a known "Principal."

Authorization (AuthZ): What are you allowed to do? This is the process of checking the permissions (Roles) granted to that Principal. IAM determines if the verified agent is authorized to perform the requested action (e.g., storage.objects.get).

Service accounts
Authorization for Google Cloud is primarily handled by Identity and Access Management (IAM). IAM offers granular control by principal and by resource. When an agent is deployed via Gemini platform, it needs a core identity (the principal) that Google Cloud can track and grant roles to. A deployed agent runs using either a default or custom service account.

The default identity is called AI Platform Reasoning Engine Service Agent and it is a Google-managed service account automatically created for your project. It is automatically assigned the roles/aiplatform.reasoningEngineServiceAgent role, which contains the standard permissions necessary for basic agent operation.

You can also choose to deploy an agent with a custom service account that you created and manage. A custom account allows for much tighter control using the principle of least privilege. You only grant the specific roles that your agent needs, reducing the attack surface.

Agent Identity

Service accounts are often shared by several workloads, so it's hard to limit what one agent can do or trace which agent took an action. Agent Identity fixes this by giving each agent its own identity.

•
Automatic: Agents deployed to agent runtime get an identity automatically, and it lasts only as long as the agent does.

•
Least privilege: Each identity is an IAM principal, so you grant it only the roles that agent needs. Audit logs show which agent did what.

•
Secure by design: Agent identities can't be impersonated, don't use long-lived keys, and their tokens only work from the agent's trusted runtime.

Authentication methods

AI Agents often need to access different resources, which may require different methods of authentication.

Authentication method

Use case

Description

Service account

Accessing Google Cloud resources (e.g., Cloud Storage, BigQuery, and other Gemini platform services).

The deployed agent's core service account identity is used. The account must have the necessary IAM roles granted at the project or resource level.

API keys

Sending requests to external endpoints like APIs.

Used when the external service requires an API key, which must be secured, often via Secret Manager.

OAuth Client ID

Handling user accounts, login, or authorization for the agent's end-users.

This method requires the agent to request and receive explicit consent from the end-user (e.g., "Allow Agent X to access your calendar").

Granting and revoking permissions

Since authorization relies on the roles assigned to the agent's service account principal, managing access is done entirely through assigning or removing IAM roles. This process ensures the agent only has the necessary permissions.

You have two primary options for managing these assignments. You can use the Google Cloud console for one-off changes, but the gcloud Command Line Interface (CLI) is recommended for programmatic or bulk role management.


## Deploying and managing AI Agents in production

Successfully moving an AI Agent from a prototype to a production environment requires a robust, scalable, and secure infrastructure. This lesson explores Google Cloud's comprehensive offerings and tools to manage the full lifecycle of your agents, from initial deployment to continuous monitoring and scaling.

Deployment and infrastructure
The choice of hosting platform depends on your agent's complexity, language, and required level of management.

Agent runtime
Deploying ADK agents to agent runtime gives you a fully managed path to production, with the following features:

Managed service: This is a fully managed runtime environment specifically optimized for agent workloads. It handles infrastructure, scaling, and integrated memory/session management automatically.

Simplified deployment: Developers can typically deploy their agents with a single Command Line Interface (CLI) action, significantly accelerating the path from development to live service.

Security and interoperability: It natively supports standards like the Agent-to-Agent (A2A) protocol for secure collaboration between different agents and includes built-in security features.

Agent runtime provides a managed execution and governance layer to securely deploy, scale, and operate custom and pre-built AI agents for automated workflows.


Cloud Run
For highly customized agents or those requiring a specific execution environment, Cloud Run is the recommended serverless container platform.

Flexibility: It allows you to package your agent and all its dependencies into a container, offering maximum control over the runtime environment (including CPU/GPU allocation).

Autoscaling: Cloud Run scales automatically and rapidly, often down to zero when not in use (pay-per-use pricing), making it highly cost-efficient for variable traffic.

Exposition: Cloud Run is ideal for exposing agents via multiple mechanisms—as a web UI, a REST API endpoint, or through A2A communication.


Google Kubernetes Engine (GKE)
GKE is a container orchestration platform that's ideal for running many instances of an AI agent simultaneously. GKE provides the necessary control and scaling for complex AI workloads:

Specialized hardware support: GKE is designed for deploying sophisticated, high-performance AI agents and their underlying models. It's ideal for users who require maximum control, specialized hardware, and a production-grade orchestration ecosystem.

Full customization and orchestration: GKE offers the entire Kubernetes feature set, giving you fine-grained control over networking, storage, security, and the distribution of complex, multi-component agent architectures.

Advanced scaling: Beyond basic scaling, GKE provides AI-aware autoscaling features like the GKE Inference Gateway and custom Horizontal Pod Autoscalers (HPA). This allows for optimized resource use, lower tail latency, and high throughput for demanding, variable traffic loads.

Production Readiness: GKE ensures production stability through integrated security, detailed observability, and compatibility with MLOps pipelines.


Compute Engine
Compute Engine provides Infrastructure-as-a-Service (IaaS), offering highly customizable virtual machines (VMs). It represents the lowest level of abstraction among Google Cloud compute options, giving you the most control over the underlying environment.

Customization: You can use Compute Engine when your AI agent has rigid, highly specific operating system, kernel, or networking requirements that cannot be met by managed services like Cloud Run or GKE.

Legacy workload support: It is the ideal choice for migrating existing AI systems or legacy applications that require a specific OS or licensed software to run alongside the agent.

Persistent services: Compute Engine VMs are well-suited for agents that are long-running, stateful, and require continuous, predictable resource allocation rather than the elastic, scale-to-zero nature of serverless platforms.

Management overhead: The trade-off for the customization and control is full responsibility for managing the VM, including the operating system, patching, scaling, security, and networking configuration. It requires the highest operational overhead.


Managed deployments for Conversational Agents and CX Agent Studio
Agents built with Conversational Agents or CX Agent Studio run on a fully managed, serverless platform.

Environments and versioning: You can snapshot agent versions and publish them to isolated environments (such as development, staging, and production) directly from the console.

Autoscaling: Google Cloud automatically handles all underlying compute scaling and traffic spikes without manual configuration.

Channel integration: You can expose your agent to end users immediately using built-in integrations—such as embedding Dialogflow CX Messenger into a webpage, or connecting to telephony and messaging platforms.

Security and access control
Production environments require strict control over who can access the agent, and what external systems the agent can interact with.

Security focus

Google Cloud tool/feature

Purpose in agent security

Identity and authorization

Identity and Access Management (IAM)

Ensures only authorized human users can interact with the agent (e.g., via a secured web UI) and grants the agent itself a service account with the minimum necessary permissions for its tools (principle of least privilege).

Data perimeter

VPC Service Controls

Creates a secure perimeter around sensitive Google Cloud resources (like data stores and vector databases) to prevent unauthorized movement of data, directly mitigating the risk of data exfiltration.

Tool permissions

Scoped credentials and service accounts

The agent's identity is used to call external APIs, ensuring that its access to a database or a file system is constrained to exactly what is needed for the task at hand.

Monitoring
Observability is important for diagnosing performance bottlenecks, auditing security events, and tracking business value.

•
Logging: Cloud Logging is used to capture comprehensive, structured logs of every agent interaction, tool invocation, and error. This supports the agent observability principle.

•
Tracing: Cloud Trace helps visualize the end-to-end latency of a conversation, breaking down time spent in LLM calls, tool executions (webhooks), and memory retrieval, allowing you to quickly find and fix bottlenecks.

•
Metrics: Cloud Monitoring tracks key operational metrics such as QPS (queries per second), error rates, and average latency.

•
Agent-specific metrics: Platforms like Conversational Agents provide specialized analytics for AI performance, tracking metrics like escalation rates, conversation outcomes, and tool failure rates.

Lifecycle management

Agents are constantly evolving and a clear process for updates ensures reliability.

Versioning
Use the built-in versioning capabilities with Cloud Run or agent runtime to snapshot your agent's code, models, and configuration at stable points.

Environments 
Deploy new agent versions to staging or test environments first, allowing your internal teams and red teams to validate behavior and security before pushing to production.

Rollbacks
Maintain a quick, reliable path to roll back to a previously stable version in case a new deployment introduces unforeseen errors or security regressions. This is critical due to the non-deterministic nature of AI model behavior.


