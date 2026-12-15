# Temporary: post without Geekbot

Nico is out of the Geekbot check-in for now. On the days he works, he posts his update by hand in the team channel (`<team-channel>` in `private.md`). This file changes `SKILL.md` until he is back in Geekbot. Where it disagrees with `SKILL.md` or `rubric.md`, this file wins.

## First: check whether this still applies

Read the Geekbot DM (`<geekbot-dm>`, `slack_read_channel`, limit 10). If Geekbot has sent "Starting Daily check-in" or "What changed since the last update?" today, Nico is back in Geekbot. Then clean up before anything else:
1. Delete this file.
2. Remove the line in `SKILL.md` that loads it.
3. Remove `<team-channel>` and `<updates-thread>` from `private.md`, unless another file still refers to them.
4. Commit and push the skill's files with `cfg`, using the `commit-style` skill, as `SKILL.md` step 8 allows.
5. Tell Nico in one line, and go on with the normal run.

If there's no such prompt, keep going with the changes below.

## Changes to the run

- **Step 0 (resume):** to see what is already posted today, read Nico's replies today in `<updates-thread>` (see `private.md`), not the Geekbot DM.
- **Step 2 (gather):** Nico's own stand-up posts in `<team-channel>` are not activity. Drop them like Geekbot messages.
- **Step 3 (draft):** write one message with three parts, each led by a bold label on its own line: `**Yesterday**`, `**Today**`, `**Blockers or risks**` (the Slack tool takes standard markdown, where single `*` is italic). Keep each part's text as the rubric says. Put `\n\n\n` between the parts. Blockers stays in the message, as `None` when there are none.
- **Step 6 (review):** show the single message as it will be posted, not three labeled replies.
- **Step 7 (post):** replace the whole step with this:
  1. Read `<updates-thread>` in `<team-channel>` (see `private.md`): Lev's post asking Nico to post his updates there while he's out of Geekbot. Check that Nico hasn't posted there today.
  2. Post the message once as a reply in that thread. Not in Geekbot's daily check-in thread, where Lev doesn't look for it (2026-12-15).
  3. There is no `.` for Blockers and no waiting for Geekbot's next question.
- **Step 8 (archive):** split the posted message into the history file's three sections as usual.
