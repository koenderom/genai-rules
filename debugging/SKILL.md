---
name: debugging
description: Rules for finding and fixing a bug. Use when a test fails unexpectedly, when a program crashes or gives a wrong result, or when a bug is reported, before any fix is proposed. Not for a new test that fails on purpose because its code isn't written yet.
---

# Debugging

How a problem goes from a symptom to a fix. The steps are done in this order.

1. **Root cause first:** no fix is proposed before the root cause is confirmed.
2. **Reproduce the failure reliably:** find the input and the steps that make it fail
   every time, and put them in a test where possible. If it can't be reproduced, collect
   more facts; don't guess.
3. **Check recent changes first:** code, dependencies, configuration and environment. What
   changed since it last worked is the most likely cause.
4. **Narrow the scope until one part of the code is left:** refine the reproduction and
   inspect the code, in turns. Each round makes the failing case smaller or rules out a
   part of the code.
   - **One hypothesis at a time:** state it ("X causes this, because Y"), and test it with
     the smallest possible change. If it's wrong, undo that change before the next one.
   - **With several components, log what goes in and what comes out of each,** in one run.
     The logs show where the data goes wrong; inspect that component next. Remove the
     extra logging afterwards.
5. **Confirm the root cause:** state which code causes the failure and why, and show it
   with evidence. A cause that explains only part of the symptoms isn't confirmed.
6. **Add at least one dedicated unit test, designed around the root cause:** it fails
   because of that cause, not for another reason.
   - **The test that failed first stays as it was:** it may catch other problems too. For
     the search, refine a copy.
   - From here on, neither test is changed (review and testing: tests come first,
     and a test is never changed to make it pass).
7. **Fix the root cause, not the symptom,** until both tests pass. Then run all tests.
8. **After three failed fixes, stop and question the design:** the problem is probably in
   the structure, not in one place. Tell the user what was tried and what each attempt
   showed, and go back to architecture and design.
9. **When the cause lies outside the code** (another system, the network, timing, ...):
   - inform the user: what was checked, what was ruled out, and what remains uncertain;
   - record it where the next person looks;
   - propose how the program handles the failure (a retry, a time limit, a clear
     message, ...), and which logging would show the cause next time.
10. **The commit message names the problem that the fix solves,** and the pull request
    refers to it (implementation: a commit message says only what the code doesn't).
11. **Could a rule have prevented it?** For every bug, found during development or after
    release: check the existing rules.
    - A rule that would have prevented it: find why it wasn't applied, and fix that too.
      Existing code older than the rule that breaks it is considered for refactoring,
      everywhere it does, unless there is a strong reason not to (way of working: a
      remark about one place is a rule for every place it applies).
    - No rule would have: propose one that prevents this kind of bug, to the user.
    - A new rule states a well-known best practice, by its usual name (e.g. database
      normalization, fail fast), not the case at hand: rules for one project or one bug
      pile up and no longer get read.
12. **A bug found after release gets a read-out to the user,** once it's fixed: what
    happened and what it affected, the root cause, the fix, what prevents it next time
    (the rule check above), and what is still open.
13. **Code written for debugging is code:** a tool, a script or a data repair, even one
    run once and never committed, follows the same rules as the program (review and
    testing: all code, one-off code too). Exempt: temporary changes that isolate the
    problem during the search for the root cause; they are undone before the fix.
    - **A data repair goes through the program's own functions as much as possible,** not
      an ad-hoc set of instructions; it first runs on a backup or a copy, and the
      program's checks run on the repaired data before it's used again. Why: the
      program's code carries what is known about the data and stays consistent with it;
      a hand-made change risks an inconsistent state.
