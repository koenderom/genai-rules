# Skills library

Skills and review agents in regular use with Claude Code, and when to use them. Skills
are installed per project in `.claude/skills/<name>/SKILL.md`, or for all projects in
`~/.claude/skills/`.

- Each line links to where the skill comes from. Skills whose license allows it are
  copied into this repository (one folder each), so they come along in every project;
  the others are installed per project or user-wide.

| Skill or agent | What it does | When | Source |
|---|---|---|---|
| clean-code | Reviews for readability: names, small functions, comments, error handling, tests, code smells (after Robert C. Martin's *Clean Code*), with a 0-10 score and detailed references loaded on demand | own review of every change | [wondelai/skills](https://github.com/wondelai/skills) (MIT); copied in, [`clean-code/`](../SOURCES.md#third-party-skills) |
| python-best-practices | Reviews Python for current idioms: type hints, data classes, packaging, testing | own review of Python changes | [awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) (Apache-2.0); copied in, [`python-best-practices/`](../SOURCES.md#third-party-skills) |
| code-reviewer | Checks a change against the project's guidelines and for bugs | own review of every change | Anthropic's pr-review-toolkit ([claude-code plugins](https://github.com/anthropics/claude-code)) |
| silent-failure-hunter | Finds errors that are caught and dropped without a trace | changes with error handling | Anthropic's pr-review-toolkit |
| comment-analyzer | Checks comments for accuracy and lasting value | changes with comments or docstrings | Anthropic's pr-review-toolkit |
| type-design-analyzer | Reviews new types for clear invariants | changes that add types | Anthropic's pr-review-toolkit |
| pr-test-analyzer | Checks whether the tests cover the required behaviour | changes with tests | Anthropic's pr-review-toolkit |
| code-simplifier | Proposes simpler versions of changed code | after a change works | Anthropic's pr-review-toolkit |
| /code-review, /simplify, /security-review | Built-in reviews: bugs, simplification, security | own review; security for code that handles input from outside | built into Claude Code |

## To consider

Not in use yet; each is tried on real work before it joins the table above.

| Skill | What it does | To check | Source |
|---|---|---|---|
| humanizer | Rewrites text to remove the signs of AI writing (vocabulary, sentence shape, list rhythm, structure) | texts for other readers: messages, PR descriptions, CV and letters | [blader/humanizer](https://github.com/blader/humanizer) |
| i-have-adhd | Makes every reply action-first and numbered, without preamble | overlap with the answer style already asked for | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) |
| handoff | Writes the status and the next steps to a file, so a new conversation can continue the work | whether the document is complete enough to continue from | [mattpocock/skills](https://github.com/mattpocock/skills) (MIT); copied in, [`handoff/`](../SOURCES.md#third-party-skills) |
| claude-mem | Records each session's tool use and brings compressed summaries into the next session | overlap with Claude Code's own memory; what it stores (locally, in `~/.claude-mem`) | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) |
| skill-creator | Creates and improves skills, with test runs to measure them | turning the rule files into skills that are measured | Anthropic ([anthropics/skills](https://github.com/anthropics/skills)) |
