---
name: deployment-and-documentation
description: Rules for publishing and documentation. Use when committing, merging or publishing, and when writing or changing documentation (README, guides, rules, notes).
---

# 6. Deployment and documentation

How changes are published, and how the project explains itself.

## Publishing

1. **The main branch always works.** A change that depends on another one is merged
   after it.
   - Parts deployed separately stay compatible while a change goes through, published
     or not: code and its configuration, code and the packages a machine has installed.
     The old form keeps working until both sides are updated, and every machine's update
     step installs the dependencies along with the code.
2. **Outside the pull-request flow, nothing is committed or pushed without the user's
   approval each time.**
3. **Nothing user-specific is published:** user-specific configuration and notes live in
   a private repository.
4. **No repository goes public without a license chosen for it.** Without one, nobody
   may legally reuse it. The user chooses the conditions (for example: free use, on the
   condition that the author is credited).
5. **Every release has release notes:** what changed for the user, new settings with
   their defaults, every incompatible change with how to upgrade, and the known
   limitations and known bugs. No release without them.

## Documentation

6. **Written for its reader:** public documents address anyone who uses the project, not
   the one person the assistant works for; that person's private notes don't speak of
   them in the third person.
7. **Each thing is said once, in one place,** where its reader looks; other places link to
   it. Two copies drift apart and end up contradicting each other. This holds for every
   kind of documentation: documents, docstrings, comments, help texts, example
   configuration.
8. **Bullets over prose, short lines,** and the writing rules of `ai_chat_rules.md`.
9. **No dates or names on rules.** The one exception: a measured number keeps the date it
   was measured on, next to it.
   Why: version control already records who changed what and when.
10. **Instructions that were never tried are marked as such** (an untested platform, an
   unused feature).
11. **A rule for one assistant's way of working stays out of the project's documents,**
    which every contributor reads.
    Why: separation of concerns: the project's documents serve every contributor, whatever
    assistant they use.
12. **No detail that an update makes obsolete:** no count of files, options, sources or
    other things that change ("the four configuration files"), and no list that repeats
    what the code or a directory already shows. Name the thing, or link to where it's
    kept.
13. **The documents change with the code, in the same change:** every design or
    implementation choice that differs from what the documents say (the architecture,
    the requirements, the user guide, the example configuration, ...) updates them in
    the same pull request. Before a change is done, check which existing documents describe
    the part it touches. A document that lags behind misleads its reader more than a
    missing one; a full review of all documents later doesn't replace this.
14. **Getting started makes the first run as frictionless as possible,** and holds the
    prerequisites: what the first run by hand needs, then each optional addition with
    what it adds. Trivial things are left out; a minimum version gives its reason.
    Why: every extra step before the first result loses users, and a prerequisite that
    is missing or unclear stops the first run.
