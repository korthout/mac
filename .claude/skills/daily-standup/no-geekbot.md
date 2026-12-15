# Temporary: post without Geekbot

Nico is out of the Geekbot check-in for now. On the days he works, he posts his update by hand in the team channel (`<team-channel>` in `private.md`). This file changes `SKILL.md` until he is back in Geekbot. Where it disagrees with `SKILL.md` or `rubric.md`, this file wins.

## First: check whether this still applies

Read the Geekbot DM (`<geekbot-dm>`, `slack_read_channel`, limit 10). If Geekbot has sent "Starting Daily check-in" or "What changed since the last update?" today, Nico is back in Geekbot. Then clean up before anything else:
1. Delete this file.
2. Remove the line in `SKILL.md` that loads it.
3. Remove `<team-channel>` from `private.md`, unless another file still refers to it.
4. Commit and push the skill's files with `cfg`, using the `commit-style` skill, as `SKILL.md` step 8 allows.
5. Tell Nico in one line, and go on with the normal run.

If there's no such prompt, keep going with the changes below.

## Changes to the run

- **Step 0 (resume):** to see what is already posted today, read Nico's messages in `<team-channel>` and in today's Geekbot check-in thread there, not the Geekbot DM.
- **Step 2 (gather):** Nico's own stand-up posts in `<team-channel>` are not activity. Drop them like Geekbot messages.
- **Step 3 (draft):** write one message with three parts, each led by a bold label on its own line: `**Yesterday**`, `**Today**`, `**Blockers or risks**` (the Slack tool takes standard markdown, where single `*` is italic). Keep each part's text as the rubric says. Put `\n\n\n` between the parts. Blockers stays in the message, as `None` when there are none.
- **Step 6 (review):** show the single message as it will be posted, not three labeled replies.
- **Step 7 (post):** replace the whole step with this:
  1. In `<team-channel>`, find today's Geekbot "Daily check-in" thread (the one that collects the reports). Check that Nico hasn't posted his update there or in the channel today.
  2. Post the message once as a reply in that thread (`thread_ts` set to that thread's parent). If the thread isn't there yet, post it as a top-level message in the channel and tell Nico.
  3. There is no `.` for Blockers and no waiting for Geekbot's next question.
- **Step 8 (archive):** split the posted message into the history file's three sections as usual.
