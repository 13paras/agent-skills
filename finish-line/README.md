# finish-line

Finish-line makes the agent write down what "done" means before it starts. The agent then continues with the task, so you do not have to reply.

```text
/finish-line fix the refresh spinner, do not push
```

The agent first shows a short block like this one:

```text
Done means:
- Reproduce the refresh spinner and identify its exact root cause.
- Implement the smallest root-cause fix.
- Verify the same browser flow and preserve existing loading behavior.
- Leave remote state unchanged.
```

The block names three things: the result that you need, the proof that shows it, and what must stay the same.

Use `finish-line` for a task that is already clear. If the request is rough or ambitious and you want to approve a plan first, use [`moonshot`](../moonshot).
