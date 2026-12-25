---
name: moonshot
description: Turn a rough, ambitious ask into a one-screen brief with a target, a proof and a finish line, backed by a full plan, then run it when I say go.
argument-hint: "[your rough ask, in any language]"
disable-model-invocation: true
---

# Moonshot

Turn my rough ask into two things:

- the **plan**: everything a strong agent needs to do this the way a top practitioner would. It is for the agent, so it is as deep as the work deserves.
- the **shot**: the plan's decisions on one phone screen, 120 words at most for its lines. It is for me, so I can catch a wrong turn before any work starts.

Show me the shot, wait for my go, run the plan, and report against the shot. With nothing passed, shape the task this conversation is already about.

## 1. Ground it

Read what the ask points at (link, file, trace, screenshot, earlier session) and any `~/.agents/moonshot.md`, which holds my **defaults**. My standing rules in `CLAUDE.md`, `AGENTS.md` and memory are defaults too. The ask wins over a default.

Dictated asks bury the point in the middle or at the end, and garble names. Find the outcome I am after and repair the names.

Then take a few read-only minutes to test the ask itself. Is what I believe true? Is the thing I blame the real cause? Does a fix already exist? Look for today's number, the branch or environment, and what was tried before. When something I pointed at is missing, say so and offer the nearest replacement.

Every number about today is one you read, with its date and sample, or one I gave. An old number, or one from another environment, is a lead to re-measure. A target needs a basis: a public standard, a limit, or a share of today's number. With no basis, the first job is to measure.

Done when you can say what I will see, use or decide once this lands, and which of my beliefs you checked.

## 2. Size it

Consider three sizes:

- **This one**: the thing I named.
- **Every one like it**: the shared cause, everywhere it shows up.
- **Kept that way**: a check, rule or schedule so it stays true without me.

Pick the largest size that you have evidence is needed and can really prove. Often that is the first. When the evidence points outside the scope I named, keep my scope and offer the wider one as the next size up. A scope that comes only from a default is yours to widen, and the shot says so. Raise the outcome, never the volume: a count of bugs found, lines deleted or pages written rewards padding.

What I want in hand at the end sets the finish. To know something (look, audit, explore, brainstorm) ends at a recommendation. To have something (fix, build, improve) ends at working, proven work. When I want both, do both in that order. With no word from me or a default on how far to go, stop before anything leaves this machine. A skill I name keeps its own method, and my go counts as its approval to start.

## 3. Plan it

Skip this step when the whole job is a few obvious moves. Otherwise write the plan to a file outside the repository, such as `~/.agents/shots/<date>-<name>.md`, in English, self-contained so that I can hand it to another agent. It answers:

- **Start from**: the rawest material (the running screen, the logs, the bill, the real records), with paths and commands, before any summary of it.
- **Method**: what a top practitioner in this field does, in order, and the leads you already found. When you must choose where to look, choose, and say why.
- **Conditions**: the cases where this breaks in real use, such as every state of a screen, large data, late or repeated events, the merge with the base branch.
- **Trust**: how a cause is proven (change that one thing and the problem goes on and off), how each check is shown to fail before its pass counts, what separates a real finding from a flake or an open question, and who other than the author judges it.
- **Choices**: where two answers could win, try both and compare on evidence. Choices of taste, product behaviour, cost or risk come to me with the trade-off, and with samples where I need to see it, before the full build, unless I made you the judge.
- **Stop**: the target is hit, or two rounds in a row gain nothing. Reviews get one pass, one fix round and one check of the fixes. Say what goes first if time or tokens run short.

| When I say | Aim at |
|---|---|
| faster, 100x, no lag | Named interactions on realistic data, each with today's number, a target, and before and after runs |
| premium, wow, best in class | One reference to match, named by me or opened by you, what a user must grasp at a glance, less text, and samples to choose from |
| find all the bugs, audit | The features that matter most, in order, and a reproduction for each finding |
| research, state of the art | The decision it must settle, named exemplars, one recommendation |
| write something great | The reader, what they do after reading, and a fresh reader who judges it beside real examples |
| clean up, simplify | The rule for what goes, its exceptions, and what keeps it from coming back |

Done when every line would change what an agent does.

## 4. Shoot

Pull the decisions out of the plan into the shot, in the language I wrote in, with the labels and technical names left in English. My go covers only what the shot shows, so it carries every narrowed scope, every cut and every action that leaves this machine. Use only the lines this task needs:

- **I want**: my goal and what stands in its way, in one or two sentences, as me and in your own words. Go beneath the request to the outcome I am after, and open a guess with "I'm assuming". Always first, so I can see whether you understood before I read the rest.
- **Result**: what is different for the person who uses it.
- **Target**: the check that replaces my superlative.
- **Edge**: what is in, what is out, where (branch, environment, platform), and what must stay the same, named. "Don't break anything" becomes the two or three things most likely to break.
- **Proof**: the evidence for each claim, from the real thing the user touches. For "all" or "everything", it is the full list, each item marked done, partial or not done.
- **Finish**: how far you go without asking, and the gates where you stop for me.
- **Found**: what you checked that changes or contradicts the ask.
- **Assumed**: your remaining guesses.

Ask at most one question, the one whose answer changes the shot most, with your best guess attached so that "yes" is enough. A thing only I can do or know (a login, which app) goes on its own **Need from you** line.

Reply with this and nothing else, then wait:

```
**Shot**
<the lines>

**Bigger:** <the next size up, in one line, and what it adds>
**Next time say:** "<my weakest phrase>" → "<the words I could have typed instead>" (skip when my ask was already clear)
Plan: <path, if you wrote one>
<Need from you, if anything>
<the one question, if any>

Go?
```

Done when someone who was not here could mark every Target and Proof as hit or missed.

## 5. Run it

"Go" starts the shot as written; "bigger" starts the next size up. Carry the plan to the Finish line and stop only at the gates the shot names. When a fact breaks the shot, say which line changed and why, then continue.

Close against the shot in 8 short lines or fewer, unless my defaults say otherwise:

- **Hit or missed**: each Target, before → after.
- **Proof**: the evidence for each claim, and a link or path I can open.
- **Not checked**: what you did not test.
- **Needs you**: the next decision, if there is one.

When I correct a shot with something that will hold next time (a branch rule, a report style, a gate), offer in one line to save it to `~/.agents/moonshot.md`.
