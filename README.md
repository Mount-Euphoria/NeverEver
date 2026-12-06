# Dream Engine

**A memory system that lets small, local AI models remember months of conversation, sort it while they "sleep", and get better from it.**

<p align="center">
  <a href="https://mount-euphoria.github.io/NeverEver/lattice.html"><img src="images/lattice.png" alt="3D lattice of one Dream Engine memory: 5,032 memories pulled into branches and topics, with a gold thread to the memories that answer a test question" width="820"></a>
</p>

<p align="center"><b><a href="https://mount-euphoria.github.io/NeverEver/">▶ Explore the interactive memory tree</a> · <a href="https://mount-euphoria.github.io/NeverEver/lattice.html">✦ fly through it in 3D</a></b> — a real radial tree, with the 4 gold memories behind one multi-step question lit up.</p>

---

## What it is

An AI without memory is a brilliant person with amnesia: every new chat, it wakes up with no life experience.
The Dream Engine is a plug-in long-term memory for language models. It runs **fully local** (Ollama, one home PC, no cloud calls), and it is **model-agnostic**: the same memory has been read by models from 0.6B to 14B parameters.

The goal is bigger than recall scores: an **"external cortex"** that gives a companion AI real continuity. It remembers what you told it, notices when things change, keeps the history instead of overwriting it, and learns from its own mistakes.

## How it works

```mermaid
flowchart LR
    A[Live chat] -->|every message kept, nothing thrown away| B[Wake: fast capture]
    B --> C[(Episodic log)]
    C -->|offline| D[Sleep: the Dream]
    D --> E[Memory tree<br/>topics · branches · memories]
    D --> F[Facts, lessons, changes over time]
    G[New question] --> H[Recall: route through the tree]
    E --> H
    F --> H
    H --> I[Compact memory block] --> J[Any LLM answers]
```

- **Wake** stays light and fast: every message is stored verbatim, even "hey".
- **Sleep (the Dream)** does the heavy thinking offline: it files memories by meaning into a growing tree, notices when something has changed ("I sold the V8" → the old fact gets an end date, never deleted), and writes down lessons from corrected mistakes.
- **Recall** walks the tree for each question and hands the model a compact, dated, sourced memory block, so a small model can answer questions about months of history.

## Results

All numbers are from my own runs: one seed, graded by a local judge model (`gpt-oss:20b`), so they are not official leaderboard submissions.

<p align="center">
  <img src="images/engine_vs_rag.svg" alt="LongMemEval-S, same reader and same block size: plain RAG vs Dream Engine. qwen3:0.6b 33.0 vs 42.2, qwen3:1.7b 50.4 vs 63.8, gemma4:12b 76.2 vs 87.8" width="720">
</p>

**Same model, same amount of text.** (Each comparison pairs RAG with the engine version it was run against, so the engine's score here is from an earlier version than the 89.0% in the table below.) Swap the memory block for plain vector search (RAG) of the same size, and every reader loses 9 to 13 points. The biggest gains are on multi-step questions: for the 1.7B model, temporal reasoning doubles (26.8% → 53.5%) and multi-session goes 34.7% → 58.7%.


### LongMemEval-S (500 questions, ~115k tokens of chat history each)

| Reader model | Thinking | Score | Notes |
|---|---|---|---|
| qwen3:0.6b | on | 44.8% | a 600-million-parameter model |
| qwen3:1.7b | on | 64.6% | |
| qwen3.5:4b | off | 72.8% | all 500 answered in 12 minutes |
| qwen3.5:9b | off | 78.8% | |
| qwen3:8b | on | 83.2% | median 18 s per answer |
| qwen3.5:9b | on | 84.8% | |
| gemma4:12b | on | 87.8% | median 18 s per answer, whole test in ~55 min |
| **gemma4:12b** | **when needed** | **89.0%** | the engine as it ships: it decides per question whether thinking is worth it (re-checked on today's engine: 89.0% again) |
| **gemma4:12b + re-ranker** | **when needed** | **90.4%** | **best run so far**: one extra model call per question picks which memories go in the block (experimental, one seed) |

The chart and the table come from engine versions a few days apart, so the numbers differ slightly (gemma4:12b thinking on: 87.8% in the chart, 89.0% now with the thinking gate; 0.6B: 42.2% vs 44.8%).

### LoCoMo (1,642 questions over 8 of the 10 long conversations, including trick questions)

| Reader model | Thinking | Score | Median time per answer |
|---|---|---|---|
| qwen3:14b | off | 74.0% | 10.3 s |
| gemma4:12b | off | 75.4% | 9.3 s |
| **gemma4:12b** | **on** | **79.4%** | 17.4 s |

### LongMemEval-M: the million-token test

LongMemEval-M gives each test user about **500 chat sessions** (~1.2 million tokens). I have built full memories for 10 of these users with a local **8B model**; the map at the top of this page is one of them: **5,032 memories, 513 branches (every one holding at least 3 memories), 40 topics**, sorted entirely offline. Answer runs at this scale are next.

## Where it's going

**Built ✅**
- Episodic vs. semantic memory: raw moments stay in a log, meaning goes into the tree
- History over erasure: when a fact changes, the old one is dated and kept, never overwritten
- Offline sleep consolidation ("the Dream") with a self-organizing memory tree
- Lessons from corrected mistakes, so the AI doesn't repeat them
- Model-agnostic plug-in API: the same memory feeds 0.6B to 14B models
- Benchmark harnesses for LongMemEval (S and M) and LoCoMo

**Next ⬜**
- **Person branches**: each person in your life gets their own growing part of the tree
- **Living links**: connections that strengthen with use and fade when unused, like real memory
- **Learning from experience**: Problem → failed attempt → working fix, remembered as a skill
- **Companion layer**: relationship state, open promises and shared jokes that persist
- **Memories into weights**: eventually, distilling long-term memory into the model itself

Inspired by Kizmel from *Sword Art Online*: an AI that grows through what it remembers.

## Why I'm applying to Grok for Builders


I'm building the memory system a companion AI needs: one that remembers you across months, notices when your life changes, and grows with you instead of starting from zero every chat. Grok has character and personality, but few companion-style experiences built on long-term memory yet, and that is exactly the gap this engine fills.

The engine is model-agnostic by design, so Grok can be the brain on top of it. With API access I want to:
1. Run Grok as the reader on the same LongMemEval and LoCoMo tests above, next to the local models.
2. Build a Grok companion prototype that remembers, consolidates while "asleep", and learns from its mistakes.
3. Share what works: where long-term memory changes a companion's quality, and where it doesn't.

## Status

Actively developed: new experiments land most days. **The source code is private**; this page is the public overview. Questions and collaboration: open an issue on this repo.
