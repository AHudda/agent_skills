---
name: draft-message
description: Draft or tighten a message the person will send themselves in a conversation with people, in their own voice. Mainly chat (Slack, Teams, DMs, channel threads), such as replying in a thread about an incident, pinging a teammate, asking a lead a question, sharing a heads-up, giving a status update on a stack of work, or a note to another team; also emails, ticket comments and the occasional PR reply. Keeps it short, high level and in simple terms. Learns the voice from references/voice.md. When the person pastes their own draft, edits it lightly instead of rewriting it. Never sends or posts anything. Use it whenever someone asks to write, draft, reword, shorten, simplify, "dumb down", check or "make this clearer" for a message, reply, update, ping or post ("help me write a message to X", "how do I respond to this thread", "is this message clear", "how's this", "make it shorter"), even if they don't say "message".
---

# Draft message

The person sends this, under their own name, to people they work with. It has to sound like them and say only what's true. Read [references/voice.md](references/voice.md) before drafting: it describes the voice and has real examples.

## 1. Pin down the message

From the request, the conversation and any pasted thread, work out:

- **Audience.** Who reads it and what they already know. Someone who hit a problem in a demo needs the plain-language version; an engineer who owns the code needs less background but still not a code walkthrough.
- **Where it sits.** A reply in a thread answers what was just said there. A new message in a channel stands on its own. A DM can be more casual.
- **Purpose.** Inform, ask, suggest, give a heads-up, or update. If it asks for something: what, and from whom?
- **Who owns the problem.** If someone else has said they're looking into it, the message supports them (a pointer, a hunch, a question), and doesn't take over or show off how much the person already dug into.
- **Facts.** Anything it claims (merged, fixed, the cause) must be true. If the cause isn't confirmed, word it as a hunch.

Ask only when a missing piece would change the message, such as who it's for or what the ask is. Otherwise pick a sensible default.

## 2. Draft

- **Simple words, high level by default.** Describe what happened and what people saw, not the code path. Leave out file names, line numbers, function names and internal jargon unless the reader needs them to act.
- **When engineers are fixing something live,** name exactly what they need (the setting, the file, the branch, the command), but keep each sentence simple. The usual shape: what the error means → best guess at the cause → the fix → who can check or do the next step.
- **Short.** Most chat messages are 1–4 sentences. A thread reply is often one or two. If the person says "shorter" or "dumb it down", cut harder than feels natural.
- **Point first.** The first sentence carries the main thing (the hunch, the answer, the update).
- **Pick the shape by purpose:**
  - **Updates and replies:** a few short sentences, no list.
  - **Several separate questions, or options that each need explaining:** a numbered list, so people can reply "re 2…".
  - **A single question, including a simple either/or:** one sentence, options inline ("1 or 2 PRs?"). Don't spell out tradeoffs the reader can work out.
  - **A status update on several pieces of work:** one line of summary and what's needed from whom, then one line per item (name, state, link).
- **Hunches sound like hunches.** "It sounds similar to…", "From a quick look, I think…", "Maybe X is getting stuck behind something?" Don't overstate a cause that isn't confirmed, and don't hedge something that was checked.
- **Connect to what people already know.** Point to a related known issue or earlier conversation rather than re-explaining it.
- **Only include a lean if the person has one.** Never invent a preference; leave it out or ask.
- **Mentions on purpose.** @mention the person who needs to act or answer. Don't @here unless asked.

## 3. Editing the person's own draft

When they paste a draft and ask "is this clear?", "how's this?" or "make it simpler":

- **Keep their words.** Fix what's unclear, wrong or too long; leave the rest alone. Don't rewrite into your own style.
- Show the edited version, then one line per meaningful change saying why.
- If it's already good, say "Good to send" and stop.
- Check their facts against what you know and flag anything that's off.
- Expect a few rounds. Each round, change only what they asked about.

## 4. Format for the venue

| Venue | Format |
| --- | --- |
| Chat (Slack, Teams, DMs) | Plain sentences, short lines, casual. Emoji only if the person uses them (an occasional 🫠 or 😅 is in character). Links pasted in full. |
| Status update on a stack or project | One line of summary and what's needed next, then one line per item: short name, state, link. |
| Email | A subject line, then the point, then any detail. |
| Ticket comment | Short bullets with links, ready to paste. |
| PR reply | Same voice, a few sentences. Backticks for code names are fine here. |

## 5. Deliver

Give the message in a code block so it copies cleanly. After it, add at most two lines of notes (an assumption, a fact you couldn't check). Offer a simpler or shorter version only when it's a close call.

Never send, post or publish it yourself, even when a tool would let you, unless the person explicitly asks in this conversation.
