# Agents 101

## What is an Agent?

An **agent** is something that senses its environment and takes actions to achieve a goal. Think of it like learning to ride a bicycle - you observe your surroundings, take actions, and learn from the results.

## From Reinforcement Learning to Modern AI Agents

In Reinforcement Learning, an Agent is an entity that can perceive the world and take actions to reach a goal, continuously improving its behavior based on feedback from the environment.

## Core Concepts

When it comes to the agent domain, there are a few important concepts that we should be aware of:

1. **Agent**: the entity that perceives the environment and does actions based on a learned policy to achieve a goal.

2. **Actions**: Things that the agent can do or the capabilities of the agent.

3. **State**: current observation that the agent perceived.

4. **Policy**: Nature/behavior of the agent. I.e how the agent take decisions (on a particular observed state what action to do). Think of it as a global function that maps current state to an action. `π(a|s) : given the state what action to do`. Here, `a` is action, `s` is state and `π` is the policy function.

5. **Value**: Value of being in a certain state and doing a particular action to reach the goal. 

6. **Environment**: The environment where the agent perceives and acts upon. 

7. **Reward**: immediate signal that the agent receives after doing an action (can be a positive one or a negative. I.e a reward or a punishment).

## The Markov Property

One fundamental assumption in traditional RL is the **Markov Property**: **"The future depends ONLY on the present, not on the past."**

This means if you know the current state, you have all the information needed to decide the next action. The agent doesn't need to remember its entire history.

**Example**: In chess, you only need to see the current board position to make your next move - not the sequence of moves that led to it.

**Why it matters**: This simplifies the problem and makes learning tractable. The agent only needs to track the current state, not infinite history.

## Moving to LLM-Based Agentic Frameworks

Today's modern agentic frameworks (like LangGraph, CrewAI, AutoGen, etc.) use **Large Language Models (LLMs) as the "brain"** of the agent. These frameworks represent a significant shift from traditional RL agents.

**Important Note**: Most of these LLM-based frameworks **do not respect the Markov Property**. They often rely on conversation history, memory systems, and context from previous interactions to make decisions. The past matters significantly in these systems.

---

## Mastering Any Agentic Framework: Key Questions

To truly understand and master any particular agentic framework, you should be able to answer the following questions:

### Fundamentals

1. **Core Concepts & Terminology**: What is an agent in this framework? Any special terminologies used to refer to agents, components, or workflows?

2. **Agent Types & Roles**: Does the framework support different types of agents (e.g., worker, supervisor, specialist)? What roles can agents play?

3. **Creating Agents**: How to create an agent? What are the basic building blocks and configuration options?

4. **Visualization**: Does this framework have any mechanism to visualize the agents? If so, how?

5. **Concept Mapping**: How do the above-mentioned RL agent concepts map to concepts in this framework? Any special terms used to denote those concepts?

### Core Patterns

6. **Hello World**: A simple Hello World application - the most basic agent that works?

7. **RAG Application**: Step-by-step implementation of a RAG (Retrieval-Augmented Generation) application using this framework?

8. **Memory & State**: Is there a way to retain memory? I.e., past states? If so, how? What are the different types of memory available?

9. **Tool Usage**: How to implement tool usage? Provide two to three examples with different types of tools (API calls, database queries, file operations, etc.)?

### Advanced Architectures

10. **Multi-Agent Collaboration**: How to compose agents into crews/teams/graphs that collaborate on a task? Provide two real-world examples with ground-level explanations?

11. **Orchestration Patterns**: Instead of one big agent, how to implement orchestrators like supervisors, planners, hierarchies, and explicit graph flows (branching, loops, backtracking) that help map real business flows, not just linear chats? Example?

12. **Human-in-the-Loop (HITL)**: How to implement Human-in-the-loop scenarios? An example where the agent pauses and waits for human approval or input?

13. **Quality & Validation**: How to add content moderation/validation checks and "quality loops" (self-reflection, critics, constraints)? An example?

### Production & Enterprise Concerns

14. **Observability & Debugging**: How to implement logging/telemetry and run traces so that we can inspect agent decisions and tool calls? An example?

15. **Retryability & Robustness**: How to implement patterns like retries, timeouts, cancellation, resumability, and durable execution for long-running tasks? Examples?

16. **Model & Platform Flexibility**: How to implement model-agnostic adapters and cross-runtime support? Can I switch between OpenAI, Anthropic, local models, etc.? Examples?

17. **Streaming Responses**: How to implement streaming for better user experience? How to stream intermediate results and final outputs?

18. **Cost Management & Optimization**: How to track and optimize LLM API costs? Does the framework provide built-in token counting, cost estimation, or budget limits?

19. **Testing Strategies**: How to unit test and integration test agents? How to mock tool calls and LLM responses for deterministic testing?

20. **Security & Safety**: How to handle sensitive data (PII, credentials)? How to prevent prompt injection attacks? How to sandbox tool execution?

