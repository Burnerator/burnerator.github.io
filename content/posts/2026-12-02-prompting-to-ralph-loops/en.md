---
title: From chatting with AI to the forge: ralph loops and independent judges
date: 2026-12-02
summary: Asking an AI for code in a chat deflates fast — the context gets muddy and the same agent that writes grades its own work. We walk through the jump to a "ralph loop" — a fresh apprentice each round — with an independent judge, and how, if you pay for several AIs, to run a council that decides by consensus.
tags: forge, ralph, agents, review, multi-model
mascot_says: One apprentice tires and tangles. Three fresh apprentices and a master who never touches the hammer — that's a forge.
---

**Short version:** "chatting" with an AI to build software works for a while, then deflates: the context gets muddy and the same agent that writes ends up saying its own code is fine. The alternative is a **ralph loop** — a **fresh** agent each round, carrying no accumulated bias, pushing toward "done" — with an **independent judge** (a different model) that approves or asks for changes. And if you pay for several subscriptions (Claude, OpenAI, Gemini, Copilot), you can run a **council**: each model reviews cold, and consensus decides. In our own forge, that council caught a security hole the writing agent was ready to ship.

## What goes wrong with "chatting" to code

You paste an error, the AI suggests, you paste the next one, and on you go. At first it flies. But:

- **The context rots.** The longer the conversation, the more noise the model drags along: it mixes old attempts, contradicts itself, "remembers" things that already changed.
- **Judge and defendant.** The same agent that wrote the code is the one saying it's fine. It's biased: it knows what it *meant*, so it forgives itself.
- **You babysit.** You end up reviewing every step by hand.

## The ralph loop: a fresh apprentice each round

The idea (popularized as "ralph") is simple: each iteration starts a **fresh agent with no memory of previous rounds**, a clear goal — "make this pass the tests and the review" — and the current state of the work. It takes its round, leaves the result, and "dies." The next round is a different fresh agent.

- **The context doesn't rot:** every round starts clean.
- **No bias builds up:** nobody falls in love with their own code from three rounds ago.

It converges better than an endless chat, because each round attacks the real state of the work, not the conversation.

## The independent judge: the writer doesn't approve

The quality jump isn't just iterating; it's **separating the writer from the judge**. In the forge, the agent writes, and **a different model** reviews the diff cold and issues a verdict: approve, or changes. Two rules:

- **The judge is never the author** and carries none of its context. It gets only the diff.
- **The judge doesn't decide the merge:** it proposes; the human decides.

Why does it matter? Because an independent judge sees what the author won't. In one of our rounds, the judge flagged that the security gate itself could be bypassed in a specific case; the writing agent was treating it as fine. The judge was right — so it didn't ship.

## The multi-AI council: use your subscriptions

Here's the trick if you pay for several AIs. A single judge gets things wrong too — or gets stuck, finding ever-rarer edge cases without ever closing. The fix is a **council**. For the closing calls ("is this done, or is something still missing?"), you ask several models **cold** — each sees only the diff and the findings, none wrote the code — and **consensus decides**:

- **Claude** (a brand-new instance, without the orchestrator's context),
- **Codex (OpenAI)**, **Gemini**, and **GitHub Copilot**.

Different models catch different things, and consensus **breaks the single-judge loop**: when three of four say "fix this first," you fix it; when they say "it's done, the rest are issues," you close. You run them through their **CLIs** on your subscriptions, so the cost is quota, not metered API.

## Guardrails (don't do this without them)

- **Never merge without a human.** The loop and the council propose; you open the door.
- **A round cap.** So you don't chase infinite edge cases: at the cap, you close, or you stop and write it down.
- **The judge, isolated from the code it reviews.** If the judge runs the PR's own code, the PR can rig its own verdict. Trusted tools for the judge, the diff as data.
- **Nothing private to the cloud**, and nothing sensitive in what gets published.

## Getting started

The forge is our lab; what we learn there we take to **[AI-dev-forge](https://github.com/Burnerator/AI-dev-forge)**, an open template (work in progress) with the rules, *skills* and *gates* to set up this flow in your own project. Start small: one repo, the loop with a fresh agent per round, a judge from a different model, and you with the last word on the merge.
