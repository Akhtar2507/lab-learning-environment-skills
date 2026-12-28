❯ write a summary of learned skills

● Skill(post-task-retro)
Loaded skill

I'll check what the repo shows about the work, since this session has no earlier task to draw on.

  Ran 3 shell commands · 2 failed

The lab as a whole isn't finished, so this retro covers only the part that is: the post-task-retro skill. I based it on your files, because we haven't done any earlier work in this session.

Outcome

- What I finished: I wrote post-task-retro/SKILL.md and installed it in ~/.claude/skills/. There is an identical copy in the lab repo, not yet committed.
- How I verified it: I typed "write a summary of learned skills" in Claude Code. The skill loaded and produced this note.

What I Learned

- Worked: Putting an exact trigger phrase in the description made the skill load without my naming it.
- Risk or mistake: I only tested a phrase copied word for word from the description. That doesn't show it loads on other wording, such as "I'm done, what should I remember?", or stays quiet when it should. The brief asks for it to work even when nobody says "retro".
- Reusable rule: Test each skill with one exact phrase, one reworded phrase and one phrase that should not trigger it.

Still open in the lab

- error-autopsy/ and weekly-skill-review/ are empty folders, with no SKILL.md yet.
- lab_proof.md doesn't exist yet. You can use this note as the example output for the first skill.

The lab asks you to write the skill bodies yourself, but I can review your drafts for vague triggers and missing boundaries.

Do you want to finish the other two skills first, or stop here and keep this as the retro for skill 1?

Baked for 17s · done 23:39

recap: You're building three reflection skills for the lab; post-task-retro is installed and its test run produced a retro. Next, write the error-autopsy skill yourself. Waiting on you: whether to finish error-autopsy and weekly-skill-review first, or stop here. (turn off recaps in /config)

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
❯ keep this as the retro for skill 1
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

## Skill 2: error-autopsy
Path: ~/.claude/skills/error-autopsy/SKILL.md
Trigger phrase: "I got an error: cp: cannot stat..."
What I changed in the description: ...
Quiet test: ...

Output:
(paste from Symptom to Cause and fix)

One improvement: ...

  ⏵⏵ auto mode on (shift+tab to cycle)

 Ran 1 shell command

This repo is a bootcamp lab called Reflection Skills. The goal is to write three small skills for a coding assistant that help you learn from your work. There's no application code, just Markdown.

The three skills

┌─────────────────────┬───────────────────────────────────────────────────────────────────────────────────┬─────────────────────────────────────────────┐
│        Skill        │                                      Purpose                                      │                 Status here                 │
├─────────────────────┼───────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────┤
│ post-task-retro     │ Short note after a task: what was finished, how it was verified, and one reusable │ Committed, with example output in           │
│                     │  rule                                                                             │ lab_proof.md                                │
├─────────────────────┼───────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────┤
│ error-autopsy       │ Work through an error: symptom, guesses, smallest check, then cause and fix       │ Drafted, not committed; no proof recorded   │
│                     │                                                                                   │ yet                                         │
├─────────────────────┼───────────────────────────────────────────────────────────────────────────────────┼─────────────────────────────────────────────┤
│ weekly-skill-review │ Group the week's retros and errors into themes and pick one thing to practise     │ No SKILL.md in the repo yet                 │
└─────────────────────┴───────────────────────────────────────────────────────────────────────────────────┴─────────────────────────────────────────────┘

The other files
- instructions.md: the lab steps and links to the three starting briefs
- rubric.md: the 11 criteria your submission is graded on
- lab_proof.md: your evidence, which needs install paths, one example output per skill, and what you changed in each description so it triggers
- README.md: how to submit

How it works: you fork the repo, write each SKILL.md, and install it where your assistant loads skills (for Claude Code, ~/.claude/skills/). Then you run each one at least once, record the proof, and open a pull request. An AI reviewer checks it against the rubric.

The lab asks you to write the skill bodies yourself and use AI only for review, debugging, or critique. I can review your error-autopsy draft or help you test its triggers, but the writing should be yours.
