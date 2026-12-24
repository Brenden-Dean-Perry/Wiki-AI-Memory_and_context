# AI Memory and Context

How AI applications give a stateless language model the context, state, and memory it needs to do useful work over time.

## What this is about

Imagine a brilliant consultant with total amnesia. Every time you speak to them, they have forgotten every earlier conversation. They can still do excellent work, as long as someone hands them a folder with everything they need: who you are, what was decided, and what to do next.

A **large language model (LLM)** is that consultant. It is a program that reads text and predicts what text should come next. The model keeps nothing from one request to the next. The folder is the **context**, and the assistant who prepares it is the **application** around the model: a chat app, a coding agent, or your own code.

So when an AI product seems to remember you, the model has not learned anything about you. The application stored something, found it again, and put it in the folder.

> **Where the analogy breaks down:** the consultant isn't blank. The model has general knowledge from its training, such as grammar, facts, and programming languages. What it lacks is anything that happened after training, including your conversation a minute ago.

## The problem it solves

Without memory, each request stands alone:

```text
You:   My name is Maya.
Model: Nice to meet you, Maya!
You:   What is my name?
Model: I don't know your name.
```

With memory, the application sends the earlier messages along with the new one:

```text
You:   What is my name?
Model: Your name is Maya.
```

The first fix is simple: send everything, every time. It stops working as the history grows. A model can only read a limited amount at once, it tends to use long input less reliably, and longer input costs more. The rest of this guide is about what to do then.

## Why it became its own discipline

Early LLM applications asked one question and got one answer, so the main skill was **prompt engineering**: wording the instructions well. Then came **agents**, which are programs that let a model use tools in a loop, sometimes for hours. An agent keeps producing new information, and someone has to decide what the model sees at each step. That work is called **context engineering**, and memory is a large part of it.

## Three words to keep apart

These are often used interchangeably, but they mean different things.

| Term | Meaning | Where it lives | Example |
| --- | --- | --- | --- |
| **Context** | Everything the model reads for *one* request | In the request | Instructions, recent messages, a retrieved document |
| **State** | The current situation of a task or conversation | In the application | "Step 3 of 5 is done; waiting for approval" |
| **Memory** | Information kept so that a *later* request can use it | In storage | "Maya prefers short answers" |

The line between them isn't sharp. A conversation's history is part of its state, and it is also called **short-term memory**. In this guide, "memory" on its own usually means the long-term kind, which outlives the conversation.

State and memory affect the model only when the application copies them into the context. This is the most important idea in the guide:

> **If it isn't in the context, the model doesn't know it.** (Apart from what it learned in training.)

## The big picture

```mermaid
flowchart TB
    U["User message"] -->|"1"| B
    S["State<br/>messages, task progress"] -->|"1"| B
    M[("Long-term memory<br/>files, database")] -->|"1"| B
    B["Application builds the context<br/>select, order, trim"] -->|"2. context"| L["LLM<br/>stateless"]
    L -->|"3. reply or tool call"| W["Application updates<br/>state and memory"]
    W -->|"4. saved for the next request"| N[("State and<br/>long-term memory")]
```

Follow the numbers for one request:

1. The application gathers the new message, the current state, and any relevant memories.
2. It builds a context from them and sends it to the model.
3. The model replies, or asks the application to run a **tool**, such as a web search.
4. The application updates its state, and perhaps saves something to long-term memory. The next request starts from there.

The model itself changes nothing.

## A first example

This C# program imitates a model with a function whose answer depends *only* on the messages it is given. A real model works the same way in that respect.

```csharp
// A stand-in for a model: the reply depends only on the messages passed in.
static string CallModel(List<string> messages) =>
    messages.Contains("My name is Maya.") ? "Your name is Maya." : "I don't know your name.";

// No memory: the second call receives only the new message.
CallModel(["My name is Maya."]);
Console.WriteLine(CallModel(["What is my name?"]));
// I don't know your name.

// Memory: the application keeps the history and sends all of it.
List<string> history = ["My name is Maya."];
history.Add("What is my name?");
Console.WriteLine(CallModel(history));
// Your name is Maya.
```

- `CallModel` keeps nothing between calls, so it is **stateless**.
- `history` belongs to the application. It is the state.
- The list passed into a call is the context. Here it is the whole history. In a real system it is usually a selection.

You don't need to know C# to follow the guide, because the text explains what each example shows. To run one, install [.NET 10](https://dotnet.microsoft.com/download) or later, save the code as `example.cs`, and enter `dotnet run example.cs`.

## Where to start

**New to AI applications?** Read pages 1 to 4 in order. They need no AI background, and they cover the core ideas. Sections titled **Going deeper** can be skipped the first time.

**Already building with LLMs?** Skim page 2, then start at page 4.

**Only here for the `.claude` folder?** Go to [page 8](docs/08-The-Claude-Folder.md).

| Page | Level | What it covers |
| --- | --- | --- |
| [1. How a Conversation Works](docs/01-How-a-Conversation-Works.md) | Beginner | What is really sent to a model, and how it uses tools |
| [2. Context and the Context Window](docs/02-Context-and-the-Context-Window.md) | Beginner | Tokens, what fills a context, and why bigger isn't always better |
| [3. Types of Memory](docs/03-Types-of-Memory.md) | Beginner | The main categories, with pros and cons |
| [4. Context Management Strategies](docs/04-Context-Management-Strategies.md) | Intermediate | How to keep a context small and useful, and how to choose a method |
| [5. State Management](docs/05-State-Management.md) | Intermediate | Who holds the state, and how to survive a crash |
| [6. Long-Term Memory](docs/06-Long-Term-Memory.md) | Advanced | How to build it: writing, storing, searching, and the technologies used |
| [7. Long-Running Agents](docs/07-Long-Running-Agents.md) | Intermediate | How agents keep track of goals over hours or days |
| [8. The .claude Folder](docs/08-The-Claude-Folder.md) | Intermediate | What it is for, and how it relates to memory |
| [9. Risks and Evaluation](docs/09-Risks-and-Evaluation.md) | Intermediate | Stale memory, attacks, privacy, and how to test |
| [10. Review and Glossary](docs/10-Review-and-Glossary.md) | Optional | Self-check questions, exercises, every term, and further reading |

Lost on a word? The [glossary](docs/10-Review-and-Glossary.md#glossary) defines every technical term used here.

Product details, such as those about Claude Code, were checked against official documentation in December 2026. They change faster than the concepts do.
