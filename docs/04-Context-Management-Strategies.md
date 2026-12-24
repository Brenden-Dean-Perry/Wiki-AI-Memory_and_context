# Context Management Strategies

[← AI Memory and Context](../README.md) | [Previous: Types of Memory](03-Types-of-Memory.md) | [Next: State Management →](05-State-Management.md)

> **In short:** when a context gets too full, you can shorten it, load less, store information elsewhere, or split the work. Removing old tool results is often the best first step.

**Context management** is deciding what stays in the context, and what doesn't, as work goes on. It is a central part of **context engineering**, which also covers choices such as how instructions are written and which tools to offer.

Most techniques fall into four groups. LangChain [popularized a similar list](https://www.langchain.com/blog/context-engineering) as *write, select, compress, and isolate*, so you may see "compress" where this page says "reduce".

| Group | Idea | Techniques on this page |
| --- | --- | --- |
| **Reduce** | Remove or shorten what is there | Truncation, tool-result clearing, compaction |
| **Select** | Load only what is relevant | Retrieval, just-in-time loading |
| **Write** | Keep information outside the context | Structured notes |
| **Isolate** | Split the work across several contexts | Subagents |

## One conversation, used throughout

A coding agent has been working on a bug. Its context holds 9,100 tokens:

| # | Item | Tokens |
| ---: | --- | ---: |
| 1 | System prompt | 300 |
| 2 | User: "Fix the login bug. Don't change the public API." | 50 |
| 3 | Tool result: contents of `auth.cs` | 4,000 |
| 4 | Assistant: "The expiry check uses local time, not UTC." | 100 |
| 5 | Tool result: first test run | 3,000 |
| 6 | Assistant: "Fixed. One test still fails." | 100 |
| 7 | Tool result: second test run | 1,500 |
| 8 | User: "Why does it fail?" | 50 |

Tool results make up 8,500 of the 9,100 tokens. That is typical of agents. Suppose the budget is 3,000 tokens.

## Reduce

### Truncation (sliding window)

**Keep only the most recent messages.** The system prompt always stays. Counting back from the end, items 8, 7, and 6 fit in the 3,000-token budget. Item 5 alone is 3,000 tokens, so it and everything before it are dropped. That leaves 1,950 tokens.

The model loses item 2, which held the goal *and* the rule about the public API. It might now "fix" the test by breaking a rule it can no longer see. Pinning important messages so that they are never dropped reduces this risk.

- **Pros:** simple, fast, and predictable
- **Cons:** old information disappears however important it is
- **Good for:** casual chat, where the recent past matters most

### Tool-result clearing

**Replace old tool results with a short placeholder, and keep everything else.** The agent has already read `auth.cs` and drawn its conclusion (item 4). If it needs the file again, it can open it again.

In this code, each item has a role, a text, and a size:

```csharp
List<Item> context =
[
    new("system",    "You are a coding agent.", 300),
    new("user",      "Fix the login bug. Don't change the public API.", 50),
    new("tool",      "contents of auth.cs", 4000),
    new("assistant", "The expiry check uses local time, not UTC.", 100),
    new("tool",      "first test run", 3000),
    new("assistant", "Fixed. One test still fails.", 100),
    new("tool",      "second test run", 1500),
    new("user",      "Why does it fail?", 50),
];

int lastTool = context.FindLastIndex(i => i.Role == "tool");

// Keep the newest tool result. Shrink the older ones to a placeholder.
List<Item> smaller = context
    .Select((item, i) => item.Role == "tool" && i != lastTool
        ? item with { Text = $"[cleared: {item.Text}]", Tokens = 10 }
        : item)
    .ToList();

Console.WriteLine(context.Sum(i => i.Tokens));   // 9100
Console.WriteLine(smaller.Sum(i => i.Tokens));   // 2120
Console.WriteLine(smaller[2].Text);              // [cleared: contents of auth.cs]

record Item(string Role, string Text, int Tokens);
```

The context fell from 9,100 tokens to 2,120, with every decision and instruction intact. The placeholder matters: it tells the model that something was there and can be fetched again.

- **Pros:** cheap, needs no extra model call, and keeps the reasoning
- **Cons:** the agent may have to repeat a call; editing earlier content invalidates the [prompt cache](02-Context-and-the-Context-Window.md#going-deeper-prompt-caching) from that point
- **Good for:** tool-heavy agents, as a first step

### Compaction (summarization)

**Ask a model to summarize the conversation, then continue from the summary.** A good summary of the example might be:

```text
Goal: fix the login bug. Constraint: don't change the public API.
Found: the expiry check in auth.cs used local time. Changed it to UTC.
Status: one test still fails. Not yet investigated.
Next: explain why it fails.
```

The summary should keep goals, constraints, decisions with their reasons, open problems, and the next step. It can drop raw output and dead ends, though a line such as "tried X, it failed because Y" stops the agent from trying X again.

```mermaid
flowchart LR
    A["Long history<br/>near the limit"] --> B["Model writes<br/>a summary"]
    B --> C["New context:<br/>system prompt + summary<br/>+ recent items"]
    C --> D["Work continues"]
    D -->|"fills up again"| A
```

Compaction is **lossy**: details that seem unimportant now can matter later. Repeated compaction makes it worse, like a photocopy of a photocopy. Two habits help. Compact at natural breaks, such as after finishing a feature. And keep critical facts in files, so that they don't depend on the summary.

- **Pros:** allows very long sessions; keeps the meaning
- **Cons:** loses detail; costs a model call; mistakes in the summary carry forward
- **Good for:** long back-and-forth conversations

Several providers now offer compaction and tool-result clearing as built-in API features, so you may not need to write them.

## Select

### Retrieval

**Store information outside, search it, and add only the best matches.** When the retrieved text is used to write an answer, this is called **retrieval-augmented generation (RAG)**. Instead of loading a 500-page manual, you load the three paragraphs about the current question. [Long-Term Memory](06-Long-Term-Memory.md) explains how the search works.

- **Pros:** scales to huge collections; the sources can be shown
- **Cons:** the answer is only as good as the search; needs an index that is kept up to date
- **Good for:** large collections of documents, and long-term memory

### Just-in-time loading

**Give the model references, such as file paths or links, and tools to open them.** The model explores as a person would: list the folder, search for a name, and read the relevant lines.

RAG usually picks the text *before* the model starts. Just-in-time loading lets the model pick *while* it works.

- **Pros:** always current; no index to maintain; the model can follow clues
- **Cons:** slower, with several steps; the model can explore badly
- **Good for:** code, file systems, and data that changes often

Many systems are hybrids. They load a few essentials up front and let the model find the rest.

## Write

### Structured notes

**The agent writes notes to a file outside the context and reads them when needed.** A to-do list and a `NOTES.md` file are both examples.

This differs from compaction in an important way. A summary is created when space runs out, and it replaces the history. Notes are created on purpose as the work goes on, and they survive even if the whole context is thrown away.

- **Pros:** survives resets and crashes; people can read and correct it
- **Cons:** the agent must remember to write and read the notes; they can go out of date
- **Good for:** long tasks with clear milestones. See [Long-Running Agents](07-Long-Running-Agents.md).

## Isolate

### Subagents

**A main agent hands a focused job to a subagent, which has its own empty context and returns only a short result.**

```mermaid
flowchart TB
    L["Main agent<br/>holds the goal and the plan"]
    L -->|"Find where tokens<br/>are validated"| A["Subagent A<br/>reads 40 files<br/>60,000 tokens"]
    L -->|"Check the library's<br/>known issues"| B["Subagent B<br/>reads 15 pages<br/>30,000 tokens"]
    A -->|"300-token answer"| L
    B -->|"400-token answer"| L
```

The numbers are illustrative. Here, 90,000 tokens of reading add only 700 to the main context.

- **Pros:** keeps the main context clean; subagents can run in parallel
- **Cons:** higher total token use; the subagent knows only what it is told, and the main agent sees only the summary
- **Good for:** research and independent subtasks; poor for steps that depend closely on each other

## Choosing a strategy

| Your situation | Try first | What you give up |
| --- | --- | --- |
| Only recent messages matter | Truncation | Everything older |
| Tool output fills the context | Tool-result clearing | Raw output, which can be fetched again |
| The conversation itself is long | Compaction | Some detail, plus a model call |
| You have far more documents than fit | Retrieval | Certainty that the right text is found |
| The data changes often, or can be explored | Just-in-time loading | Speed, because it takes more steps |
| The work spans many sessions | Structured notes | Some effort to write and maintain them |
| A side task needs a lot of reading | Subagents | More tokens overall |

These combine well. A reasonable order to add them:

1. **Stop waste at the source.** Have tools return 50 relevant lines, not 5,000.
2. **Clear old tool results.**
3. **Write important facts to notes.**
4. **Compact** when the conversation is still too long.
5. **Add subagents or retrieval** when the task needs them.

## How contexts go wrong

| Problem | What happens | Fix |
| --- | --- | --- |
| **Overflow** | The request exceeds the window and is rejected or cut | Track tokens, and reduce before the limit |
| **Distraction** | Relevant facts are buried in irrelevant ones | Select more strictly |
| **Conflict** | Two parts disagree, and the model picks one unpredictably | Remove outdated versions; state which source wins |
| **Poisoning** | An error or a malicious instruction gets in and is repeated as fact | Check against the source; see [Risks and Evaluation](09-Risks-and-Evaluation.md) |

## Key points

- Reduce, select, write, and isolate are the four basic moves.
- Tool results are often the largest part of an agent's context, and the safest to clear.
- Compaction is lossy, so anything critical belongs in a file.
- Combine strategies, starting with the simplest.
