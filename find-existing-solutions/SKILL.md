---
name: find-existing-solutions
description: Find products or projects that already do what a user's idea does. Use whenever the user asks "does this already exist", "is this original", or asks to find prior art, competitors, or existing solutions.
metadata:
  version: "0.0.1"
---

# Find Existing Solutions

Find what already exists for the user's idea and report it as a sourced comparison table.

## Procedure

1. **Search first:** always use `remote_web_search` before answering; never list products from memory.
2. **Two queries:** search the capability, then "open source <capability>"; add `github.com` to surface code.
3. **Confirm doubts:** fetch the repo or product page before listing anything uncertain.

## Output format

Respond with a single Markdown table, one row per solution:

| Column          | Content                      |
| --------------- | ---------------------------- |
| Name            | `[name](url)`                |
| Open source     | Yes or No                    |
| Similarity      | Percentage close to the idea |
| Shared features | Features in common           |
| Open gaps       | Missing features to build    |

## Rules

- **Sourced only:** every row traces to a search result or fetched page; never invent one.
- **Retry empty:** if the first query finds nothing, rephrase and retry before concluding.

## Related Skills

- `answer-questions`: concise, sourced answering style.
- `format-markdown`: how to format the comparison table.
