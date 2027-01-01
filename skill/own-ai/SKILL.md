---
name: own-ai
description: Hand a side job to the user's own uncensored chat model, which runs on a graphics machine in the user's own AWS account (the folder ~/own-ai). Use when the user says "ask my own AI", "use my own model", "let the uncensored one answer", wants a second opinion from a model that does not refuse, wants private text kept away from AI companies, or has a big pile of simple text work (sort, tag, shorten, rewrite) for it. Also for "is my AI machine on", "stop it", "what did it cost".
---

# The user's own AI

A chat model (Muse Glimmer 1.5, 30B, uncensored, packed to 15 GB) on a machine that exists only while it is used. Everything goes through
`~/own-ai/own-ai`.

## Before a job
1. `~/own-ai/own-ai status`. If it is off, say what an hour costs and that it takes about 5 minutes to start, then wait for a yes.
   A single question costs about 30 cents that way, so collect a few jobs first.
2. `~/own-ai/own-ai start`

## Hand over a job
```bash
~/own-ai/own-ai ask "Give me five blunt objections to this offer: ..."
cat notes.txt | ~/own-ai/own-ai ask "Shorten this to ten lines. Keep every number."
```
- It sees only what you send. It cannot open files, browse or remember the last question. Put everything it needs into the message.
- One message with its answer fits about 40,000 words when it runs alone, about 10,000 each when four run at once. Cut longer texts into parts.
- For a pile, send up to 4 at the same time. More than 4 only wait in line.
- Other programs can use the address `http://127.0.0.1:8088/v1` (OpenAI format, model name `own-ai`, any key).

## What to give it, what to keep
- Give it: drafts, rewriting, sorting, tagging, summaries of text you send along, blunt opinions, questions that you refuse although the reason is fine.
- Keep: code changes, anything with several steps, facts nobody checks, and news. It knows nothing after February 2026.
- It states wrong things in a sure voice. Check names, numbers and claims before you use them, and tell the user which answer came from it.
- It is the user's model and the user decides what to ask it. Pass the question on as it is, and don't rewrite the answer to sound milder.

## After the job
Ask whether more is coming. If not: `~/own-ai/own-ai stop`. It erases itself after 15 quiet minutes, but stopping now saves about 20 cents.
If AWS does not answer, say that the machine may still be on. Only `OFF` from `status` or `stop` means off.
