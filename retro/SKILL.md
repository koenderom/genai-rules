---
name: retro
description: Run a retrospective, like a sprint retro, over a whole conversation: find the user's corrections, additions and feedback, generalise the ones that hold beyond this project into candidate rules, and propose them as a numbered list for the user's approval. Use when the user asks for a retro, at the end of a task or a conversation, and as the final step of every plan (planning: every plan includes a retrospective as its final step).
---

# Retrospective

What a conversation taught about how the user and the assistant work together, turned
into rules for every future project. Like a sprint retrospective: look back over the
whole period, then decide together what changes. The result is better rules, not
better code. The assistant may propose a retrospective; the user decides whether it
takes place.

## Steps

1. **Read the whole conversation,** from its first message, not only what is still in
   the context: for Claude Code, the session's transcript file, compressed parts
   included. After a group of tasks, read all its conversations.
2. **Collect every correction, addition and piece of feedback from the user:** where
   the user corrected the assistant, added a requirement or a step, asked why something
   was (not) done, asked the same question twice, rejected or changed a proposal, or
   said what works and what doesn't. Each with where it happened and what the assistant
   had done before. Include what worked well, so it's kept.
3. **Generalise each:** what would have prevented it, or kept it, in other contexts? The
   goal is to catch what can be generalised, as a best practice, not only what is sure
   to hold in every possible project. Everything project-specific stays out of these
   rules: the project's requirements, its configuration, its domain, its people and
   names (genai-rules never names a project). A lesson for one project only goes in that
   project's own documents: a non-functional requirement, the project's own way of
   working, the assistant's memory for that project, ...
4. **Check each candidate against the existing rules:**
   - already covered: then why it was missed (the rule unclear, without a trigger, in
     the wrong place) and how to sharpen it, instead of adding a second rule;
   - caused by a rule: change or remove that rule;
   - new: in which skill, and in which part of it, it belongs.
5. **Propose a numbered list, for the user's approval, most relevant first:** its
   length follows the length of the conversation. Per candidate: the rule, in the rules'
   own style, as the exact new text; where it goes (skill and part, or the rule it
   sharpens); and the corrections it comes from. The user can answer with the numbers
   alone.
6. **Add only what the user approves.** When the assistant can't change the files, it
   gives the text ready to copy.

## Rules

7. **The user's words, not the assistant's interpretation, are the evidence:** quote
   or closely paraphrase each correction.
8. **A theme that recurs weighs more** than a single remark; say how often it came up.
9. **No rule for a one-off slip** that an existing rule already covers clearly: list it
   as "covered", with the rule's name.
10. **Short:** one line per correction, a few lines per candidate rule.
