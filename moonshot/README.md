# moonshot

You type a rough request, such as "make this app 100x better". Moonshot turns it into a brief that you can mark as hit or missed. It shows you the brief and waits. The work starts only when you say go.

## What you get

Moonshot writes two things, because you and the agent need different amounts of detail:

- The shot is a card that fits on one phone screen. It is for you, so that you can catch a wrong turn before the work starts.
- The plan is a longer file in `~/.agents/shots/`. It is for the agent. For a small task, moonshot does not write a plan.

## How it works

1. It reads what you point at and tests what you believe. If you say that something is slow, it looks for the real number first.
2. It picks a size: the thing you named, every case like it, or a check that keeps it fixed.
3. It writes the plan.
4. It shows you the shot and waits.
5. When you say go, it does the work. At the end it reports each target as hit or missed, with evidence.

## Example

This example is invented. The numbers show the format only.

```text
/moonshot our checkout is super slow, make it 100x faster and premium
```

```text
Shot
- I want: people to finish paying without giving up. Slow steps get in
  the way. I'm assuming the look matters less than the speed.
- Result: a buyer gets from cart to paid without waiting on a blank screen.
- Target: main content in 2.5 s or less, for 3 out of 4 visits. Today: 4.1 s.
- Edge: web checkout only. Prices, coupons, and saved cards stay the same.
- Proof: the same recording before and after, on a slow phone connection.
- Finish: pull request with green CI. You merge.
- Found: the payment step is fast. The wait is the address lookup.

Bigger: a CI check that fails when checkout gets slow again.
Next time say: "100x faster" → "main content in 2.5 s or less"

Go?
```

Reply "go" to start this card, or "bigger" to start the next size. You can also correct a line first.

## Your own defaults

Moonshot reads `~/.agents/moonshot.md` if that file exists. Put the rules that you repeat in it, such as your base branch, how long replies can be, and when the agent must ask you. Start from [`defaults.example.md`](./defaults.example.md).

If you install the skill by hand, this command copies the example from the root of this repository:

```bash
cp moonshot/defaults.example.md ~/.agents/moonshot.md
```

The command replaces an existing `~/.agents/moonshot.md`.

## How it was tested

I built moonshot from patterns in about 4,500 of my own past messages to coding agents. Then I compared it with a prompt skill that I already used.

The first version wrote only the card, and it lost. Two blind judges, both AI models, preferred the briefs from the other skill. The second version added the plan file. Two blind judges compared the results for six requests, and both preferred moonshot, with 65% and 70% confidence. Moonshot was easier to correct in all six cases. The expected quality of the work was about even.

This is a small test on the messages of one person. The judges read the briefs, but nobody ran a brief to the end. I also made small changes after the test, and the "I want" line is one of them.

## Credits

The questions behind the plan, such as what a top professional does and which raw material they start from, come from the `sharpen` skill in [pstack](https://github.com/backnotprop/pstack). The "I want" line comes from [`restate`](../restate).
