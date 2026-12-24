# Long-Term Memory

[← AI Memory and Context](../README.md) | [Previous: State Management](05-State-Management.md) | [Next: Long-Running Agents →](07-Long-Running-Agents.md)

> **In short:** long-term memory means saving a few useful facts, then finding the right ones later. Saving carefully and searching carefully matter more than which database you use.

Long-term memory lets an application use something from an earlier session. Technically it is two pipelines around a store: one writes memories, and the other reads them back. (A **pipeline** is a series of steps in which each one uses the result of the last.)

```mermaid
flowchart TB
    subgraph WRITE["Write path"]
        direction LR
        C["Conversation"] --> X["Extract<br/>what is worth keeping?"] --> K["Consolidate<br/>new, update, or duplicate?"]
    end
    K --> DB[("Memory store")]
    subgraph READ["Read path"]
        direction LR
        Q["New message"] --> F["Search<br/>and filter"] --> R["Rank"] --> I["Add the best few<br/>to the context"]
    end
    DB --> F
```

## The write path

### Extract

Most of a conversation isn't worth keeping. A model or a rule picks out the parts that are likely to matter later:

```text
Date: 2026-12-10
User: "Morning! I moved to Lisbon last month, so please use euros from now on."

Keep:   Maya lives in Lisbon (moved in November 2026)
Keep:   Maya wants amounts in euros
Skip:   the greeting
```

Good memories are **specific**, **self-contained**, and **dated**. "She moved there recently" is useless a year later. Useful fields to store with each one are its source, its date, and its owner.

### Consolidate

Adding every new fact creates contradictions. If the store already says "Maya lives in Porto", it needs an update, not a second address. Compare each candidate with similar existing memories, then choose:

| Situation | Action |
| --- | --- |
| Nothing similar exists | Add |
| It changes an existing fact | Mark the old one as replaced, and add the new one |
| It is already known | Do nothing |
| The user asks to forget | Delete |

Marking the old fact as replaced, instead of overwriting it, keeps the history and makes mistakes reversible. A request to delete is different: it should really remove the data.

### Forget

Memory needs upkeep. Common methods are an expiry date for temporary facts, lower ranking for old and unused memories, and a regular cleanup that merges duplicates.

## The read path

### Finding memories by meaning: embeddings

Suppose the memory says "Maya is allergic to peanuts" and the user asks "Can I bring satay to dinner?" Satay is usually served with peanut sauce, so this memory matters. But the two sentences share no useful words, and a keyword search finds nothing.

An **embedding** solves this. An embedding model turns text into a list of numbers, called a **vector**, that represents its meaning. Texts with similar meanings get vectors that point in similar directions. Real embeddings have hundreds or thousands of numbers.

**Cosine similarity** measures how closely two vectors point the same way:

$$
\text{similarity}(A, B) = \frac{A \cdot B}{\lVert A \rVert \, \lVert B \rVert}
$$

$A \cdot B$ is the dot product (multiply matching numbers and add the results), and $\lVert A \rVert$ is the length of the vector. The result is at most 1, which means the same direction. **Cosine distance** is 1 minus the similarity, so *smaller is closer*. If you prefer to skip the math, that last point is all you need.

> **A likely misunderstanding:** the score isn't a percentage of relatedness. With some embedding models, even unrelated texts score 0.7 or higher. Use scores to *rank* results from one model, and don't compare them between models.

### A working example in SQL

In a real system, an embedding model creates the vectors. This example uses made-up ones with only three numbers, so that you can see what is happening. Think of the numbers as "about food", "about money", and "about location".

**PostgreSQL** with the `pgvector` extension, where `<=>` is cosine distance:

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE memories (
    id          int GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id     int NOT NULL,
    content     text NOT NULL,
    embedding   vector(3) NOT NULL,
    created_at  date NOT NULL,
    replaced_at date              -- NULL means the memory is current
);

INSERT INTO memories (user_id, content, embedding, created_at, replaced_at) VALUES
    (1, 'Maya is allergic to peanuts',  '[0.9, 0.1, 0.1]', '2026-03-02', NULL),
    (1, 'Maya wants amounts in euros',  '[0.1, 0.9, 0.3]', '2026-12-10', NULL),
    (1, 'Maya lives in Porto',          '[0.1, 0.2, 0.9]', '2026-01-15', '2026-12-10'),
    (1, 'Maya lives in Lisbon',         '[0.1, 0.2, 0.9]', '2026-12-10', NULL),
    (2, 'Omar loves peanut noodles',    '[0.9, 0.1, 0.0]', '2026-05-20', NULL);

-- "Can I bring satay to dinner?" as a (made-up) embedding: mostly about food.
SELECT content,
       round((embedding <=> '[0.95, 0.1, 0.0]')::numeric, 3) AS distance
FROM memories
WHERE user_id = 1              -- only this user's memories
  AND replaced_at IS NULL      -- only current facts
ORDER BY embedding <=> '[0.95, 0.1, 0.0]'
LIMIT 2;

--            content           | distance
-- -----------------------------+----------
--  Maya is allergic to peanuts |    0.006
--  Maya wants amounts in euros |    0.797
```

**SQL Server** has the same idea built in, with a `VECTOR` type and a `VECTOR_DISTANCE` function. With an equivalent table and the same data:

```sql
DECLARE @query VECTOR(3) = '[0.95, 0.1, 0.0]';

SELECT TOP (2) content,
       VECTOR_DISTANCE('cosine', embedding, @query) AS distance
FROM memories
WHERE user_id = 1 AND replaced_at IS NULL
ORDER BY distance;
```

Three things to notice:

1. **The `user_id` filter is a security boundary.** Without it, Omar's memory would be the closest match, and would leak into Maya's conversation.
2. **The `replaced_at` filter handles changed facts.** Porto and Lisbon have the same vector here, and real embeddings of the two sentences would also be very close. Similarity can't tell old from new.
3. **The second result is irrelevant**, with a distance of 0.797. A search always returns *something*, so many systems also drop results beyond a distance cutoff. Find the cutoff by testing with your own model and data.

### Adding memories to the context

Label memories so that the model can judge them, and include the dates:

```text
<memories>
These are notes from earlier sessions. They may be out of date.
- [2026-03-02] Maya is allergic to peanuts
</memories>
```

## Is this the same as RAG?

[RAG](04-Context-Management-Strategies.md#retrieval) and long-term memory are easy to confuse because they use the same search techniques. The difference is what is stored and who writes it.

| | RAG over documents | Long-term memory |
| --- | --- | --- |
| **Holds** | Existing material, such as manuals and policies | What was learned from interactions |
| **Written by** | People, in advance | The application or the model, over time |
| **Usually shared** | Between many users | No, it belongs to one user or project |
| **Main difficulty** | Finding the right passage | Deciding what to save, and keeping it true |

RAG has one extra step. Documents are too long to search as a whole, so they are first split into **chunks**, often a few paragraphs each. Every chunk gets its own embedding. Chunks that are too small lose their surrounding meaning, and chunks that are too big bring in irrelevant text.

Many applications use both: RAG for company knowledge, and memory for the user.

## Choosing a store

| Store | Pros | Cons | Good for |
| --- | --- | --- | --- |
| **Files** (Markdown, JSON) | Readable, easy to edit, work with Git | Weak search and concurrency at scale | Coding agents, personal tools |
| **Relational database** | Transactions, exact filters, access control, familiar | You design the schema | Profiles, facts, most business apps |
| **Vector search** (pgvector, SQL Server, Qdrant, Pinecone) | Finds by meaning | Weak on exact matches; results are hard to explain | Large amounts of unstructured text |
| **Knowledge graph** (Neo4j and others) | Follows relationships: "who manages the person who owns this service?" | Costly to build and maintain | Highly connected facts |
| **Key-value store** (Redis) | Very fast lookups | Limited queries | Preferences, session data |

Vector search is a feature, not always a separate product. If you already use PostgreSQL or SQL Server, start there. Many applications need no vectors at all: a user profile of 20 facts fits in every request.

Dedicated memory libraries, such as Mem0, Letta (which grew out of MemGPT), and LangGraph's stores, provide the write and read pipelines ready-made.

## Going deeper: better search

### Searching large collections

Comparing a query with every row is exact, but slow for millions of rows. An **approximate nearest neighbor (ANN)** index is much faster, and may occasionally miss a true match. The most common type is **HNSW** (hierarchical navigable small world), a layered graph that search moves through step by step toward closer neighbors. For a few thousand memories, you often don't need one.

### Combining signals

Similarity isn't enough by itself. Better systems combine several signals:

- **Keywords.** Embeddings are weak on exact names, error codes, and IDs. **Hybrid search** runs keyword and vector search and merges the results.
- **Recency and importance.** The [Generative Agents](https://arxiv.org/abs/2304.03442) paper ranked memories by adding scores for recency, importance, and relevance, so that a major event from last month can outrank a trivial one from today.
- **Reranking.** A second, slower but more accurate model reorders the top 50 or so candidates and keeps the best few.

## Memory as a tool

In the design above, the application runs both pipelines. The alternative is to give the model memory **tools** and let it decide when to use them:

```json
{ "command": "create", "path": "/memories/maya.md", "file_text": "Allergic to peanuts (2026-03-02)" }
```

The model only *requests* the operation. Your code carries it out, so it has to check each request, for example by rejecting a path such as `/memories/../../secrets.txt`. Claude's [memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) works this way.

| | Application-run | Model-run |
| --- | --- | --- |
| **Pros** | Predictable; works with any model | Flexible; the model searches when it needs to |
| **Cons** | Loads memories even when they don't help | Extra steps; the model may forget to look |

## How real applications combine these

| Application | Always in context | Loaded on demand | Saved afterward |
| --- | --- | --- | --- |
| **Chat assistant** | Instructions, short user profile, recent messages | Past chats, uploaded files | New facts about the user |
| **Coding agent** | Project instructions, memory index | Source files, docs, detailed notes | Decisions, corrections, progress |
| **Support bot** | Policy, customer record | Help articles, past tickets | Ticket summary and outcome |
| **Research agent** | The question and the plan | Web pages, papers | Findings with their sources |

ChatGPT is one public example of how this evolves. OpenAI's [memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq) says that its earlier list of saved memories often became stale and relied on users to manage it. The newer system updates memories automatically from chats and shows the user a summary they can correct. In the terms of this page, the consolidation step was improved.

## Key points

- Long-term memory is a write path (extract, consolidate, store) and a read path (search, rank, add).
- Embeddings find text by meaning. They don't know who owns a memory or whether it is still true, so filter for both.
- Start with files or the database you already have. Add vector search when the amount of text requires it.
