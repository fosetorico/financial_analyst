# Agent team

A two-member research team, plus the main Claude Code session acting as coordinator. It is a
deliberate port of the `team=[...]` pattern in `financial_agent_gemini.py` from phidata onto
Claude Code subagents, so the two can be compared side by side.

| Member | Role | Tools | Phidata equivalent |
|---|---|---|---|
| `market-news` | News, analyst commentary, sentiment | `WebSearch`, `WebFetch` | Web Search Agent (DuckDuckGo) |
| `market-data` | Price, fundamentals, recommendation spread | `Bash`, `Read` | Finance Agent (`YFinanceTools`) |
| *(main session)* | Merges both into one markdown report | all | the bare coordinator `Agent` |

## Using it

Ask the main session a stock research question and it dispatches both members in parallel:

> Summarize analyst recommendations and share the latest news for NVIDIA Corporation (NVDA).

Members are selected by matching the task against their `description` frontmatter. You can also
name one explicitly — "use the market-data agent on TSLA" — to run half the team.

`market-data` needs `yfinance`, which is declared in `requirements.txt` but is not installed by
default: `pip install yfinance`.

## How this differs from the phidata version

The shape is the same; the execution model is not.

- **Context isolation.** Each member runs in its own context window. The coordinator receives only
  the member's *final report* — not its searches, tool calls, or intermediate output. In phidata
  the full member response lands in the coordinator's context. This is the main reason to reach for
  a subagent: it keeps fan-out noise out of the main thread.
- **Configuration, not code.** Members are markdown files with YAML frontmatter. There is no
  Python object to construct and no framework import, so the `phi` / `agno` split documented in
  `CLAUDE.md` does not apply here.
- **Per-member model.** The `model:` key sets each member's model independently. Both are pinned to
  `sonnet` — the work is search and data retrieval, which does not need the coordinator's model.
- **Tool allowlisting.** The `tools:` key is a hard restriction, not a suggestion. `market-news`
  cannot run Bash, and `market-data` cannot reach the web. The role separation is enforced by the
  harness rather than by prompt discipline alone.

## Caveat: agent files load at session start

Claude Code reads `.claude/agents/` when a session begins. Files added mid-session are not
callable until you restart — the dispatch fails with `Agent type '<name>' not found`. After
creating or renaming an agent, restart the session. `/agents` lists what is currently loaded.
