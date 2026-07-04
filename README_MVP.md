MVP Architecture

I'd reduce MVP for CDCR to just 7 core components.

                User Request
                      │
                      ▼
             Task Decomposer
                      │
                      ▼
           Capability Resolver (Capability Extraction, Capability Composition)
                      │
                      ▼
          Context Compiler
                      │
                      ▼
          Execution Runtime
                      │
                      ▼
           Result Synthesizer
                      │
                      ▼
             Workspace Update

Component 1 — Workspace

Persistent.

Stores

Repository

Documentation

Architecture

Knowledge

Execution History

Nothing else.

Component 2 — Task Decomposer

Input

Implement OAuth login.

Output

1 Read authentication

2 Modify API

3 Generate tests

You can simply use an LLM prompt.

No fancy planner.

Component 3 — Capability Resolver

Capability Extraction

↓

Capability Composition


This is the novelty.

Input

Generate tests

Output

Capabilities

Python

Pytest

Coverage Analysis

Again

LLM prompt.

Component 4 — Context Compiler ⭐

This is the paper.

Input

Workspace

+

Task

+

Capabilities

Output

Execution Context


Component 5 — Runtime

Very small.

execute(context)

Return result.

Component 6 — Result Synthesizer

Merge outputs.

Return answer.

Done.

Component 7 — Workspace Update

Store

New files

Summary

Architecture changes

MVP Flow
User

↓

Task Decomposer

↓

Capability Extraction

↓

Capability Composition


↓

Context Compiler

↓

LLM

↓

Result

↓

Workspace

One page of code.

Measure

Prompt size
Context size
Tokens
Cost
Latency
Accuracy

Architecture for MVP
                 User Request
                       │
                       ▼
              Task Decomposer
                       │
                       ▼
            Capability Extraction
                       │
                       ▼
            Capability Composition
                       │
                       ▼
         Workspace Knowledge Base
                       │
                       ▼
             Context Compiler
                       │
                       ▼
             LLM Execution Engine
                       │
                       ▼
            Result Synthesizer
                       │
                       ▼
               Workspace Update