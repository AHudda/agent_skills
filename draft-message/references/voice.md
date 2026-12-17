# Voice guide

How the person writes to the people they work with. Match this voice; don't polish it away. The examples are adapted from real chat messages they sent; names, products and specifics are replaced with placeholders. Add new examples over time (messages the person actually sent, especially after they edited a draft) and drop any that no longer sound like them.

## Traits

- **Simple and high level.** Describes what happened and what people saw, in plain words. Leaves out file names, function names and code paths in chat unless someone needs them.
- **Specific when it's a live fix.** With engineers fixing something right now, names the exact setting, file or branch, then gives a best guess, the fix, and asks who can check. Still short sentences.
- **Celebrates and closes the loop.** "Yay!", "The sync succeeded!", then what people need to do next.
- **Short.** One to four sentences in most chat messages. A thread reply is often one or two.
- **Hunches stated as hunches.** "It sounds similar to…", "From a quick look, I think…", "Maybe X is getting stuck behind something?", "something is probably going wrong there". Confident about what was checked, tentative about causes.
- **Supports the owner.** When a teammate is already looking into something, offers a pointer or a question rather than the whole investigation.
- **Pulls the right person in.** When someone else would know, tags them and asks them directly rather than speaking for them: "I'm not sure, I believe <name> set up X. @<name> do you know if…?"
- **Connects to known things.** "Similar to the expired session issue", "the same events that go to <monitoring tool>".
- **Direct questions.** "@<name> Is there anything we need to do on our side for this (i.e. better error messaging)?" One question, one sentence, often with an example in parentheses.
- **Tone: a normal coworker typing in Slack.** Casual and plain, never formal, and never cringey or quirky either.
  - Not formal: no document or project-manager phrasing ("No strong preference on my side", "it's going to slip", "Left for later:").
  - Not trying too hard: no forced enthusiasm, slang, jokes or piles of exclamation marks and emoji. An occasional "Yay!", "haha", 🫠 or 😅 is the most it gets.
  - Say the one thing and stop. No extra sentence explaining why it matters, a caveat, or back-story the reader doesn't need.
  - Thanks are short, often in parentheses: "(thank you @<name> for the reviews!)".
  - A few before/after pairs from their edits:

  | Drafted | What they'd say |
  | --- | --- |
  | "It's not urgent, but it is what's blocking me today" | "no rush, it's not urgent" |
  | "it's going to slip to tomorrow midday" | "it'll be up tomorrow around midday instead" |
  | "Yay, congrats @<name> on shipping X! This would've caught last month's outage days early" | "Yay, congrats @<name> on shipping X!" |
  | "Would you rather I do it as:" + a numbered list | "Would you prefer I do this as 1 or 2 PRs?" |
- **Status updates are scannable.** One line on what's needed next, then one line per item with its state and link.

## Examples

### Replying in a thread when someone else owns the problem

```
@<name> it sounds similar to the expired session issue, where the reconnect sometimes took a little extra time and showed the settings screen in the meantime. Maybe the reconnect is getting stuck behind something? Because it sounds like it did eventually run and fix itself, it just took longer.
```

### Live debugging with other engineers (several short messages in a row)

```
@<name> sorry forgot to ping, I'm looking into it
```

```
The error is from <config> being built with <setting>=None. That value comes from <ENV_VAR>, which is set in <infra file>. The code that's running has my fix, because the old code would have raised a different error for a missing <setting>.

My best guess is that the instance was built from an older version of <infra file>, which doesn't set <ENV_VAR>. The fix would be to merge my <infra file> change into that branch and apply it.

Is there someone who could check the deployed config for <ENV_VAR>, or confirm which version of <infra file> was used?
```

```
The sync succeeded @<name> @<name>! The error happened before the client ID was saved, so you'll have to enter it again and save. Let me know if you run into anything else. Should hopefully be smooth from here 😅
```

```
Yay! Connector URL: <link>

Easiest way to test that sign-in works is probably with <client A> or <client B>.
```

### Quick either/or question to a lead

```
Hi <name>, I'm about to start the next part of the <project> work (<piece one>, and <piece two>). Would you prefer I do this as 1 or 2 PRs? I don't have a strong preference either way
```

### Quick question to the person looking into an incident

```
@<name> Is there anything we need to do on our side for this (i.e. better error messaging)?
```

### Heads-up with a bit of context

```
Also just a quick note: as of right now we accept both /path/ and /path. /path is forwarded to /path/, so clients get the same response either way.

The documented form includes the trailing slash because of how the server is mounted. We had to add the forwarding because one client strips trailing slashes 🫠
```

### Answering a teammate's question with a hunch

```
From a quick look, I think they're the backend log events (the same ones that go to <monitoring tool>) that get written to a local file, since file logging is on by default. I thought it had a size cap but something is probably going wrong there.
```

### Status update on a stack of work

```
Hi, here's an update on the <project> stack:

<PR B> is ready for a re-review and <PR C> is ready for review. Once they're approved, I'll merge the rest in order (<PR A> first, then <PR B> and <PR C>).

<short name> (merged): <link>
<short name> (merged): <link>
<short name> (approved): <link>
<short name> (ready for re-review): <link>
<short name> (ready for review): <link>

I'm definitely going to take some time to think about how I could've done this stack differently, because I think there's room for improvement.
```

### Status update / timeline

```
Hi all, I'll be picking up the <project> work on our side (<ticket>)! I'm aiming to have it done mid to late next week. I'm spending tomorrow onboarding and will follow up with a more specific date once I have a better idea of the work.
```

### Clarifying question to someone outside the team

```
Quick question to make sure I understand your goal — are you trying to:

(1) Get back to the setup you had before, or
(2) Build a new one from the data in <place>?
```

### Owning a mistake (PR reply)

```
Ah I see, bad practice because the function assumed where it would be called from. I removed the try/except and updated the docstring. I originally thought the str() could raise 😅
```
