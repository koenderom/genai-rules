---
name: review-and-testing
description: Rules for review and testing. Use when preparing or reviewing a pull request, answering review comments, writing or checking tests, and before calling a change done.
---

# 5. Review and testing

How every change is checked before it counts as done.

## Review

### Who reviews

1. **Every change goes through a pull request that the user reviews line by line.** The
   assistant never approves or merges; the user's merge is the approval.
   - Exception, if the user agrees: planning and status notes in a private repository
     go straight to the main branch. Anything that changes the software's behaviour,
     configuration included, still goes through a pull request.

### Before asking for a review: the assistant's own review

2. **Read the whole change as the reviewer will see it,** line by line, in the pull
   request's view.
3. **Check it against what it is for:** the requirement it implements, and how that
   requirement is verified.
4. **Check it against every implementation rule:** names,
   comments, simplicity, consistency with the rest of the code.
5. **Run all automatic checks** (formatting, linting, type checking, dead-code search,
   tests): every one passes, with no warnings left.
   - **Coding style is checked by tools, not by eye:** the language's standard formatter
     and linters (in Python, e.g. ruff), configured in the project and run on every
     change. The reviewer's attention goes to what tools can't judge.
6. **Run the review skills on the changed files** ([skills](../claude/skills.md));
   fix each finding, or say in the description why it stays. These rules win where a
   review skill disagrees: e.g. no line count for functions (implementation: one level
   of abstraction per function), not clean-code's "ideally 4-6 lines".
7. **Look for the same problem elsewhere** and fix it in the same way.
8. **Measure what the change does to the results,** when it affects them: run before
   and after on a representative real data set, and report the difference.

### The pull request

9. **Always against the main branch:** no pull request built on top of another, no
   pair that undoes and redoes the same change. An automated check fails any pull
   request whose base isn't the main branch (rule 26).
   Why: the order of the work stays clear: each pull request stands on the main branch
   alone.
10. **Small enough to review in one sitting;** a larger change is split into pull
    requests that each stand on their own.
11. **The title says in plain words what changes,** and "merge after ..." when it depends
    on another pull request.
12. **The description gives the reviewer what the code can't:** why the change is made;
    what changed; every removal, with its reason; the measured effect; how each
    requirement is verified; and what wasn't verified.

### During the review

13. **Every review comment gets an answer in its thread, starting with what happens to
    it:** for example, code updated (with a link to the commit or pull request), noted in
    the backlog (with the item), proposed and waiting for the user's choice, rejected
    (with the reason), or only an explanation, with nothing to change. The reviewer knows
    without asking whether something is done now, kept for later, or not at all. Comments
    are fetched again right before answering. When replies in the threads aren't
    possible, the answers go in one comment on the pull request, each quoting the remark
    it answers.
    - **Each question is answered once:** a question in the chat is answered in the
      chat, and the chat report doesn't repeat what the threads already say, so nothing
      needs reading twice to be sure nothing was missed.
14. **A comment about one place is applied everywhere it applies** (way of working: a
    remark about one place is a rule for every place).
15. **No rewriting of history under review:** no force-push to a pull request being
    reviewed; bring it up to date by merging the main branch into it.
    Why: the history of a review stays reproducible and understandable.
16. **Pull requests are referred to by clickable links,** never by bare numbers.

### After the merge

17. **A merged pull request took its branch's last commit,** checked after every round
    of merges. Why: a commit pushed while the user merges misses the merge without any
    error. Commits that missed the merge go into a new pull request.
    - The one exception is deliberate: the last commits of a branch are left out because
      they didn't have the expected effect (an experiment that didn't improve the result
      enough). The pull request then says which commits are left out, and why.
18. **Check every pull request, merged ones too, for unanswered comments,** and answer
    them in their threads ("Every review comment gets an answer in its thread", above).
    Why: completeness: no piece of feedback is overlooked.

## Testing

19. **Tests are code:** every implementation rule applies to them, with the same rigour.
20. **Tests check the required behaviour, not the implementation,** so a refactoring
    doesn't break them. Only the project's own code is tested: any function taken from a
    mature library is trusted.
21. **Tests read like documentation:** named after the behaviour they check, with named
    placeholder values, visible steps, and the standard mocking tools instead of
    home-made fakes. Test data looks like the real thing, with invented names, so every
    decision rule gets exercised.
    - That includes the incomplete input the outside world sends (an empty record,
      missing fields, unexpected values): the program handles it without failing.
22. **Tests are fast, independent, repeatable and self-validating:**
    - **fast:** the whole suite runs in seconds, so it runs on every change;
    - **independent:** no test relies on another one's result or order;
    - **repeatable:** the same result every time, anywhere: no network, no real clock, no
      random input without a fixed seed;
    - **self-validating:** each test passes or fails, with nothing to inspect by hand;
    - **close to the real run:** tests and checks use the same entry points, settings and
      kind of data as the program in use, so a pass means the real run works too.
23. **A bug gets a failing test first:** reproduce it in a test that fails, then fix the
    code until the test passes. The test stays, so the same bug is found only once.
24. **Tests come first, and a test is never changed to make it pass:** tests are written
    from the requirements and reviewed before the code, and the code is written until they
    pass. A test changes only for a clear mistake in the test itself, confirmed as such;
    the change says what the mistake was.
25. **Test coverage is measured, and as high as possible:** how much of the code the
    tests run, and, where the program can run on real data, how much a real run runs.
    Code that neither runs is signalled; what to do with it is the authors' call.
26. **Testing is automated in three ways, and gives the same result every time:**
    - run by a script: one command runs every test and check (tests, linters, type
      checks), on each supported version of the language, with pinned dependencies, so
      any run can be reproduced; no step depends on a manual procedure;
    - preferably triggered automatically: on every push (continuous integration), and on
      a regular schedule, so a change outside the code (a site, a service, a
      dependency) is caught too;
    - reported: each run writes its test report, kept for later inspection. The report
      holds the code's version (commit hash or tag, and the date), the environment (the
      language's version, the operating system), a pass and fail overview, the details
      of each failure (the test, what was expected, what came out), and the coverage in
      each of its measures (lines, branches; per file and in total).
    - Why: tests that depend on someone remembering to run them, or whose results are
      only on one screen, are skipped or lost. A separate skill for continuous
      integration and testing may take this over later.
27. **Check the main branch after every round of merges:** all tests, and a real run.
28. **Done means implemented, tested, reviewed and documented.**
29. **The first use is a regression test:** the minimal setup a new user starts with (the
    example configuration, one run) is a test that runs with every change. Why: the
    first use is the one most easily broken by changes made for advanced use, and the
    one that decides whether a new user stays (requirements: the first use takes little effort).
