# Skills Archive

A collection of [Agent Skills](https://github.com/agentskills/agentskills) that encode coding, writing, and workflow conventions for AI coding agents.

Each skill is a folder with a `SKILL.md` file (frontmatter with `name` and `description`, followed by instructions) and optional `references/`.

## Skills

### Code design and structure

| Skill                 | Covers                                               |
| --------------------- | ---------------------------------------------------- |
| `annotate-types`      | Annotating parameters and returns, gradual migration |
| `design-code`         | Modularity, DRY, named constants, etc.               |
| `name-identifiers`    | Descriptive names, no abbreviations                  |
| `refactor-code`       | Plan first, stay local, no unasked migrations        |
| `sort-imports`        | Three groups, relative paths, circular imports       |
| `structure-classes`   | 500-line limit, polymorphism over type switches      |
| `structure-files`     | 1000-line limit, explicit exports, single helpers    |
| `structure-functions` | Max 3 parameters, no booleans, 60-line limit         |

### Testing and review

| Skill             | Covers                                              |
| ----------------- | --------------------------------------------------- |
| `critique-design` | Senior-engineer critique of design and architecture |
| `review-changes`  | Re-reading the diff, then an honest summary         |
| `test-code`       | Isolation with mocks, test scope, coverage          |

### Writing and communication

| Skill              | Covers                                           |
| ------------------ | ------------------------------------------------ |
| `answer-questions` | Concise, bulleted, fact-checked answers          |
| `format-markdown`  | Bullet point shape and table formatting rules    |
| `localize-text`    | English vs. user languages, diacritics, UTC      |
| `write-comments`   | When to comment, docstrings over inline comments |
| `write-errors`     | Capitalization, no trailing period               |
| `write-logs`       | No sensitive data, capitalization, final period  |
| `write-prose`      | No em dash, short enumerations                   |
| `write-resume`     | X-Y-Z bullets from a project, honest metrics     |

### Workflow and process

| Skill               | Covers                                          |
| ------------------- | ----------------------------------------------- |
| `commit-changes`    | Shared type prefixes for branches and commits   |
| `implement-feature` | Plan-to-docs workflow and definition of done    |
| `implement-spec`    | Executing a spec step by step, commit by commit |
| `write-spec`        | Step-by-step plans, one commit per step         |

### Research and design

| Skill                     | Covers                                             |
| ------------------------- | -------------------------------------------------- |
| `design-logo`             | App/project logo design brief, rules, and delivery |
| `find-existing-solutions` | Sourced prior-art and competitor comparison tables |

## Workflow

Every skill is developed on its own branch named `feat/<skill-name>` and merged into `main` through a dedicated pull request.

## Local Skills

Init:

```bash
git clone https://github.com/petrubraha/skills-archive.git ~/.kiro/skills
```

Pull:

```bash
cd ~/.kiro/skills; git pull
```

## Comment Resolver Agent

[`comment-resolver-agent`](https://github.com/petrubraha/comment-resolver-agent), included as a submodule, is a reusable workflow that applies submitted pull request reviews with Gemini CLI and pushes the fixes to the reviewed branch.

## Validation

The [agentskills](https://github.com/agentskills/agentskills) repository is included as a submodule and provides the `skills-ref` validator.

```bash
git clone --recurse-submodules https://github.com/petrubraha/skills-archive.git
# or, in an existing clone
git submodule update --init

cd agent-agentskills/skills-ref
python -m venv .venv
.venv/Scripts/activate   # Windows; use .venv/bin/activate on macOS and Linux
pip install -e .

skills-ref validate ../../<skill-name>
```
