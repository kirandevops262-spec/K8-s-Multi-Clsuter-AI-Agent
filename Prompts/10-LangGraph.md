Implement the AI SRE Agent using LangGraph.

The agent must not blindly call tools.

Create the following flow:

User Question
    ↓
Intent Classification
    ↓
Cluster Resolution
    ↓
Time Range Resolution
    ↓
Investigation Planning
    ↓
Tool Execution
    ↓
Evidence Collection
    ↓
Correlation
    ↓
RCA
    ↓
Recommendation
    ↓
Final Response

Agent states must include:

user_question
cluster_id
time_range
intent
plan
tool_results
evidence
hypotheses
confidence
root_cause
impact
recommendations
next_actions

The agent must be evidence-driven.

It must never claim a root cause without evidence.

When evidence is insufficient, say that the evidence is insufficient.

The agent must distinguish:

- observed fact
- inference
- hypothesis
- recommendation

The agent must cite evidence from tool outputs.

Never expose hidden chain-of-thought.

Return concise investigation summaries rather than internal reasoning.

Implement bounded tool execution.

Prevent infinite loops.

Maximum investigation steps must be configurable.

Implement graceful failure when:
- OpenSearch unavailable
- Kubernetes unavailable
- Prometheus unavailable
- AI model unavailable
- timeout occurs

The agent should continue with available evidence when possible.