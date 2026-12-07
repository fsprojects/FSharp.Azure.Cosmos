---
applyTo: "**/*.md"
---

# File references

For the causes of these rules, refer to [file-references.findings.md](file-references.findings.md).

* To refer to a file, write a Markdown link. Start the path in the folder of the file that contains the link.
* If you write a link in [README.md](../../README.md) to a file of this repository, write the absolute URL on GitHub.
* To refer to a skill, write a Markdown link to its `SKILL.md` file. Use the name of the skill as the text of the link.
* In a `*.prompt.md` file, you can use `#file:'<path>'`. In all other Markdown files, do not use `#file:'<path>'`.
* Do not write `@` before a path, except in an import. Write an import only in [CLAUDE.md](../../CLAUDE.md), [AGENTS.md](../../AGENTS.md), [copilot-instructions.md](../copilot-instructions.md), or a `.claude/rules` file that has no `paths`. Do not change such an import into a link.
* Do not put a link to a `*.instructions.md` file at the end of a line.
* In a command that a person can copy, write the path as text. Do not write a link.

Examples of lines for [.github/copilot-instructions.md](../copilot-instructions.md):

```markdown
[global.json](../global.json) sets the version of the .NET SDK.
To write a scenario, use the [test-data-seeding](skills/test-data-seeding/SKILL.md) skill.
```
