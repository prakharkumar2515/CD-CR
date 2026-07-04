# CDCR Research Paper Notes & Structural Framework

**Title**: *CDCR: A Capability-Driven Cognitive Runtime for Adaptive Execution of LLM Workflows*

---

## 1. Addressing the Five Core Research Questions

A high-impact systems paper must offer a convincing narrative. Below is the conceptual breakdown of how CDCR addresses the five fundamental questions.

```mermaid
graph TD
    A[Why current agents fail?] -->|Context Pollution & Static DAGs| B[What is the new model?]
    B -->|Decoupled Workspace, Capabilities, Contexts, Runtime| C[How does CDCR work?]
    C -->|Profile -> Plan -> Compile -> Execute -> Mutate -> Synthesize| D[Why does it perform better?]
    D -->|Token efficiency, dynamic path correction, model selection| E[Does it actually perform better?]
    E -->|Evaluation: Lower latency, cost, and high robustness| F[Publishable Systems Paper]
```

### Q1: Why are current agent-centric architectures insufficient?
*   **The "Agent" Fallacy**: Current frameworks (e.g., AutoGen, CrewAI) treat "Agents" as anthropomorphic, persistent entities with static identities (e.g., "Developer", "Tester"). This couples the *actor* with the *state* and the *tools*.
*   **Context Pollution & Attention Decay**: As persistent agents chat or run loops, their history grows monotonically. This pollutes the context window, causing the LLM to lose focus ("lost in the middle") and increasing token costs exponentially.
*   **Static Execution Graphs**: Frameworks like LangGraph use static directed graphs. If an execution path fails or encounters unexpected requirements (e.g., discovering a missing library or needing an architectural change), the graph cannot adapt its structure dynamically without manual intervention.
*   **Monolithic Reasoning**: Current designs force a single LLM configuration (or a static team) to handle all aspects of a task, regardless of complexity, leading to massive resource waste on simple tasks or failure on complex ones.

### Q2: What is the new execution model?
*   **The Capability-Driven Cognitive Runtime (CDCR)** model.
*   **Decoupled Primitives**: It separates execution into four independent, decoupled primitives:
    1.  **Workspace ($W$)**: The long-term, persistent state of the system (code base, configuration, knowledge graph, past decisions).
    2.  **Capability ($C$)**: Reusable, stateless functions, tools, or behavioral profiles (e.g., "Code writing", "Security auditing").
    3.  **Execution Context ($EC$)**: Short-lived, high-density, ephemeral context compiled dynamically for a specific node in the execution graph.
    4.  **Runtime ($R$)**: The execution engine that schedules execution, manages resources, invokes models, and handles feedback.
*   **Ephemeral Composition**: Instead of routing tasks between persistent agents, CDCR routes tasks through a **Dynamic Execution Graph** where each node is an ephemeral *Execution Context* compiled on-the-fly, executed, and immediately garbage collected.

### Q3: How does CDCR work?
CDCR executes a workflow through a structured lifecycle:
1.  **Request & Profiling**: The input is analyzed for intent, complexity, and workspace boundaries.
2.  **Execution Routing**: The request is routed to a Fast Path (Direct LLM), Workspace Mode (simple workspace read/write), or the full Cognitive Runtime.
3.  **Meta Planning & Graph Generation**: For complex tasks, a Meta Planner generates a Directed Acyclic Graph (DAG) representing the task dependencies.
4.  **Capability Resolution**: For each node, the runtime resolves the required capabilities (tools, prompt templates, validation rules).
5.  **Context Delta Compilation**: The Context Compiler builds a minimal execution context by computing the difference (delta) of what the node needs versus what is already in the workspace.
6.  **Optimized Execution**: The scheduler runs nodes (in parallel where possible). The runtime optimizer dynamically selects the model grade (e.g., small/cheap vs. large/powerful) and budget.
7.  **Local & Global Evaluation**: Nodes self-validate. A global evaluator inspects outputs against constraints.
8.  **Dynamic Mutation**: If an evaluation fails or detects new requirements, the runtime mutates the execution graph (e.g., inserts a new validation node, loops back, or branches).
9.  **Synthesis & Extraction**: Successful outputs are merged, long-term knowledge is extracted and saved to the Workspace, and all temporary execution contexts are destroyed.

### Q4: Why should it perform better?
*   **Sub-linear Context Growth**: By compiling minimal "deltas" for each execution node, CDCR keeps LLM prompt sizes small. This dramatically reduces latency, improves LLM reasoning accuracy, and eliminates attention decay.
*   **Cost-Aware Execution Hierarchy (Progressive Mode)**: By routing simple queries away from the heavy cognitive graph to direct/workspace modes, and using cheaper models for intermediate nodes, CDCR optimizes resource utilization.
*   **Self-Healing Workflows**: Dynamic graph mutation allows the runtime to correct errors, run security checks, or pivot on code-generation failures at runtime without restarting or failing the entire task.
*   **Zero Conversation Overhead**: Instead of natural language multi-agent debate (which is highly repetitive and token-intensive), coordination is managed by a structured graph scheduler.

### Q5: Does it actually perform better?
*   *Evaluation Hypotheses*:
    *   **Task Success Rate**: Outperforms existing agentic frameworks (CrewAI, AutoGen, LangGraph) on structured, multi-step tasks (e.g., code refactoring, test generation, schema updates) by resolving edge failures dynamically.
    *   **Token and Dollar Cost Efficiency**: Exhibits a step-function reduction in token consumption (up to $5\times$ fewer input tokens) compared to persistent-agent chat loops, due to context delta compilation and progressive routing.
    *   **Latency vs. Correctness Trade-offs**: Demonstrates optimal execution time on simple tasks (routed directly or via Workspace mode) while preserving high accuracy on complex tasks (routed to Cognitive Runtime).
    *   **Robustness (Mutation Recovery Rate)**: High recovery rates on tasks where initial execution fails, contrasted with static DAG pipelines which crash or loop endlessly.

---

## 2. Fundamental Architectural Principles

These six principles form the philosophical foundation of CDCR, establishing a clear paradigm shift from agentic to runtime systems.

### Principle 1 — Capability over Agent
> [!IMPORTANT]
> **Agents are temporary compositions; capabilities are reusable, persistent primitives.**
*   Instead of defining a static "Security Agent" or "QA Agent," we define `Security Check` and `Test Execution` as capabilities in a global registry.
*   The runtime dynamically resolves and binds these capabilities to execution nodes as needed.

### Principle 2 — Workspace over Memory
> [!IMPORTANT]
> **Persistent knowledge belongs to the workspace, not to execution contexts.**
*   Agent memories typically store a messy mix of project files, tool outputs, and conversational chat logs.
*   CDCR stores all persistent state (code, repository structure, design decisions, domain knowledge) in a structured **Workspace Layer**. Execution contexts are purely stateless and scratchpad-driven.

### Principle 3 — Compile over Instantiate
> [!IMPORTANT]
> **Execution contexts are compiled from capabilities instead of instantiated from predefined agents.**
*   Rather than instantiating a class of agent with permanent properties, we compile an ephemeral *Execution Context* (EC) on-the-fly. The EC contains exactly the files, tools, and constraints required to complete a single task node.

### Principle 4 — Adaptive over Static
> [!IMPORTANT]
> **Execution graphs are mutable during runtime.**
*   The workflow is not a rigid pipeline. The execution graph is a living structure that can expand, contract, or rewrite its edges and nodes based on runtime validation outcomes.

### Principle 5 — Progressive over Monolithic
> [!IMPORTANT]
> **Always execute the least expensive workflow that satisfies the request.**
*   The system profiles requests to prevent overkill, dynamically balancing cost and reasoning performance:
    *   *Direct Mode*: Latency $O(1)$ LLM call, lowest cost. Targeted for deterministic, zero-context tasks (accuracy ceiling $\sim$ LLM baseline).
    *   *Workspace Mode*: Latency $O(1)$ context assembly + $O(1)$ LLM execution. Moderately low cost. Designed for localized files/tasks with structured workspace interactions but no planning complexity.
    *   *Cognitive Runtime*: Latency $O(N)$ due to planning and evaluation loops. High performance, higher cost. Reserved for high-entropy tasks needing multi-step dependencies or self-healing loops.
*   By cascading execution modes, CDCR achieves a Pareto-optimal trade-off where $80\%$ of typical developer queries are executed at $<10\%$ of the cost of running a full cognitive graph.

### Principle 6 — Learn the Runtime
> [!IMPORTANT]
> **Persist not only domain knowledge but also execution knowledge.**
*   The runtime learns from execution trajectories (e.g., which model excelled at a specific capability, what sub-graph mutation resolved a particular compiler error) and updates its optimization policies for future runs.

---

## 3. Four-Part Paper Structure

```
                  ┌───────────────────────────────┐
                  │            PART I             │
                  │            Theory             │
                  │   (Formulation & Principles)   │
                  └───────────────┬───────────────┘
                                  │
                                  ▼
                  ┌───────────────────────────────┐
                  │            PART II            │
                  │         Architecture          │
                  │     (System Design & EC)      │
                  └───────────────┬───────────────┘
                                  │
                                  ▼
                  ┌───────────────────────────────┐
                  │           PART III            │
                  │          Algorithms           │
                  │   (Routing, Delta, Mutation)  │
                  └───────────────┬───────────────┘
                                  │
                                  ▼
                  ┌───────────────────────────────┐
                  │            PART IV            │
                  │   Implementation & Eval     │
                  │    (SWE-bench, Cost, Lat)     │
                  └───────────────────────────────┘
```

### Part I: Theory
*   **Section 1: Abstract & Introduction**: Positioning CDCR as a paradigm shift from agentic frameworks to cognitive runtimes.
*   **Section 2: Fundamental Architectural Principles**: Defining the six core principles.
*   **Section 3: Background & Related Work**: Systematic architectural comparison with AutoGen, CrewAI, LangGraph, Claude Code, Cursor, and Antigravity. Literature review on AI OS, RAG, and planning.
*   **Section 4: Problem Formulation**: Defining the cognitive runtime model mathematically (Workspaces, Capabilities, Tasks, Contexts, Graphs, and Lifecycles).
*   **Section 5: CDCR Execution Model**: The theoretical state machine and stage transitions of a request.

### Part II: Architecture
*   **Section 6: System Architecture**: Detailed component walkthrough (Profiler, Router, Workspace Manager, Planner, Capability Resolver, Context Compiler, Runtime, Evaluator, Knowledge Extractor, Execution Learning).
*   **Section 7: Adaptive Execution Graph**: Deep dive into DAG vs. Mutable graphs, feedback loops, and confidence propagation.
*   **Section 8: Execution Context Compiler**: Mechanics of compiling minimal execution contexts (inputs, delta-compilation algorithm, and output constraints).
*   **Section 9: Runtime Optimizations**: Incremental caching, model routing, parallel execution schedulers, and execution budget policies.

### Part III: Algorithms
*   **Section 10: Core Algorithms**: Formal pseudocode for:
    *   *Algorithm 1*: Request Routing
    *   *Algorithm 2*: Capability Resolution
    *   *Algorithm 3*: Context Delta Compilation
    *   *Algorithm 4*: Execution Graph Scheduling
    *   *Algorithm 5*: Graph Mutation (Feedback-driven)
    *   *Algorithm 6*: Knowledge Extraction
    *   *Algorithm 7*: Execution Learning (Policy update)

### Part IV: Implementation & Evaluation
*   **Section 11: Prototype Implementation**: Software stack, LLMs utilized, vector store integration, sandboxed runtime, and instrumentation.
*   **Section 12: Experimental Evaluation**: Quantitative evaluation comparing CDCR against existing agentic baselines (e.g., AutoGen, CrewAI) on smaller, modular tasks (e.g., unit test generation, file refactoring, API integration). Measures metrics: success rate, latency, token/dollar cost, and recovery rate under induced errors.
*   **Section 13: Case Studies**: Practical walkthroughs in software coding, multi-source research, and system DevOps.
*   **Section 14: Discussion & Future Work**: System limitations, safety boundaries, and token-cost/reasoning trade-offs.
*   **Section 15: Conclusion & References**

---

## 4. Problem Formulation (Mathematical Grounding)

To establish academic rigor, we define CDCR components mathematically.

### Primitives
1.  **Workspace ($W$)**:
    A tuple $W = (K, R_{repo}, D, P)$ where:
    *   $K$: Knowledge Graph representing domain facts and extracted execution insights.
    *   $R_{repo}$: Repository representation (code files, abstract syntax trees, dependencies).
    *   $D$: Decision Log containing historical choices and architecture records.
    *   $P$: User preferences and configuration profiles.

2.  **Capability ($C$)**:
    A set of modular, executable functions $C = \{c_1, c_2, \dots, c_m\}$. Each capability $c_i = (I_i, O_i, T_i, P_{prompt})$ consists of:
    *   $I_i$: Input schema (types, parameters).
    *   $O_i$: Output schema.
    *   $T_i$: A set of bound tools (e.g., filesystem, shell, API tools).
    *   $P_{prompt}$: System instructions/behavioral directives.

3.  **Task ($T$)**:
    A user-defined request $T = (Req, W_{target}, B)$ where $Req$ is the textual goal, $W_{target} \subseteq W$ is the target workspace domain, and $B = (Cost_{max}, Latency_{max})$ is the execution budget constraint.

4.  **Execution Context ($EC$)**:
    An ephemeral execution capsule $EC = (ID, Role, Goal, F, K_{sub}, T_{allowed}, M_{temp}, \tau)$ where:
    *   $F \subset R_{repo}$: The minimal set of relevant files compiled for the task.
    *   $K_{sub} \subset K$: The extracted context-specific knowledge subset.
    *   $T_{allowed} \subseteq T_{bound}$: Authorized tools for this execution step.
    *   $M_{temp}$: A transient scratchpad/working memory.
    *   $\tau \in [0, 1]$: The confidence threshold required for validation.

5.  **Execution Graph ($G$)**:
    A dynamic directed graph $G = (V, E)$ where:
    *   $V = \{v_1, v_2, \dots, v_n\}$: Execution nodes. Each node $v_j$ is mapped to a specific $EC_j$.
    *   $E \subseteq V \times V$: Dependency edges defining the execution order.
    *   $E_{feedback} \subseteq V \times V$: Conditional feedback/mutation edges that are activated based on node evaluation failures.

---

## 5. Conceptualizing Core Algorithms (Part III)

Here are the conceptual flows for the key algorithms that will be detailed as pseudocode in the paper:

### Algorithm 1: Request Routing
*   **Goal**: Route the request $T$ to the most efficient processing mode.
*   **Logic**:
    $$\text{Route}(T) = \begin{cases}
    \text{DirectLLM}, & \text{if } \text{Complexity}(T) < \theta_{simple} \\
    \text{WorkspaceMode}, & \text{if } \text{Complexity}(T) \ge \theta_{simple} \text{ and } \text{RequiresPlanning}(T) = \text{False} \\
    \text{CognitiveRuntime}, & \text{otherwise}
    \end{cases}$$

### Algorithm 2: Capability Resolution
*   **Goal**: Map a task node $v \in V$ to a subset of capabilities $C_{resolved} \subseteq C$.
*   **Logic**: Uses semantic similarity over capability descriptions and structural matching of task input/output requirements to output the minimal capability set necessary to perform the node's task.

### Algorithm 3: Context Delta Compilation
*   **Goal**: Compile a minimal execution context $EC_v$ for node $v$, minimizing token footprint.
*   **Formula**:
    $$EC_{content} = \text{Delta}(W, T_v) = \text{RetrieveRelevant}(R_{repo}, T_v) \cup \text{RetrieveRelevant}(K, T_v) \cup \text{History}_{ancestors}(v)$$
    It applies semantic pruning and source-code tree-shaking to keep the context size sub-linear to the repository size.

### Algorithm 4: Execution Graph Scheduling
*   **Goal**: Schedule and run nodes in $G$ respecting dependencies $E$ and resource limits.
*   **Logic**: Maintains an in-degree queue of ready nodes, executing independent branches in parallel. Tracks budget consumption dynamically to halt execution if $Cost_{current} > Cost_{max}$.

### Algorithm 5: Graph Mutation (Feedback-driven)
*   **Goal**: Mutate $G$ when a node $v$ fails local or global validation.
*   **Logic**:
    $$\text{Mutate}(G, v, \text{Error}) \rightarrow G' = (V', E')$$
    Can perform:
    1.  *Retry*: Re-add $v$ with adjusted execution parameters.
    2.  *Context Refinement*: Recompile $EC_v$ with extra debug files.
    3.  *Node Insertion*: Insert a new correction/cleanup node $v_{new}$ before retrying $v$ (e.g., adding a compiler-fix step).

### Algorithm 6: Knowledge Extraction
*   **Goal**: Extract generalized learning from temporary execution execution logs.
*   **Logic**: Once $G$ completes, runs a compression model over the decision logs and execution trajectory to extract structural facts, configuration findings, or design decisions, appending them to $K_{workspace}$ while discarding raw tool traces.

### Algorithm 7: Execution Learning
*   **Goal**: Update routing, capability mapping, and model selection policies based on execution feedback.
*   **Logic**: Uses reinforcement learning or statistical logging of success rates to adjust routing thresholds $\theta$ and cost/performance coefficients in the Runtime Optimizer.
