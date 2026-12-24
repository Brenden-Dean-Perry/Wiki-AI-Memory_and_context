# How a Conversation Works

[← AI Memory and Context](../README.md) | [Next: Context and the Context Window →](02-Context-and-the-Context-Window.md)

> **In short:** a chat with an AI is a series of separate requests. The application resends the conversation each time, and it also runs any tools the model asks for.

This page shows what is actually sent to a model. Everything later in the guide builds on it, and you don't need any AI background to follow it.

## One request

When you type a message into a chat app, the app sends a **request** to the model. Developers send the same kind of request through an **API** (application programming interface), which is a way for one program to call another.

Here is a simplified request. The exact format differs between providers, but the parts are much the same:

```json
{
  "system": "You are a friendly travel assistant.",
  "messages": [
    { "role": "user", "content": "My name is Maya." }
  ]
}
```

The model sends back a reply:

```json
{ "role": "assistant", "content": "Nice to meet you, Maya!" }
```

Each piece of text has a **role**, which says who it came from:

| Role | Who wrote it | Example |
| --- | --- | --- |
| **System** | The developer of the application | "You are a friendly travel assistant." |
| **User** | The person | "My name is Maya." |
| **Assistant** | The model | "Nice to meet you, Maya!" |

The system text is called the **system prompt**. It gives standing instructions, and users of the app normally don't see it.

## The second message

Now Maya asks, "What is my name?" The model has kept nothing from the first request. So the app sends the *whole conversation* again, with the new message at the end:

```json
{
  "system": "You are a friendly travel assistant.",
  "messages": [
    { "role": "user",      "content": "My name is Maya." },
    { "role": "assistant", "content": "Nice to meet you, Maya!" },
    { "role": "user",      "content": "What is my name?" }
  ]
}
```

The model can answer because her name is right there in the request. This list of messages is the **conversation history**, and it grows with every exchange.

It is like continuing a conversation by letter with someone who has amnesia. Each time you write, you enclose a copy of every earlier letter.

## How a model uses a tool

A model only produces output such as text. It can't check the weather or open a file by itself. An application can offer it **tools**, which are functions that the *application* is able to run.

The app describes its tools in the request. These **tool definitions** might say: "`get_weather` returns the current weather for a city." Suppose Maya asks, "Do I need an umbrella in Lisbon?"

```mermaid
sequenceDiagram
    participant U as Maya
    participant A as Application
    participant M as Model
    U->>A: Do I need an umbrella in Lisbon?
    A->>M: Request 1: history + question + tool definitions
    M-->>A: Tool call: get_weather("Lisbon")
    A->>A: Runs the function
    A->>M: Request 2: everything so far + tool result "Rain, 14 °C"
    M-->>A: Yes, it's raining in Lisbon.
    A-->>U: Yes, it's raining in Lisbon.
```

1. The model replies with a **tool call**: a structured message naming a function and its inputs. It is a request, not an action.
2. The application decides whether to allow it, and runs the function.
3. The application adds the **tool result** to the conversation and calls the model again.
4. The model reads the result and answers.

Two details matter for the rest of this guide:

- **One question took two requests.** A harder task can take hundreds.
- **The tool result stays in the history.** "Rain, 14 °C" is tiny, but a result can also be a 5,000-line log, resent with every later request.

A program that lets a model call tools repeatedly until a goal is reached is called an **agent**.

## Request, turn, and session

These words describe different amounts of work. Products use them slightly differently, but this guide uses them as follows:

| Term | Meaning | In the example |
| --- | --- | --- |
| **Request** | One call to the model | The umbrella question took two |
| **Turn** | One user message and all the work needed to answer it | The umbrella question is one turn |
| **Session** (or **thread**) | One whole conversation, or one run of an agent | All of Maya's messages in this chat |

```text
Session
├── Turn 1: "My name is Maya."
│   └── Request 1 → reply
├── Turn 2: "What is my name?"
│   └── Request 2 → reply
└── Turn 3: "Do I need an umbrella in Lisbon?"
    ├── Request 3 → tool call
    └── Request 4 → reply
```

When Maya opens a new chat tomorrow, a new session begins with an empty history. For the app to know her name then, it must have saved it somewhere else. That is **long-term memory**.

## Key points

- Each request is separate, and the application resends the conversation.
- The model asks for tools, and the application runs them.
- Tool results join the history, so it can grow quickly.
- A session contains turns, and a turn contains one or more requests.
