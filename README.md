# multi-agent-research-system
An observable multi-agent AI system built with Lang Graph, featuring intelligent routing, research and weather agents, response synthesis, tool calling, and LangSmith tracing for performance and quality evaluation.


## Overview

This project demonstrates the design and implementation of a multi-agent AI system in which user requests are dynamically routed to specialized agents based on their intent.

The system consists of four primary components:

1. **Router** - analyzes the user request and determines the appropriate execution path.
2. **Research Agent** - handles requests requiring web research and external information.
3. **Weather Agent** - handles requests requiring current weather information.
4. **Synthesis Component** - combines outputs from specialized agents into a coherent final response.

The system uses **LangGraph** for orchestration and state management and **LangSmith** for end-to-end tracing, observability, debugging, and performance analysis.

## Architecture

```
                    User Query
                        |
                        v
                    +--------+
                    | Router |
                    +---+----+
                        |
            +-----------+-----------+
            |           |           |
            v           v           v
         Research    Weather       Both
            |           |           |
            |           |       Research
            |           |           |
            |           |        Weather
            |           |           |
            +-----------+-----------+
                        |
                        v
                  +-----------+
                  | Synthesis |
                  +-----+-----+
                        |
                        v
                   Final Answer
```

## Routing Strategy

The Router classifies each user request into one of three routes:

| Route | Purpose |
|---|---|
| `research` | Requests requiring web research or external information |
| `weather` | Requests requiring current weather information |
| `both` | Requests requiring both research and weather capabilities |

Structured output validation is used to constrain routing decisions to supported execution paths.

## Multi-Agent Workflow

### 1. Router

The Router acts as the control-plane component of the system.

Its responsibility is to analyze the user request and determine whether it requires:

- Research
- Weather information
- Both capabilities

The Router performs classification only and does not directly execute research or weather tools.

### 2. Research Agent

The Research Agent handles information-seeking requests requiring external research.

The agent can invoke the configured web-search tool to obtain relevant information before producing its result.

### 3. Weather Agent

The Weather Agent handles requests requiring current weather information.

It invokes the weather tool using a validated structured input.

### 4. Synthesis

The Synthesis component receives the results produced by the specialized agents and generates a unified final response.

For combined requests, the execution flow is:

`Router -> Research -> Weather -> Synthesis`

## Structured Validation

Pydantic models are used to define and validate structured inputs and outputs.

This includes structured contracts for:

- Router decisions
- Search-tool inputs
- Weather-tool inputs

Structured validation reduces ambiguity between agents, tools, and graph-routing logic.

## Observability with LangSmith

The project is instrumented with LangSmith to provide visibility into multi-agent execution.

Tracing is used to inspect:

- End-to-end execution flow
- Router decisions
- LLM invocations
- Agent execution
- Tool calls
- Structured outputs
- Node-level latency
- Errors and failures
- Final response generation

A typical traced execution follows:

```
multi_agent_request
|
+-- router
|
+-- research
|
+-- weather
|
+-- synthesis
```

Detailed trace screenshots and analysis are available in:

```docs/langsmith/```

## Evaluation Strategy

The project is designed to evaluate both deterministic software behavior and probabilistic AI behavior.

Key evaluation areas include:

- Routing accuracy
- Agent execution correctness
- Tool-selection correctness
- Research relevance
- Weather-result correctness
- Response completeness
- Groundedness
- End-to-end latency
- Failure behavior
- Reliability across different query categories

LangSmith trace evidence is used together with QA evaluation criteria to analyze system behavior.

## Example Query

`
What is the current weather in Spain? And tell me about Banco de Sabadell Spain.
``

Expected Router decision:

`
both
``

Expected execution:

```
Router
  |
  v
Research Agent
  |
  v
Weather Agent
  |
  v
Synthesis
  |
  v
Final Answer
```

## Technology Stack

- Python
- LangChain
- LangGraph
- LangSmith
- Groq-hosted LLM
- Pydantic
- Web Search
- Weather API / Weather Tool


## Project Status

The core multi-agent workflow is implemented.

Current work focuses on:

- Component-level LangSmith trace analysis
- Router evaluation
- Research Agent evaluation
- Weather Agent evaluation
- Synthesis evaluation
- End-to-end quality evaluation
- Reliability and performance testing

## Future Improvements

Planned improvements include:

- Larger automated evaluation datasets
- Routing confusion-matrix analysis
- Automated LangSmith evaluators
- P50/P95/P99 latency monitoring
- Token and cost analysis
- Failure and retry testing
- Additional specialized agents
- Expanded automated regression testing
