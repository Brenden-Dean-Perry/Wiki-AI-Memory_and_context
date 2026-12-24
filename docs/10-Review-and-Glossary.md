# Review and Glossary

[← AI Memory and Context](../README.md) | [Previous: Risks and Evaluation](09-Risks-and-Evaluation.md)

This page is optional. Use it to test your understanding, or to look up a term.

## Check yourself

Try to answer each question before opening it.

<details>
<summary>1. A chatbot greets you by name in a new conversation. What happened technically?</summary>

The application saved your name earlier, loaded it from storage, and put it in the context of the new request. The model didn't learn it. See the [README](../README.md#what-this-is-about).

</details>

<details>
<summary>2. You ask an agent one question, and it reads a file before answering. How many requests did that take, at least?</summary>

Two. In the first, the model asks for the file. The application reads it and adds the contents to the conversation. In the second, the model answers. See [How a model uses a tool](01-How-a-Conversation-Works.md#how-a-model-uses-a-tool).

</details>

<details>
<summary>3. If a model has a window of a million tokens, why not always send everything?</summary>

Accuracy tends to fall as context grows (context rot), the cost of resending history grows with the square of the number of turns, and long input is slower to process. See [Why not send everything?](02-Context-and-the-Context-Window.md#why-not-send-everything)

</details>

<details>
<summary>4. Is each of these semantic, episodic, or procedural? (a) "The API is rate limited to 100 calls a minute." (b) "Yesterday's import failed on row 512." (c) "Before importing, validate the file."</summary>

(a) Semantic, a fact. (b) Episodic, something that happened. (c) Procedural, how to do something. See [Types of Memory](03-Types-of-Memory.md#2-what-kind-of-knowledge-is-it).

</details>

<details>
<summary>5. An agent's context is full, mostly with the contents of files it read earlier. What should you try first?</summary>

Clear the old tool results and leave placeholders. It is cheap, it keeps the reasoning, and the files can be read again. See [Tool-result clearing](04-Context-Management-Strategies.md#tool-result-clearing).

</details>

<details>
<summary>6. You put today's date and time at the top of the system prompt, and costs go up. Why?</summary>

Prompt caching needs an exact match from the first token. A time that changes on every request breaks the match, so everything after it is processed at full price. Put changing content last. See [prompt caching](02-Context-and-the-Context-Window.md#going-deeper-prompt-caching).

</details>

<details>
<summary>7. An agent sends a payment and crashes before saving its checkpoint. What happens on restart, and how do you prevent it?</summary>

It pays again, because its state says the payment hasn't happened. Send an idempotency key, so that the payment service ignores the repeat. See [The gap between doing and recording](05-State-Management.md#the-gap-between-doing-and-recording).

</details>

<details>
<summary>8. A vector search returns "lives in Porto" and "lives in Lisbon" with nearly equal scores. What is missing?</summary>

Handling of changed facts. Similarity measures meaning, not truth or age. Mark the old fact as replaced and filter it out. See [Consolidate](06-Long-Term-Memory.md#consolidate).

</details>

<details>
<summary>9. Your CLAUDE.md says "never delete migrations", but Claude Code deleted one. How do you prevent it from happening again?</summary>

`CLAUDE.md` is guidance, not enforcement. Use a permission rule or a hook, which the program applies whatever the model decides. See [Guidance is not enforcement](08-The-Claude-Folder.md#guidance-is-not-enforcement).

</details>

## Exercises

1. **Watch the window fill.** Extend the C# example in the [README](../README.md#a-first-example) to estimate tokens as `Text.Length / 4`. Print the total after each turn for 20 turns, and compare it with the formula on [page 2](02-Context-and-the-Context-Window.md#2-cost-grows-faster-than-the-conversation).
2. **Break a sliding window.** Add truncation to the example on [page 4](04-Context-Management-Strategies.md#tool-result-clearing), so that only the last three items remain. Which instruction is lost? Then pin it.
3. **Cause a duplicate.** In the checkpoint example on [page 5](05-State-Management.md#surviving-a-crash-checkpoints), simulate a crash *after* the work but *before* the checkpoint is written. Then fix the duplicate with a set of used idempotency keys.
4. **Remove a filter.** Run the SQL on [page 6](06-Long-Term-Memory.md#a-working-example-in-sql) without `user_id = 1`. What leaks, and why does it rank first?
5. **Design it.** Plan the memory for a language tutor that talks to a student for a year. What is always loaded? What is searched for? What should be forgotten, and what does the student get to see?

## Glossary

| Term | Meaning |
| --- | --- |
| **Agent** | A model that uses tools in a loop to work toward a goal |
| **ANN index** | Approximate nearest neighbor: a fast vector search that may miss a few matches |
| **API** | A way for one program to call another |
| **Append-only** | Allowing additions, but no changes to earlier entries |
| **Attention** | The mechanism by which a model relates each token to the others |
| **Checkpoint** | State saved at a known good point, so that work can resume |
| **Chunk** | A passage of a longer document, stored and searched separately |
| **Compaction** | Replacing a long history with a summary |
| **Context engineering** | Deciding what goes into the context, and what doesn't |
| **Context rot** | The drop in accuracy as a context gets longer |
| **Context window** | The maximum number of tokens a model can handle at once |
| **Context** | Everything a model reads for one request |
| **Cosine similarity** | A score for how closely two embeddings point the same way |
| **Durable execution** | Running a process so that it survives crashes by recording each step |
| **Embedding** | A list of numbers that represents the meaning of a text |
| **Episodic memory** | Memory of what happened |
| **Event log** | An append-only record of everything that happened, in order |
| **Fine-tuning** | Extra training that changes a model's weights |
| **Harness** | The program that runs an agent's loop, tools, and state |
| **HNSW** | A common type of ANN index, built as a layered graph |
| **Hook** | A script that a tool runs automatically at a fixed point |
| **Hybrid search** | Combining keyword search and vector search |
| **Idempotent** | Having the same effect whether done once or several times |
| **Just-in-time loading** | Giving the model references that it opens when needed |
| **KV cache** | Saved computation for tokens the model has already processed |
| **LLM** | Large language model: a program that reads text and predicts what should come next |
| **Long-term memory** | Memory available in later sessions |
| **MCP** | Model Context Protocol, an open standard for connecting models to tools and data |
| **Memory poisoning** | Getting false or malicious content saved in an AI system's memory |
| **Parametric memory** | Knowledge stored in the model's weights |
| **Procedural memory** | Memory of how to do something |
| **Prompt caching** | Reusing the work on an identical beginning of a request |
| **Prompt injection** | Hiding instructions in content that a model reads |
| **RAG** | Retrieval-augmented generation: finding relevant text and adding it to the context before answering |
| **Request** | One call to a model |
| **Role** | The label that says who a message came from: system, user, or assistant |
| **Semantic memory** | Memory of facts |
| **Session** | One whole conversation or agent run, also called a thread |
| **Short-term memory** | Memory within one session |
| **Snapshot** | A saved copy of the current state, without its history |
| **State** | The current situation of a conversation or task |
| **Stateless** | Keeping nothing between requests |
| **Subagent** | An agent with its own context that does a job for another agent |
| **System prompt** | Standing instructions from the application's developer |
| **Token** | The unit of text a model reads, often a word or part of one |
| **Tool call** | The model's request to run a tool |
| **Tool result** | What the tool returned, added to the context |
| **Tool** | A function that the application can run when the model asks for it |
| **Truncation** | Dropping the oldest messages |
| **Turn** | One user message and all the work needed to answer it |
| **Vector search** | Finding items by comparing embeddings |
| **Vector** | A list of numbers |
| **Weights** | The numbers a model learned in training |
| **Working memory** | The information in the current context |

## Further reading

**Articles and documentation**

- [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic): compaction, notes, and subagents
- [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (Anthropic): the experiment described on page 7
- [Memory overview](https://docs.langchain.com/oss/python/concepts/memory) (LangChain): short-term and long-term memory in a framework
- [How Claude remembers your project](https://code.claude.com/docs/en/memory) and [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory) (Claude Code)
- [Conversation state](https://developers.openai.com/api/docs/guides/conversation-state) (OpenAI): client-side and provider-side state

**Papers**

- [Lost in the Middle](https://arxiv.org/abs/2307.03172): how position in the context affects accuracy
- [MemGPT](https://arxiv.org/abs/2310.08560): treating context like an operating system treats RAM
- [Generative Agents](https://arxiv.org/abs/2304.03442): ranking memories by recency, importance, and relevance
- [CoALA](https://arxiv.org/abs/2309.02427): a framework for classifying agent memory
