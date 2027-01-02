---
name: planning-and-tracking
description: Rules for planning and tracking. Use when adding to, ordering or picking from the backlog, when recording a decision or a finished item, and at check-ins with the user.
---

# 2. Planning and tracking

What gets done in which order, what was decided along the way, and what was learned.

1. **One ordered backlog.** Work is picked up from the top; the order is the user's.
2. **Known bugs come first:** every known bug is fixed before any new function is added;
   it goes at the top of the backlog as soon as it's found.
3. **Backlog items are atomic and as small as possible:** each can be finished, reviewed
   and closed on its own.
4. **Extend an item before adding one:** before a task goes into the backlog, check
   whether an item covers it already, even in part; if so, extend that item.
   Why: no duplicates, and related information stays in one place.
5. **A minimal working version first, then small increments:** start with the smallest
   implementation that works end to end, so feedback comes early, on something real.
   Grow it from there in small batches, each pull request one addition or one correction
   that stands on its own, so it's easy to review.
6. **A check-in with the user every three to five finished items:** a quick confirmation
   or a reordering.
   Why: the work can't wander off far before the user can correct it.
7. **Three records, each with one job:** the backlog (what is still to do), a status
   record (what is done; a finished item moves there), and a decision log (the questions
   asked and the answers given).
8. **A backlog item refers to the rules that apply to it instead of repeating them:** an
   item "review the database code" points to the review rules.
9. **Planning notes that contain personal information stay in a private place,** apart
   from anything published.
10. **Every plan includes a retrospective as its final step,** run with the
   [retrospective](../retro/SKILL.md) skill: the user's corrections and feedback,
   generalised into rules for every project, which the user approves one by one.
