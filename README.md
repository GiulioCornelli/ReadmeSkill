# ReadmeSkill

An agent skill that writes READMEs with a fixed structure and only facts found in the repository.

READMEs written by AI agents tend to look alike: emoji in every heading, rows of badges, praise in place of information. This skill makes the agent read the code first, put a description and a real example on the first screen, and leave out any section the project has no content for.

## Install

The skill is a single Markdown file with no scripts or dependencies. For Claude Code, run this from the root of this repository:

```sh
mkdir -p ~/.claude/skills
cp -r skills/writing-readmes ~/.claude/skills/
```

To update it, run the same commands again. To use it in one project only, copy the folder to `.claude/skills/` inside that project.

## Usage

Open the project that needs a README and ask for one:

```text
Write a README for this repository.
```

To get a list of problems without changing the file:

```text
Review README.md and tell me what sounds AI-generated. Don't edit it.
```

To shorten a README that has grown too long:

```text
Shorten README.md and move the reference material to docs/.
```

You can also call the skill by name with `/writing-readmes`.

The README is written in the language the project already uses. At the end, the agent reports what it changed, what it could not verify and what the repository is missing.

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
# logsift

Filter JSON log files by field from the command line.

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

Sections always appear in this order. Those without content are left out.

| Section | Rule |
|---|---|
| Title | Matches the repository or package name |
| Badges | Four at most, each showing a live fact |
| Description | One sentence, under 120 characters |
| Context | What it is for and how it differs |
| Proof | One example, chosen by type of project |
| Install | Requirements, then commands that can be pasted |
| Usage | The first result, then the most common tasks |
| Documentation | Links to the reference material |
| Contributing | How to run the tests, or a link to the guide |
| License | Name and link |

The proof is code for a library, terminal output for a CLI, a screenshot for an app, and a request with its response for a service.

The full rules, including the writing style and the final checks, are in [SKILL.md](skills/writing-readmes/SKILL.md).

## Limitations

- The skill is new and has not been compared with a baseline on real projects.
- Its list of stock words is in English. For other languages the agent has to apply the same idea by judgment.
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
