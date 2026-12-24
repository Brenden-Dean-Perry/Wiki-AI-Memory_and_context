# Context and the Context Window

[← AI Memory and Context](../README.md) | [Previous: How a Conversation Works](01-How-a-Conversation-Works.md) | [Next: Types of Memory →](03-Types-of-Memory.md)

> **In short:** the context is everything the model reads for one request. It has a maximum size, and filling it up makes answers slower, more expensive, and often worse.

**Context** is all the text (and images or other input) that a model reads to produce one response. The **context window** is the maximum amount it can handle at once.

## Tokens: the unit of measurement

Models don't read letters or words. They read **tokens**: chunks of text that are often a word or part of a word. As a rough guide, one token is about four characters of English. Code and other languages often use more tokens for the same length.

Windows are measured in tokens. Many current models offer hundreds of thousands, and some offer a million or more. The model's reply generally has to fit in the window as well as the input.

## What fills a context

The [previous page](01-How-a-Conversation-Works.md) showed the parts of a request. In a real application the user's message is usually a small one. An agent's context might contain:

```mermaid
flowchart TB
    subgraph CTX["One request's context, in order"]
        direction TB
        A["Tool definitions<br/>what the model may call"]
        B["System prompt<br/>role, rules, tone"]
        C["Long-term memory<br/>project notes, user preferences"]
        D["Conversation history<br/>earlier messages and replies"]
        E["Tool results<br/>file contents, search results, logs"]
        F["The new user message"]
        A --> B --> C --> D --> E --> F
    end
    F --> R["Room left for the reply"]
```

The exact order varies by product. In practice, tool results and history are mixed together, because each result follows the call that asked for it.

| Part | Changes | Typical problem |
| --- | --- | --- |
| Tool definitions | Rarely | Too many tools take up space and confuse the choice |
| System prompt | Rarely | Grows into a list of every past complaint |
| Long-term memory | Per session or per request | Irrelevant or outdated entries |
| History | Every turn | Grows without limit |
| Tool results | Every step | One large file or log can outweigh everything else |

## Why the model forgets: statelessness

A model's **weights**, the numbers it learned in training, stay fixed while you use it. A request goes in, a response comes out, and nothing about the exchange is written back into the model. That is what **stateless** means, and it is why chat applications resend the conversation. By turn 50, the model is reading turns 1 to 49 again.

Some APIs let you send a conversation ID instead of the history. That moves the storage to the provider, but the model still reads the earlier text. See [State Management](05-State-Management.md#who-holds-the-conversation).

## Why not send everything?

A window of a million tokens sounds like the end of the problem. There are three reasons it isn't.

### 1. Accuracy falls as context grows

LLMs are built on the **transformer** architecture, which uses **attention**: for each token, the model computes how relevant the other tokens are. With $n$ tokens there are on the order of $n^2$ pairs to relate. Going from 1,000 to 10,000 tokens is 10 times the text but 100 times the pairs. One common explanation is that the model's ability to focus is spread thinner.

The effect is called **context rot**: as the context gets longer, the model gets worse at finding and using what is in it. Anthropic describes context as a finite "attention budget" that every added token draws on ([Effective context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)).

Position matters too. The study [Lost in the Middle](https://arxiv.org/abs/2307.03172) found a U-shaped curve in the models it tested. They used information best at the beginning or end of the input, and worst in the middle. Those were 2023 models, and the effect differs from model to model, so test your own. Putting key instructions near the start or end is still a sensible default.

> **A likely misunderstanding:** fitting in the window doesn't mean being used well. The window is a hard limit on what is *accepted*. The amount a model uses *reliably* is often smaller, and depends on the model and the task.

### 2. Cost grows faster than the conversation

Because the history is resent each time, you pay for old messages again and again. Suppose each turn is one request and adds 500 tokens. The first request sends 500 tokens, the second 1,000, the third 1,500, and so on:

| Turns | Context on the last turn | Total input tokens processed |
| ---: | ---: | ---: |
| 10 | 5,000 | 27,500 |
| 100 | 50,000 | 2,525,000 |
| 200 | 100,000 | 10,050,000 |

Doubling from 100 to 200 turns costs about four times as much, not twice.

As a formula, if each of $n$ turns adds $k$ tokens, the total input is:

$$
\text{total} = k \cdot \frac{n(n+1)}{2}
$$

The $n \times n$ part is what makes the total grow with the *square* of the number of turns.

### 3. Longer input is slower

The model has to process the input before it can write the first word of the reply. More input means a longer wait.

## Going deeper: prompt caching

Most of each request is identical to the previous one. **Prompt caching** takes advantage of that.

As a model reads tokens, it computes internal values for each one, called keys and values, which later tokens use for attention. These are held in the **KV cache**. Prompt caching keeps that work for a short time between requests. If the next request starts with exactly the same tokens, the provider loads the saved work instead of repeating it.

The match has to be an exact **prefix**, meaning an unbroken run from the first token:

```text
Request 1:  [tools][system][msg 1][msg 2]
Request 2:  [tools][system][msg 1][msg 2][msg 3]      msg 3 is new, the rest is reused
Request 3:  [tools][SYSTEM][msg 1][msg 2][msg 3]      one early change, nothing after it is reused
```

Cached tokens are much cheaper. As an example, take a provider that charges 0.1 times the normal input price to read from the cache and 1.25 times to write to it, and the 100-turn conversation above. The 2,525,000 input tokens then cost about the same as 310,000 uncached ones, roughly an eighth. Actual rates and cache lifetimes depend on the provider and model.

This leads to a practical rule: **put stable content first and changing content last.** If the current time is written at the top of a system prompt, every request starts differently, and nothing after it can be reused.

> **The KV cache is not memory in the sense of this guide.** It holds no facts you can look up, and it expires. Its purpose is to save computation, not to change what the model knows. Cached tokens also still take up space in the window.

## Key points

- Context is everything the model reads for one request. The window is the limit.
- The model is stateless, so the application resends what matters.
- A longer context costs more, runs slower, and can reduce accuracy.
- The goal is **the smallest set of useful tokens**, not the largest that fits.
