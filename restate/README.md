# restate

Restate makes the agent say back your goals and your problem, in your voice, before it does anything. You read a few sentences and see at once whether it understood you.

```text
/restate
```

With no text after it, the skill restates the conversation so far. You can also give it a message, a plan, or a document:

```text
/restate the plan in docs/billing.md
```

If the agent guessed something that you never said, that sentence starts with "I'm assuming". The agent then waits for your correction or your go-ahead.

Use `restate` when you only want to know that the agent understood you. If you also want a target, a proof, and a plan, use [`moonshot`](../moonshot).
