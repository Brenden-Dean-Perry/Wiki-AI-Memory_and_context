# State Management

[← AI Memory and Context](../README.md) | [Previous: Context Management Strategies](04-Context-Management-Strategies.md) | [Next: Long-Term Memory →](06-Long-Term-Memory.md)

> **In short:** the model remembers nothing, so your application must track where things stand. Save progress after each step, and a crash or a long wait does no harm.

**State** is the information that describes where a conversation or task stands right now. Because the model is stateless, the application has to hold it.

## What counts as state

| State | Example |
| --- | --- |
| Conversation | The messages, tool calls, and tool results so far |
| Task progress | "3 of 5 files converted" |
| Control flow | "Waiting for the user to approve the refund" |
| Resources | Which files are open, whether a test server is running |
| Budgets | Tokens, money, or time used so far |

Only some of this belongs in the context. The model may need to know that approval is pending, but the application should *enforce* it. A model told "don't issue refunds without approval" will usually comply. Code that checks `refund.IsApproved` always will.

> **Rule of thumb:** use the context to *inform* the model, and use code to *guarantee* a rule.

## Who holds the conversation

There are three common arrangements.

| Arrangement | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **The client resends it** | Your app stores the messages and sends the ones it wants each time | Full control; easy to edit or switch providers | You build storage, trimming, and recovery |
| **The provider stores it** | You send a conversation or response ID plus the new message | Less code; smaller requests | Less control; depends on the provider's retention rules; harder to move |
| **A framework stores it** | A library, such as LangGraph, saves the state to your database after each step | Resume, history, and pausing are built in | Another dependency; you adopt its model of the world |

Storing the conversation with the provider doesn't make it free. With OpenAI's `previous_response_id`, for example, all earlier input tokens in the chain are still billed as input ([conversation state guide](https://developers.openai.com/api/docs/guides/conversation-state)). The model still reads them, and they still fill the window.

## Snapshots and event logs

State can be saved in two basic ways:

- A **snapshot** stores the current values: `{ step: 3, approved: false }`. It is quick to load, but it doesn't show how you got there.
- An **event log** stores each thing that happened, in order, and is **append-only**: entries are added, never changed. The current state is found by replaying the events. This is known as **event sourcing**.

A chat transcript is already an event log. Keeping the full log *and* building each context from it is a strong design. The log keeps everything, while the context is a selected view:

```mermaid
flowchart LR
    LOG[("Event log<br/>complete, append-only")] --> V1["Context for the model<br/>trimmed and summarized"]
    LOG --> V2["Transcript for the user"]
    LOG --> V3["Audit and debugging"]
```

Compaction then becomes safer. It shortens the *view*, and the original events are still there.

## Surviving a crash: checkpoints

An agent may work for an hour. If the process dies at minute 50, it shouldn't start over. A **checkpoint** is state saved at a known good point, so that work can continue from there.

This example has three steps, and the first run stops before the third. The second run reads the checkpoint file and skips what is already done:

```csharp
string checkpoint = Path.Combine(Path.GetTempPath(), "run-42.log");
File.Delete(checkpoint);
string[] steps = ["fetch orders", "compute totals", "email report"];

void Run(string? crashBefore = null)
{
    HashSet<string> done = File.Exists(checkpoint)
        ? [.. File.ReadAllLines(checkpoint)]
        : [];

    foreach (string step in steps)
    {
        if (done.Contains(step)) { Console.WriteLine($"skip  {step}"); continue; }
        if (step == crashBefore) { Console.WriteLine($"CRASH before {step}"); return; }

        Console.WriteLine($"run   {step}");           // do the work
        File.AppendAllLines(checkpoint, [step]);      // then record it
    }
}

Run(crashBefore: "email report");
// run   fetch orders
// run   compute totals
// CRASH before email report

Run();
// skip  fetch orders
// skip  compute totals
// run   email report
```

### The gap between doing and recording

There is a weak point. If the process crashes *after* sending the email but *before* writing the checkpoint, the next run sends it again.

The usual solution is to make steps **idempotent**, meaning that running them twice has the same effect as running them once. For an email or a payment, pass a unique **idempotency key**, such as `run-42/email-report`. The receiving service ignores a second request with the same key.

Reading data is naturally idempotent. Sending, paying, and creating usually aren't.

## Pausing for a person

Checkpoints also make it possible to wait. An agent that needs approval can save its state and exit. No process has to stay running, and the answer can come days later.

```mermaid
stateDiagram-v2
    [*] --> Working
    Working --> WaitingForApproval: risky action, save checkpoint
    WaitingForApproval --> Working: approved, load checkpoint
    WaitingForApproval --> Cancelled: rejected
    Working --> Done: goal verified
    Done --> [*]
    Cancelled --> [*]
```

This is called **human-in-the-loop**.

## What technologies are used

| Need | Common choices |
| --- | --- |
| A single-user tool | Plain files (JSONL, Markdown), SQLite |
| A web application | PostgreSQL, SQL Server, or another database for messages and checkpoints |
| Fast, temporary session data | Redis, a database that keeps its data in memory |
| Checkpoints for agent workflows | LangGraph checkpointers, Microsoft Agent Framework |
| Long processes that must finish | **Durable execution** engines such as Temporal and Azure Durable Functions, which record each step and resume automatically |

**JSONL** is a text file with one JSON object per line. It suits event logs because adding an event only means appending a line.

## Going deeper: sharing state between agents

When several agents work together, they need a way to exchange information.

| Approach | How it works | Pros | Cons |
| --- | --- | --- | --- |
| **Message passing** | Agents send each other results | Clear boundaries | Details get lost in each handoff |
| **Shared store** | All agents read and write the same files or database | One source of truth | Two agents can overwrite each other's work |

A shared store needs ordinary concurrency control. Give each piece of data one owner, use database transactions, or store a version number and reject a write that was based on an old version (**optimistic concurrency**).

## Key points

- State lives in the application. The context is a view of part of it.
- Use the context to inform the model, and code to enforce rules.
- Keep a complete event log where you can, and build contexts from it.
- Save checkpoints after each step, and make steps with outside effects idempotent.
