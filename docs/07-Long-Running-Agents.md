# Long-Running Agents

[← AI Memory and Context](../README.md) | [Previous: Long-Term Memory](06-Long-Term-Memory.md) | [Next: The .claude Folder →](08-The-Claude-Folder.md)

> **In short:** an agent stays on track because its goal, task list, and progress are kept in files or a database, and shown to the model again at every step.

How does an agent work toward a goal for hours or days when the model forgets everything between requests, and the context fills up along the way?

The short answer: **the goal and the progress are kept outside the model, and a program puts them back in front of the model at every step.**

## The agent loop

An **agent** is a model that [calls tools](01-How-a-Conversation-Works.md#how-a-model-uses-a-tool) in a loop. The program that runs the loop is called the **harness**. Claude Code is one example: it is the program around the model that reads files, runs commands, and keeps the session.

```mermaid
flowchart TB
    G["Goal"] --> B["Harness builds<br/>the context"]
    B --> M["Model picks<br/>the next action"]
    M -->|"tool call"| T["Harness runs the tool"]
    T --> S["Harness saves<br/>the result to state"]
    S --> C{"Limit reached?"}
    C -->|"no"| B
    C -->|"yes"| X["Stop and report"]
    M -->|"says it is finished"| V{"Verified?"}
    V -->|"no"| C
    V -->|"yes"| D["Done"]
```

The model never "keeps running" in the background. It is called again and again, perhaps hundreds of times. The continuity you see comes from the harness.

| The model does | The harness does |
| --- | --- |
| Reads the context and decides the next action | Builds the context each time |
| Writes plans, notes, and code | Saves them to disk or a database |
| Claims that the work is finished | Checks the claim, and enforces limits |

## What goes wrong without a plan

Anthropic describes several failures from its own experiments with long coding tasks ([Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)):

- **Doing too much at once.** The agent runs out of context halfway through a feature, and leaves it broken and undocumented.
- **Declaring victory early.** A later session sees that a lot has been built, and concludes that the project is done.
- **Not testing properly.** The agent marks a feature as complete without trying it as a user would.

There is also **goal drift**: over many steps, the agent slowly moves away from the original request, because recent details outweigh an instruction from long ago.

## Five ways to keep track

### 1. A task list

The agent breaks the goal into items and updates them as it works:

```text
[x] Create the users table
[~] Add the login endpoint
[ ] Write login tests
```

The list does two jobs. It records progress, and each update repeats the plan near the *end* of the context, where the model uses it well. That works against goal drift.

### 2. A definition of done

"Build a login page" is vague. A list of testable requirements is not:

```json
{
  "id": 7,
  "description": "An expired session sends the user to the login page",
  "steps": ["Log in", "Wait for the session to expire", "Open /account", "Check that /login appears"],
  "passes": false
}
```

Every item starts as `false`, so it is always clear what is left. In Anthropic's experiment, agents were allowed to change only the `passes` field. The authors chose JSON because the model was less likely to rewrite it inappropriately than Markdown.

### 3. A progress file

A short log for whoever comes next, much like the notes a nurse leaves at the end of a shift:

```text
## Session 4
Done: login endpoint (commit a1b2c3d). All 12 tests pass.
Learned: the test database must be reset before each run (scripts/reset-db.sh).
Problem: session expiry isn't handled yet.
Next: requirement 7.
```

"Learned" and "Next" are the most valuable lines. The code already shows what was built, but not what was tried and rejected.

### 4. Version control

Git is an excellent memory for coding agents. Each commit is a checkpoint, the log is a history of what happened, and a bad change can be undone.

### 5. Verification

The agent's claim isn't evidence. Tests, a build, or a separate reviewing agent should decide whether a task is complete. A fresh reviewer helps because it isn't influenced by the reasoning that produced the work.

## Crossing sessions

With these files in place, each session can begin with an **empty context** and still pick up the work:

```mermaid
sequenceDiagram
    participant H as Harness
    participant A as Agent (fresh context)
    participant F as Files and Git
    H->>A: Start session 5
    A->>F: Read progress file, task list, recent commits
    F-->>A: Done: 1-6. Next: 7
    A->>A: Run the tests to confirm the starting point
    A->>F: Implement and test requirement 7
    A->>F: Commit, set passes to true, update progress
    A->>H: End of session 5
    H->>A: Start session 6 (fresh context)
```

This small version keeps the plan in a file. Every pass through the loop acts like a new session, and knows only what it reads from disk. The work itself is faked by `WorkAndTest`, which makes the login endpoint fail once. Because it failed, it stays on the list:

```csharp
string file = Path.Combine(Path.GetTempPath(), "plan.txt");
File.WriteAllLines(file, ["[ ] users table", "[ ] login endpoint", "[ ] login tests"]);

const int maxSessions = 10;
for (int session = 1; session <= maxSessions; session++)
{
    string[] plan = File.ReadAllLines(file);              // recover state from disk
    int next = Array.FindIndex(plan, t => t.StartsWith("[ ]"));
    if (next < 0) { Console.WriteLine("All tasks verified. Stop."); break; }

    string task = plan[next][4..];
    bool passed = WorkAndTest(task, session);
    if (passed) plan[next] = $"[x] {task}";               // only a passing check counts
    File.WriteAllLines(file, plan);

    Console.WriteLine($"Session {session}: {task} -> {(passed ? "passed" : "failed, retry")}");
}
// Session 1: users table -> passed
// Session 2: login endpoint -> failed, retry
// Session 3: login endpoint -> passed
// Session 4: login tests -> passed
// All tasks verified. Stop.

// Stand-in for the real work: the endpoint fails on its first attempt.
static bool WorkAndTest(string task, int session) =>
    !(task == "login endpoint" && session == 2);
```

### Compact, or start fresh?

| | Compact and continue | Start a fresh session from files |
| --- | --- | --- |
| **Carries over** | A summary of everything | Only what was written down |
| **Pros** | Smooth; keeps more of the background | Clean, focused context; easy to inspect |
| **Cons** | Loses detail bit by bit; old confusion can remain | Anything unwritten is gone |
| **Good for** | One continuous task | Many separate tasks |

## Knowing when to stop

A loop needs more than one exit:

- **Success:** the checks pass.
- **Budget:** a maximum number of steps, tokens, or minutes.
- **No progress:** the same action has failed several times.
- **Needs a person:** the next step is risky or unclear.

The harness should enforce these in code. A model can't reliably count its own steps or cost, and might not notice that it is repeating itself.

## Which technologies are involved

| Part | Examples |
| --- | --- |
| Harness | Claude Code and the Claude Agent SDK, OpenAI Codex and Agents SDK, LangGraph, Microsoft Agent Framework |
| Task and progress storage | Files, Git, an issue tracker, a database |
| Access to outside tools | **MCP** (Model Context Protocol), an open standard for connecting models to tools and data |
| Reliability | Checkpoints and durable execution. See [State Management](05-State-Management.md) |

## Key points

- The harness provides continuity. The model only ever takes the next step.
- Keep the goal, the task list, and the lessons learned in files, not only in the conversation.
- Work on one item at a time, and leave a clean state after each.
- Let tests decide what is done, and let code enforce the limits.
