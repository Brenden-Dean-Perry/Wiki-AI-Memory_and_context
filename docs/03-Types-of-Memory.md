# Types of Memory

[← AI Memory and Context](../README.md) | [Previous: Context and the Context Window](02-Context-and-the-Context-Window.md) | [Next: Context Management Strategies →](04-Context-Management-Strategies.md)

> **In short:** the two most useful distinctions are how long a memory lasts (this conversation, or beyond it) and what it holds (facts, events, or instructions).

There is no single official list of memory types. People classify memory by asking different questions, and one piece of information gets a label from each. This page covers the four most useful questions:

| Question | Categories |
| --- | --- |
| [How long does it last?](#1-how-long-does-it-last) | Short-term, long-term |
| [What kind of knowledge is it?](#2-what-kind-of-knowledge-is-it) | Semantic, episodic, procedural |
| [Where does it live?](#3-where-does-it-live) | In the model, in the context, in external storage |
| [Who decides to save it?](#4-who-decides-to-save-it) | The user, the application, the model |

For example, "Maya is allergic to peanuts", saved to a database by a model that noticed it, is long-term, semantic, external, and saved by the model. If those words are new, don't worry. Each is explained below.

## 1. How long does it last?

- **Short-term memory** covers one session. It is typically the conversation history plus the progress of the current task.
- **Long-term memory** is available across sessions.

> **A likely misunderstanding:** short-term memory isn't the same as the context window. A long conversation can have 500 messages in short-term memory, all saved in a database, while the current context holds a summary and the last 20.

| Type | Pros | Cons |
| --- | --- | --- |
| Short-term | Complete and accurate; simple to build | Outgrows the window; ends with the session |
| Long-term | Continuity and personalization | Can go stale or conflict; brings privacy duties |

## 2. What kind of knowledge is it?

These names come from psychology. The [CoALA paper](https://arxiv.org/abs/2309.02427) applied them to language agents, and many frameworks now use them.

| Type | What it holds | For a person | For an AI application | Common storage |
| --- | --- | --- | --- | --- |
| **Semantic** | Facts | Knowing the capital of France | "The project uses PostgreSQL" | A user profile, a searchable database of facts |
| **Episodic** | Experiences | Remembering your first day at work | "Last Tuesday's deploy failed because of a missing key" | Event log, past transcripts |
| **Procedural** | How to do things | Riding a bike | "To release: run tests, tag, then push" | System prompt, instruction files, code |

A quick test: semantic answers *what is true?*, episodic answers *what happened?*, and procedural answers *how do I do it?*

The types feed each other. Several similar episodes can be generalized into a fact, and a repeated success can become a procedure:

```mermaid
flowchart LR
    E1["Episode: deploy failed,<br/>key missing"] --> S["Fact: deploys need<br/>the API key set"]
    E2["Episode: deploy failed<br/>again, key missing"] --> S
    S --> P["Procedure: check the key<br/>before every deploy"]
```

| Type | Pros | Cons |
| --- | --- | --- |
| Semantic | Compact and widely useful | Needs updating when facts change; loses the circumstances |
| Episodic | Keeps detail and evidence; good source of examples | Grows quickly; one bad episode can mislead |
| Procedural | Improves behavior directly | A wrong instruction affects every later task, so changes need care |

## 3. Where does it live?

This question determines how the model gets the information.

```mermaid
flowchart TB
    P["Parametric memory<br/>in the model's weights<br/>set by training"] --> LLM["LLM"]
    W["Working memory<br/>in the context window<br/>exists for one request"] --> LLM
    X[("External memory<br/>files, databases<br/>lasts until deleted")] -->|"must be loaded first"| W
```

- **Parametric memory** is what training stored in the weights (also called parameters). It is why a model knows that Paris is in France without being told.
- **Working memory** is the current context.
- **External memory** is anything stored outside the model. It is only useful once loaded into the context.

Think of a student in an exam. Parametric memory is what they learned beforehand, working memory is the page on the desk, and external memory is the library down the hall. A library book helps only after someone brings it to the desk.

Programmers often compare the context window to a computer's RAM (fast and limited) and external memory to its disk (large, but data must be loaded first). The [MemGPT paper](https://arxiv.org/abs/2310.08560) built on this comparison. It lets the model move data in and out of the context, much as an operating system moves data between RAM and disk.

| Type | Pros | Cons |
| --- | --- | --- |
| Parametric | Always available, uses no context space | Can't easily be updated, inspected, or deleted; has a cutoff date; can be wrong without warning |
| Working | The model uses it directly; easy to change and inspect | Limited, costs tokens on every request, gone afterward |
| External | Practically unlimited; can be updated, audited, and deleted | Needs a retrieval step, which can miss or return the wrong thing |

**What about fine-tuning?** **Fine-tuning** is extra training that changes the weights. It is a good way to teach a style or a skill, but a poor way to store changing facts. Each update needs another training run, and you can't reliably delete a single fact.

## 4. Who decides to save it?

| Writer | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **The user** | Writes instructions or says "remember this" | Accurate and intended | Takes effort; people forget to do it |
| **The application** | Code saves at fixed points, such as after each turn | Predictable | Saves without judgment |
| **The model** | Calls a memory tool when something seems worth keeping | Adapts, little effort | May save trivia, miss key facts, or save something false |

Timing matters as well. Saving **during the conversation** makes a memory available at once, but adds delay. Saving **in the background** afterward keeps responses fast and lets a job review the whole session, but the memory isn't ready right away.

## How it loads: always or on demand

One more distinction matters in practice, because it determines cost.

- **Always loaded** memory is in every request. It is dependable, and it uses tokens even when irrelevant. Keep it small.
- **On-demand** memory is loaded when a search, a rule, or the model decides it is needed. It scales, but the system can fail to load it.

A common design uses both: a short, always-loaded **index** that says what exists, plus detailed files opened when needed. It is like reading a table of contents rather than the whole book. You will see this again in [The .claude Folder](08-The-Claude-Folder.md).

## Key points

- One memory can be described by location, duration, kind of knowledge, and writer.
- External memory has to be loaded into the context before it can help.
- Semantic is what is true, episodic is what happened, and procedural is how to do it.
- Keep always-loaded memory small, and load the rest on demand.
