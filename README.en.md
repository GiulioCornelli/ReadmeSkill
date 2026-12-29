<!-- Logo: add assets/logo.svg here -->

<h1 align="center">ReadmeSkill</h1>

<h3 align="center">Clear READMEs, written from the code.</h3>
<p align="center">A skill for Claude Code. One Markdown file, no scripts or dependencies. Open source.</p>

<p align="center">
  <a href="#install"><b>Install</b></a> · <a href="#usage">Usage</a> ·
  <a href="#how-it-works">How it works</a> · <a href="#limitations">Limitations</a> ·
  <a href="#documentation">Documentation</a> · <a href="#license">License</a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
  <a href="skills/writing-readmes/SKILL.md"><img src="https://img.shields.io/badge/Claude_Code-skill-D97757" alt="Skill for Claude Code"></a>
  <a href="skills/writing-readmes/SKILL.md"><img src="https://img.shields.io/badge/format-Markdown-lightgrey" alt="Markdown format"></a>
  <a href="https://github.com/GiulioCornelli/ReadmeSkill/commits/main"><img src="https://img.shields.io/github/last-commit/GiulioCornelli/ReadmeSkill" alt="Date of the last commit"></a>
</p>

<p align="center"><sub><a href="README.md">Italiano</a> · <b>English</b></sub></p>

ReadmeSkill teaches Claude Code to write, rewrite and shorten READMEs. It first reads the project's code, tests and
documentation, then asks you about the logo, images, badges and sections. You get one page in Italian and one in
English with the same structure, where every command and every number comes from the project or from you.

## Install

You need Claude Code and `git`.

### For all projects

```sh
git clone https://github.com/GiulioCornelli/ReadmeSkill.git
mkdir -p ~/.claude/skills
cp -r ReadmeSkill/skills/writing-readmes ~/.claude/skills/
```

### For one project

From the project folder, with ReadmeSkill cloned next to it:

```sh
mkdir -p .claude/skills
cp -r ../ReadmeSkill/skills/writing-readmes .claude/skills/
```

To update it, run `git pull` in the clone and copy the folder again.

Then open Claude Code in the project that needs a README and type:

```text
/writing-readmes
```

The skill reads the project and asks you some questions before touching any file.

## Usage

You can call it by name or describe what you need:

| To | Type |
|---|---|
| Create or rewrite | `Write a README for this repository.` |
| Get an opinion only | `Review README.md and tell me what sounds AI-generated. Don't edit it.` |
| Shorten | `Shorten README.md and move the details to docs/.` |

This is what changes in the text. LogSift is a project made up for the example.

**Before**

```markdown
# 🚀 LogSift

Welcome to LogSift! A powerful, innovative and comprehensive solution for all your logs.

## ✨ Features
- ⚡ **Blazing fast**: lightning-fast performance
- 🔧 **Easy to use**: simple and intuitive interface
```

**After**

```markdown
<h1 align="center">logsift</h1>

<h3 align="center">Find the log line you need.</h3>
<p align="center">Filters JSON files from the terminal, on Linux and macOS. Open source.</p>
```

## How it works

Before writing, the skill asks you about:

- **Logo**: which one goes above the title, or whether you will add it later.
- **Images**: which ones to include, from the project or provided by you.
- **Badges**: which ones you want, four at most.
- **Specific sections**: it suggests some based on the project, and you can add your own.
- **Optional sections**: support, acknowledgements, roadmap, contributing.

If open points remain that would change the page, it asks about those too. Then it writes `README.md` in Italian
and `README.en.md` in English, always in this order:

| Part | Content |
|---|---|
| Header | Logo, title, tagline, menu, badges and languages, all centered |
| Description | One paragraph of 40 to 70 words |
| Install | The easiest route first, if the project can be installed |
| Main sections | One to three, by kind of project: commands and output for a CLI, code for a library, features and compatibility for an app |
| Specific sections | The ones you picked from the suggestions or wrote yourself |
| Documentation | Links to the guides, which stay in `docs/` |
| Optional sections | Only the ones you chose |
| License | Always last |

At the end it reports what it changed, what it decided by itself, what it could not verify and what the project is missing.

## Limitations

- The only languages are Italian and English, with Italian as the main page.
- It does not create logos, screenshots or diagrams: it uses files that already exist.
- It has not yet been measured on real projects, comparing READMEs written with and without the skill.

## Documentation

[Full rules of the skill](skills/writing-readmes/SKILL.md) ·
[Report a problem](https://github.com/GiulioCornelli/ReadmeSkill/issues)

## Acknowledgements

The page order and the header come from the README of [colibrì](https://github.com/JustVugg/colibri). The rules come from
comparing the READMEs of widely used repositories, such as [ripgrep](https://github.com/BurntSushi/ripgrep),
[uv](https://github.com/astral-sh/uv), [Requests](https://github.com/psf/requests) and
[Flask](https://github.com/pallets/flask), and from these projects:

- [standard-readme](https://github.com/RichardLitt/standard-readme): fixed section order, license last
- [good-readme](https://github.com/evilmartians/agent-skills/blob/HEAD/skills/good-readme/SKILL.md) by Evil Martians: no invented facts
- [readme-best-practices](https://github.com/Mindrally/skills/blob/HEAD/readme-best-practices/SKILL.md) by Mindrally: words to avoid
- [humanizer](https://github.com/blader/humanizer): signs of AI writing
- [ponytail](https://github.com/DietrichGebert/ponytail): nothing that isn't needed

## License

[MIT](LICENSE), Copyright 2026 GiulioCornelli.
