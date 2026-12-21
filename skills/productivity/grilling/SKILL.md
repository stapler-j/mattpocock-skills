---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every fact looked up, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

## When cost could change the answer

Distinguish hard requirements from preferences and implementation choices. Ask which outcomes must hold and where the user would accept a compromise. Leave routine implementation details open when they do not affect those outcomes.

Before recommending a trade-off, check what already exists. Compare the simplest viable option with the preferred one. Explain who benefits from the difference, what each option gives up and what extra work, dependencies, risk or ongoing maintenance the benefit requires. State where the evidence runs out. Skip this comparison when cost has no bearing on the choice.

If an unknown could reverse the recommendation, identify the smallest experiment that would settle it and how the result would affect the choice. Look up everything you can first. If the experiment requires work outside the interview, propose it and wait for authorization unless already granted.

If the check must wait, ask the user to agree on a **provisional decision**. Settle the decision rule now. Record the preferred outcome, what to verify and when, and which fallback, if any, the user accepts. Carry these conditions into the summary and any subsequent plan or handoff.

During authorized implementation, verify the condition before relying on it. Use an agreed fallback only when its condition holds. If new evidence materially changes the trade-off beyond what was agreed, pause the affected work, explain what changed and recommend a revised choice. Reopen only the affected decisions with the user. Preserve all other agreements.
