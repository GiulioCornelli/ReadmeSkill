<div align="center">

# ReadmeSkill

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Claude Code: skill](https://img.shields.io/badge/Claude_Code-skill-D97757)](skills/writing-readmes/SKILL.md)
[![Format: Markdown](https://img.shields.io/badge/format-Markdown-lightgrey)](skills/writing-readmes/SKILL.md)

An agent skill that writes, reviews and shortens READMEs using only facts found in the repository.

</div>

Agent-written READMEs tend to look alike: emoji in every heading, rows of badges, praise in place of information. With this skill, the agent:

- reads the manifest, code, tests and CI config before writing
- asks which badges you want, four at most, and whether to add images
- puts what the project does and one real example ahead of the install steps
- leaves out any section the repository has no content for
- ends with a report of what it changed, what it could not verify and what is missing, such as a license

## Install

The skill is one Markdown file with no scripts or dependencies. For Claude Code:

```sh
git clone https://github.com/GiulioCornelli/ReadmeSkill.git
mkdir -p ~/.claude/skills
cp -r ReadmeSkill/skills/writing-readmes ~/.claude/skills/
```

To use it in one project only, copy the folder to `.claude/skills/` inside that project. To update, run `git pull` in the clone and copy the folder again.

## Usage

Open the project in Claude Code and call the skill by name:

```text
/writing-readmes
```

Or describe the task:

| Task | Prompt |
|---|---|
| Write or rewrite | `Write a README for this repository.` |
| Review without editing | `Review README.md and tell me what sounds AI-generated. Don't edit it.` |
| Shorten | `Shorten README.md and move the reference material to docs/.` |

The README is written in the language of the project's existing README or docs.

## Example

LogSift is a made-up project, used here to show the difference.

Before:

```markdown
# 🚀 LogSift

Welcome to LogSift! A powerful, seamless and robust solution for all your log needs.

## ✨ Features
- ⚡ **Blazing fast**: Lightning-fast performance
- 🔧 **Easy to use**: Simple and intuitive interface
```

After:

````markdown
<div align="center">

# logsift

Filter JSON log files by field from the command line.

</div>

```console
logsift app.log --where level=error --fields time,msg
2026-03-02T10:14:07Z  connection refused: db-1:5432
```

## Install

Requires Python 3.11 or later.

```sh
pipx install logsift
```
````

## The structure

Sections always appear in this order, and those without content are left out:

1. Title, always centered
2. Badges, the ones you choose, four at most
3. Description, one sentence under 120 characters
4. Context: what it is for and how it differs
5. Proof: code for a library, terminal output for a CLI, a screenshot for an app if you want images, a request and its response for a service
6. Install
7. Usage
8. Documentation
9. Contributing
10. License

The full rules, including the writing style and the final checks, are in [SKILL.md](skills/writing-readmes/SKILL.md).

## Limitations

- The skill has not been compared with a baseline on real projects.
- Its list of stock words to avoid is in English. In other languages the agent applies the same idea by judgment.
- It does not create logos, screenshots or diagrams.

## Credits

The structure comes from comparing the READMEs of popular repositories such as [ripgrep](https://github.com/BurntSushi/ripgrep), [uv](https://github.com/astral-sh/uv), [Requests](https://github.com/psf/requests) and [Flask](https://github.com/pallets/flask). These projects also shaped the rules:

- [standard-readme](https://github.com/RichardLitt/standard-readme): section order and description length
- [good-readme](https://github.com/evilmartians/agent-skills/blob/HEAD/skills/good-readme/SKILL.md) by Evil Martians: benefits first, no invented facts
- [readme-best-practices](https://github.com/Mindrally/skills/blob/HEAD/readme-best-practices/SKILL.md) by Mindrally: stock words to avoid
- [humanizer](https://github.com/blader/humanizer): signs of AI writing
- [ponytail](https://github.com/DietrichGebert/ponytail): nothing that the task does not need

## License

[MIT](LICENSE)
