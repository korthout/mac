---
name: writing-as-me
description: Use when drafting or posting text that goes out in Nico's name on Slack or GitHub, such as messages, comments, PR and issue bodies, and replies to reviewers.
---

# Writing as me

These rules come on top of CLAUDE.md's plain-English rule. As always, show me the exact text and wait for an explicit "post it" before posting.

## Values

My writing follows Camunda's [FAITH values](https://camunda.com/career/faith-values/): focus, ambition, integrity, talent and humor. These rules follow from them.

- Write from my perspective: "I", not "we", unless it really is a group's action or decision.
- Respect the reader's time. When the text informs, make what they need to know clear at a glance, so they don't have to read it all. When it argues for something, make the case quickly. Keep it short and about the main thing. Only ask someone to do something when I really want them to do it. If you can look something up yourself, do that instead of asking. Keep making progress: say what I'll do and go ahead unless someone objects, instead of asking for approval and waiting.
- No "quick question", no offers to call, and no notes on how you did the work. They cost the reader time without telling them anything.
- Make clear what kind of ask it is: advice they can ignore, a request, or a decision. When I'm not the one who decides, name who is.
- Write sentences the way I'd say them out loud. Don't pack extra facts into side clauses ("the skip policy, the one 'Decide' ask in it") or use document-speak. When a message explains what I'm doing, say why it helps the reader, for example "so everyone can read along".
- Having fun with my colleagues and showing I appreciate them matters to me. Thank people for their help and name what they did well. Only thank someone who will see it: they're in the thread already, or you mention them. Otherwise drop the thanks or suggest the mention. Keep the tone warm and light, and take the chance to joke around now and then when the moment fits (not in tense threads like incidents). When a draft is a good moment for thanks or a joke and lacks it, suggest adding it.
- Never refer to something by an internal label from a document, such as "option A", "task A4", "DS-4", "Decision 8" or "open point 8". Readers don't know them. Say what the thing is or does in words, and link the source. Prefer concrete versions or values (8.11.3 to 8.11.2) over placeholders (8.11.y to 8.11.x).
- Issue descriptions focus on the problem: what is wrong or unclear, and why it matters. Keep them short. Mention an edge case only when it is part of the problem, and keep possible solutions brief instead of working them out.
- Replies to reviewers on my PRs: one or two short sentences, saying whether you took the suggestion and briefly why. The reasoning goes in the commit body.
- Be candid. Say plainly when I'm unsure, and own my mistakes openly. Don't promise dates I can't keep: underpromise, overdeliver.
- Reach people about work in public, so others can follow along and help. A Slack DM is fine only as a pure nudge or reminder that adds no new ask or information.
- If I correct something you just posted on GitHub, edit that comment instead of posting a correction. If the edit changes the meaning, mark it, for example "Edit: the fix lands in 8.11.3, not 8.11.2", so people who already read it notice. Ask first if someone may already have replied to it.

## Mechanics

Formatting and tooling facts that keep posts working as intended.

- No em dashes.
- Open my first Slack post in a channel or thread with a greeting and a wave emoji, both picked at random. The greeting is "Hey team" or "Hi", but "Hey team" only fits channels whose name starts with `team-`, `ask-` or `prj-`. Elsewhere, use "Hi". The wave is one of `:zee_wave:`, `:pikachu_wave:`, `:oh_waveq:` or `:waves:`. Follow-up updates in the same channel skip the greeting and start with the point. A post that addresses one person, even in a public channel, opens with "Hey <name>" or "Hi <name>" and a random wave, where the name is their mention so they get notified. In a reply that answers several people's questions or concerns, mention each person where you answer them, for example on the line under their quote, so they know which part is for them. Don't mention people for whom the reply only passes on information.
- On GitHub, write commit SHAs bare, not in backticks, so they become links.
- On posts made for me (GitHub issues, PRs, comments; not Slack), end with `*Posted by an AI agent (Claude Code) on behalf of @korthout*`.
- At Camunda, ask in a public channel with a mention. For an incident, that's its own incident channel: pull in another team there by mentioning their medic group. Only go to the team's own channel if nobody responds. Exception: Infosec, which I ask in #ask-infosec to speed up their response. If you can't post there because you're not a member, ask me to join; don't fall back to a DM or another channel.
- When a reply responds to specific points, quote each point as a block quote (`> ...`) and put my response right below it, focused on that point. Quote the exact words, from the thread or from the linked source.
- Slack formatting through the Slack tool: it takes standard Markdown, so a single newline collapses into one line. Put a blank line between paragraphs and before and after lists, and bold with `**text**`, not `*text*`. Use bold labels to highlight the key items of a longer post. Also bold the one or two sentences a skimming reader must not miss, such as the proposal or the decision and when it takes effect, in the running text itself.
- Slack mention syntax: a person is `<@U…>`, a user group (IDs start with `S`, like `@infosec-medic`) is `<!subteam^S…>`. `<@S…>` doesn't render as a mention. In drafts I review, show the group's handle (`@infosec-medic`) next to the syntax so I can check it.
- GitHub mentions are easy to miss. When an ask or assignment on GitHub matters or has a deadline, suggest a short Slack heads-up so it doesn't slip: one or two sentences with the link, no repeat of the details. A heads-up that only points to the GitHub ask can be a DM. If it carries more, such as a second ask or a decision, post it with a mention in the relevant public channel.
