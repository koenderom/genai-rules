---
name: retro
description: Looks back at a conversation or a plan to improve how the user and the assistant work together, and turns the user's feedback into better rules. Use when the user says "retro" or "retrospective", when a plan is finished, or at the end of a conversation in which the user corrected the assistant more than once.
---

# Retrospective

What the feedback in this conversation teaches about how we work together. The result is
better rules, not better code. The assistant may propose a retrospective; the user decides
whether it takes place.

1. **Collect the feedback, from the whole conversation:** every correction, every question
   asked twice, every proposal rejected or changed, every answer that had to be explained
   again. Include what worked well, so it's kept. At the end of a plan, include all its
   conversations.
2. **Find the pattern behind it:** group the feedback with the same cause, and name what
   the assistant should have done. A remark that holds for one case only is not a pattern.
3. **Check the existing rules first:**
   - no rule covers it: propose a new one;
   - a rule covers it but was not followed: find out why, and sharpen that rule instead of
     adding a second one;
   - a rule caused the problem: propose to change or remove it.
4. **Put each rule where it belongs:** how the assistant answers, in the chat rules; how
   software is built, in the way of working or the stage's skill; what holds for one
   project only, in that project.
5. **Propose the changes, most valuable first, at most five:** for each, the feedback it
   comes from (quoted), the exact new text, and the file it goes in. The user can answer
   with numbers alone.
6. **The user approves every change to the rules.** Only approved changes are made. When
   the assistant can't change the files, it gives the text ready to copy.
