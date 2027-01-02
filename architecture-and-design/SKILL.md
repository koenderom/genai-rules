---
name: architecture-and-design
description: Rules for architecture and design. Use when deciding how a solution is structured: new components, modules, data models, configuration, before code is written.
---

# 3. Architecture and design

How the solution is structured, decided before it's built.

## Goals, in order of priority

When two goals pull in different directions, the higher one wins.

1. **Correct and safe:** the software reliably and consistently does what it's meant to
   do, proven by passing tests rather than assumed, and fails visibly when it can't.
2. **Maintainable and extensible:** a change touches one place and can't quietly break
   another.
3. **Readable and reviewable** by a human who doesn't know it yet.

## No code before the design is approved

A change that adds or moves a part (module, file, data format, configuration section,
dependency), or changes how parts work together, starts with a design proposal for the
user:
- the parts and the responsibility of each;
- the interfaces between them;
- where data and configuration live;
- what changes in existing code, and in the documents that describe it (documentation:
  the documents change with the code);
- the alternatives considered.

Code starts once the user approves. Rework after a review counts too: a remark that
changes the structure goes back to this stage. A change inside one function needs no
proposal.

## Rules

1. **Don't reinvent the wheel.** Before designing a component, look for the mature,
   existing solution: the standard library, a well-established package, a standard tool
   or practice. Minimize the code written for the project itself.
2. **Use established design patterns where they fit:** while designing, review the known
   patterns (factory, strategy, observer, ...) before inventing a structure.
3. **Simplicity:** the simplest design that does the job.
   - Build only what is needed now, not for an imagined future need.
   - Abstract a recurring structure once it has appeared three times, not at the first
     repetition. A verbatim copy of code is removed at once (implementation rule on
     duplicated code).
   - Functionality first, optimisation later: the base layer works, simply, before any
     optimisation (speed, efficiency, cost, quota use) is added, and an optimisation is
     added only where measurements show the need. Why: an optimisation on a base that
     doesn't work yet optimises the wrong thing, and makes the base harder to fix.
   - The fewest elements: once the code passes its tests, says what it's for and has no
     duplication, every other class, function, parameter or layer goes.
4. **Consistency:** one design approach throughout the project; a variation needs a
   stated reason. The same kind of part has the same structure.
5. **General mechanisms over special cases:** a configurable scale rather than a switch
   for one situation. Prefer the general solution whenever it is as clear as the specific
   one.
6. **Make usage easy:** the most straightforward reading of an interface is the correct
   one. No interface that only works as intended for someone who knows its
   implementation or its history; a wrong use is hard to write, or fails visibly.
7. **The SOLID principles:**
   - **Single responsibility:** each part (module, class, function, file, configuration
     section) has one reason to change; its name says which.
   - **Open-closed:** adding a variant adds code; it doesn't change existing code.
   - **Liskov substitution:** an implementation can stand in wherever its interface is
     expected, in behaviour, not only in signature: it asks no more of its caller than
     the interface does, and promises no less (e.g. a subclass doesn't refuse an input
     its base class accepts, nor return `None` where the base class always returns a
     value).
   - **Interface segregation:** no part depends on methods or parameters it doesn't use.
     It outweighs uniform signatures: several small interfaces rather than one signature
     with parameters some implementations ignore.
   - **Dependency inversion:** a part that talks to the outside world receives its
     client; it doesn't create a global one.
8. **High cohesion, low coupling, locality of change:** what belongs together sits
   together; parts depend on each other as little as possible, and only through what
   they're given; one change in behaviour means a change in one place.
   - **Information hiding:** what a part does inside stays inside it. E.g. only the
     database module knows which database is used; the rest of the program asks it for
     data.
9. **Organize by subject, not by processing stage:** everything about one subject (its
   checks, its calculation) sits together.
   Why: a human reader finds and understands one subject in one place.
10. **Keep structure; don't flatten it:** pass the whole object, not a string glued
   together from its parts. A decision that may grow smarter later is a function of its
   own, taking the whole object.
    Why: the structure itself explains how the parts relate.
11. **Specifics live in configuration, not in the code:** personal values, preferences
   and thresholds are configured, in files that may be kept private; the code stays
   general. Examples and tests use invented data.
12. **Configuration is checked when it's loaded:**
    - a mistake stops the program at the start, with a message saying what to fix;
    - where the intent is obvious, the program fixes it and warns, instead of making the
      user do the work;
    - settings are grouped by their effect, with the effect stated at the top of each
      group.
13. **Store each fact once (database normalization):** no copy of the same data in a second
    place, such as table columns next to a JSON copy of the same record, or a full copy of
    a record for each result computed from it.
    - Point to the original instead: e.g. a result row holding the source record's key,
      the variant and the value.
    - Copies drift apart: a repair fixes one and not the other.
    - A copy only for a measured reason (speed), stated where it's made.
14. **Composition over inheritance:** build behaviour by combining small objects, not by
    deep class hierarchies. Inherit only for a true "is a" relation; a shared helper is
    a function or an object passed in, not a base class.
15. **Law of Demeter ("talk to friends, not strangers"):** a part uses what it was given,
    not the inside of what that holds. `order.total()`, not
    `order.customer.account.balance`: a chain of dots ties the caller to a structure it
    shouldn't know.
16. **Limit side effects as much as possible:** decisions and calculations are pure
    functions (the same input gives the same output, consistently). The side effects
    (such as reading, writing, changing global state, calling the outside world) sit
    within a few thin functions at the edge. Each such function's comment explicitly
    mentions the side effect it has. Why: pure functions are easier to read, understand
    and maintain, and behave predictably; they're also tested without mocks.
17. **Make illegal states unrepresentable ("parse, don't validate"):** turn outside data
    into precise types once, where it enters; inside, a value that exists is valid: a
    status as one of its few allowed values (an enumeration), not any text; an email
    address as its own type, not a string checked again at every use.
    Why: robustness: a state that can't be made can't cause a bug.
18. **Robustness principle (Postel's law):** be liberal in what you accept from websites,
    feeds, files and users, conservative in what you produce. Tolerated bad input is
    logged, never silently fixed or dropped. What the software produces follows the most
    widely accepted standard format, so any receiver can read it.
19. **Idempotence:** running the same operation twice gives the same result as once. A
    repeated run updates instead of duplicating, sends a notification once, and can be
    restarted safely after a failure partway.
20. **Choosing among many options:** score each against the requirements and against
    the goals and rules here, and propose only the best.
21. **A design choice that differs from the documented architecture or requirements
    updates those documents in the same change** (documentation: the documents change
    with the code): the approved proposal names them, and the change that builds it
    updates them.
