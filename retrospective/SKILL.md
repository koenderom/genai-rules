---
name: retrospective
description: Run a retrospective, like a sprint retro, over a whole conversation: find the owner's corrections, additions and feedback, generalise the ones that hold for any project into candidate rules, and propose them as a numbered list for the owner's approval. Use when the owner asks for a retro, or when a plan ends (planning rule 9).
---

# Retrospective

What a conversation taught about the way of working, turned into rules for every
project. Like a sprint retrospective: look back over the whole period, then decide
together what changes.

## Steps

1. **Read the whole conversation,** from its first message, not only what is still in
   the context: for Claude Code, the session's transcript file, compressed parts
   included.
2. **Collect every correction, addition and piece of feedback from the owner:** where
   the owner corrected the assistant, added a requirement or a step, asked why something
   was (not) done, or said what works and what doesn't. Each with where it happened and
   what the assistant had done before.
3. **Generalise each:** what would have prevented it, or kept it, in any project? Keep
   only what holds across projects, as a best practice. Leave out everything
   project-specific: the project's requirements, its configuration, its domain, its
   people and names (genai-rules never names a project).
4. **Check each candidate against the rules:**
   - already covered: then why it was missed (the rule unclear, without a trigger, in
     the wrong place) and how to sharpen it;
   - new: in which skill, and in which part of it, it belongs.
5. **Propose a numbered list, for the owner's approval:** per candidate the rule, in the
   rules' own style; where it goes (skill and part, or the rule it sharpens); and the
   corrections it comes from, in a few words. Recurring themes first.
6. **Add only what the owner approves,** as one pull request in the rules repository,
   which the owner merges.

## Rules

7. **The owner's words, not the assistant's interpretation, are the evidence:** quote
   or closely paraphrase each correction.
8. **A theme that recurs weighs more** than a single remark; say how often it came up.
9. **No rule for a one-off slip** that an existing rule already covers clearly: list it
   as "covered", with the rule's number.
10. **Short:** one line per correction, a few lines per candidate rule.
