---
name: implementation
description: Rules for writing code. Use whenever code, tests or code comments are written or changed.
---

# 4. Implementation

How the code is written. The architecture and design rules apply here too, at the level of
each function.

Code is written only after its design is approved (architecture and design: "No code
before the design is approved").

## Simplicity

1. **Simplicity beats cleverness:** the version a reader follows at first sight wins, even
   if it's longer. A clever construction needs a reason the reader can check, stated next
   to it.
2. **Explicit is better than implicit** (the Zen of Python): what code depends on and
   what it does shows where it's used: behaviour is stated, not left to a default the
   reader must know. This rule
   itself is an example: written out, rather than assumed from "keep it clear".
3. **Write the language's idioms:** code reads the way experienced users of the language
   write it (in Python: "pythonic" code).

## Names

4. **Words of the domain, no catch-all words** such as manager, data, info, helper,
   process, registry.
5. **One concept, one name, everywhere:** code, configuration keys, documents, tests,
   messages. One word per concept, one concept per word.
6. **A name says exactly what the value is or what the function does, including its
   criterion:** "highest score first", not "best first".
7. **Names follow the language's usual hints,** part of its idioms (in Python: `is_` for
   a yes/no answer, `iter_` for an iterator, `to_` for a conversion).
8. **A name never disagrees with what it holds, and doesn't encode the type** (no `_list`
   on something that may become a set), unless that is common practice in the language.
9. **A file is named after what it holds; a name carries no history** (no `_new`,
    `_clean`, `_v2`).

## Comments

10. **Comment only where it adds something: the intent and the algorithm, not the
    mechanics.** Never rephrase what the code says clearly.
    - With nothing non-obvious to add, there is no comment.
    - What a caller needs to know is stated: preconditions, the result when it fails,
      side effects.
    - An assumption is an unwritten precondition: write it down as one.
11. **Every file starts with its purpose.** No workflow, phase or history information in
    source files.
12. **Written for a human reader who doesn't know the code yet:** define a term before
    using it; explain every non-obvious construct where it appears (a regular expression
    with an example of what it matches, an operator with a special meaning, a formula's
    closed form).
    - Code that reads an outside format (a web page, another system's records) describes
      that format where it's read: how it's built and which parts are used, with a real
      example.
13. **A comment never suggests behaviour the code doesn't have.**
14. **Each explanation lives once, where its reader looks** (a setting is explained in
    the configuration file, not again in the code).
15. **Concise, to the point and precise.**

## Functions and data

16. **A function is used correctly at first sight (the principle of least astonishment:
    code does what its name and shape suggest):** its name, parameters and return value
    say what it does, so the obvious call is the right one. No call that only works when
    the caller knows how the function is built inside, or in which order hidden steps
    must happen.
17. **No functions that work only through side effects; a function either answers or acts
    (command-query separation):** a question returns its answer and changes nothing; a
    command changes something and its name says so. An exception (e.g. "pop": remove and
    return) is named so the effect is visible at the call site.
18. **Every function declares its types,** where the language supports it: the type of
    each input and of the output, "nothing" included. The signature then says what goes in
    and what comes out, and a checker verifies every call against it. A value that can be
    anything is declared as such, so the checker makes the code check it before use;
    never as "no checking". Tests may be the exception.
19. **Functions with a similar role have the same signature:** same parameters, same
    order; but never parameters a function doesn't use (interface segregation wins,
    see the design rules).
    Why: consistency makes functions easy to use and to understand.
20. **One level of abstraction per function:** its lines are all at the same level, so a
    top-level function reads like a summary, and the details sit in the functions it
    calls.
    - **No line count:** a function's length follows from doing one thing at one level,
      not from a target. It's split where it does a second thing or a reader loses the
      thread, not to reach a number of lines. This overrides the clean-code skill's
      "ideally 4-6 lines": splitting further scatters one idea over many small functions.
21. **No duplicated code: each operation is written once, and reused wherever it's
    needed,** so a fix lands everywhere and a reader recognises the operation by its name.
    No duplication takes priority over other rules.
    - **A copy** becomes one function at its first copy (e.g. splitting a comma-separated
      text into its parts, even in two lines). Only a short one-liner that reads clearly
      on its own stays inline.
22. **A helper used in one place sits next to that place,** or as close to it as the
    language allows.
    Why: locality: what belongs together is read together.
23. **Normalize once, at the edge, and keep only the normalized form** (clean or
    lowercase the input where it's read, not at every use).
    Why: locality and separation of concerns: the rest of the code deals with one form only.
24. **No hard-coding, no unexplained values:** every value that could change, or that
    shapes a result (a number, a word list, a path, a limit), is recognisable as such:
    a named constant at the top of the file (or the language's equivalent: a `#define`,
    an enum), with where its value comes from, or a setting in the configuration. A
    value specific to one user is configuration only, never a default in the code.
    Values that depend on each other are derived, not set separately. Why: a value
    buried in the code can't be found, changed or explained, and a copy of it drifts.
    - A margin is a named factor applied to a measured value, and the same factor
      everywhere, unless a reason for another one is written down.

25. **No global or shared mutable state:** a function gets what it needs as parameters and
    returns what it produces; values at module level are constants. State that really has
    to be shared (a cache, a connection) sits behind one small interface, never changed
    directly from several places.
26. **Standard formats, named explicitly:** whatever a program writes (files, console,
    logs, messages, data for other systems) names its format in the code and uses the
    most widely accepted standard: e.g. UTF-8 for text, ISO 8601 for dates and times,
    JSON or CSV for data. Never a platform's default (a system's encoding, locale or date
    format): it differs from machine to machine. Another format only where the receiver
    requires it.
    Why: consistency, and a reader or tool knows at once what the output is.

## Errors

27. **Fail fast:** report a problem where it happens, as early as possible, instead of
    continuing with bad data: a broken configuration stops the program before it starts
    working; an impossible value raises where it's found, not three calls later.
28. **Catch specific errors, never all of them.**
29. **For compiled code, warnings are errors:** the build treats every compiler warning as
    an error, so none is left standing.

## Changes and tests

30. **A known bug is fixed before any new code is written** (planning: known bugs come first): new
    functions wait until the known bugs are gone.
31. **One subject per change, in small steps.** Unrelated changes go in separate
    commits, so each is reviewed on its own. A change that needs another one merged first
    says so in its title ("merge after ...").
32. **Tests first, then the code that passes them** (testing: tests come first). Untested code
    doesn't exist: it gets tested (code that talks to an outside system: at least one real
    run) or removed.
    Unused code doesn't exist either: a new function is called in the same change.
33. **One-off work isn't kept:** a data migration or repair runs once, as a script outside
    the repository; its code and tests don't stay.
    Why: a kept one-off script clutters the repository and misleads later readers.
34. **A commit message says only what the code doesn't:** why the change was made, the
    problem it solves or the function it improves, and how it relates to other changes.
    As short as it can be while still understood, and never longer than the change
    itself.
35. **A check is only as strict as the requirement, not more:** conditions in the code
    and assertions in the tests accept everything the requirement allows. For example,
    a step due at 7:00 checks "7:00 or later, and not done yet today", not "exactly
    7:00", so a late or delayed start still does it.
36. **Each finished step updates its records in the same change, not later:** the
    documents that describe the part it touches (documentation: the documents change
    with the code), the status record, to which the finished item moves (planning: three
    records, each with one job), and the backlog item.
    A choice made while implementing that differs from the design or the requirements
    updates those documents too. Check each before calling the step done.
