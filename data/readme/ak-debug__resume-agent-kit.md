# Resume Agent Kit

Write resumes that recruiters actually want to read, with an AI coding agent that knows your career, writes in a proven voice and never makes things up.

This kit turns a folder of Markdown notes about your career into tailored, ATS-friendly LaTeX resumes. It gives your AI agent (OpenCode, Claude Code, Codex, Cursor, GitHub Copilot or Gemini CLI) a recruiter persona, a bullet formula, a list of banned AI-sounding words, truth rules and a self-review checklist, so every resume comes out in the same confident, results-first voice.

![Sample resume](docs/sample_resume.png)

## Why

Most AI-written resumes fail in one of two ways:

- **They sound like AI.** Long lines, stacked clauses and words like "leveraged", "robust" and "spearheaded".
- **They invent things.** Made-up numbers and inflated titles that fall apart in the interview.

This kit fixes both:

- **One source of truth.** Your facts live in Markdown files. The agent builds every resume from them, never from memory.
- **One voice.** A single skill file defines the tone, so every agent and every session writes the same way.
- **A conversation, not a one-shot draft.** The agent maps the job, asks you questions, proposes actions to close gaps, then builds.

## The method

Every bullet follows one formula, based on Google's recruiter-recommended XYZ shape:

> **Result + number, then what you did, then tools in brackets.** One line, two at most.

| Before | After |
|---|---|
| Contributed to an end-to-end automated testing solution that uses AI to scope features; owned part of the solution. | Cut security-patch validation from **days to under 4 hours** by co-building an AI pipeline that picks the right tests for each device and compares results before and after the patch. |
| Responsible for managing AWS infrastructure and optimizing costs across environments. | Cut Globex Bank's monthly AWS spend by **31%** by leading a rightsizing and reserved-capacity programme (AWS, Terraform). |

The full rules live in [`.agents/skills/resume-writer/SKILL.md`](.agents/skills/resume-writer/SKILL.md).

## Quick start

1. **Create your own private copy.** Click **Use this template**, choose **Private**, and clone it. Your career data is personal; never push it to a public repo.
2. **Install the tools:** any supported AI coding agent (see [Works with](#works-with)) and a LaTeX distribution with `pdflatex` (MacTeX, TeX Live or MiKTeX). `pdftotext` and `pdftoppm` (from Poppler) let the agent check the rendered PDF.
3. **Replace the sample data.** The repo ships with a fictional engineer, Jordan Lee. Start with `profile/brand.md`, then `profile/`, then `experience/`. Or just open your agent and tell it about your career; it will file the facts for you.
4. **Build a resume** (OpenCode or Claude Code):

   ```text
   /resume build my master resume
   /resume tailor for job_search/jobs/2026/acme_platform_engineer_1234.md
   ```

   In other agents, ask in plain words: "Use the resume-writer skill to tailor my resume for this job."

## Commands

| Command | What it does |
|---|---|
| `/resume <task>` | Loads the persona, reads your facts, asks questions, builds and checks the resume. |
| `/resume-review <file>` | Recruiter audit of every line, with proposed rewrites applied only after you approve. |
| `/add-fact <fact>` | Files a new achievement in the right place and the dated career log, without touching resumes. |

Slash commands work in OpenCode and Claude Code. In other agents, describe the task and mention the `resume-writer` skill.

## How it fits together

```text
.agents/skills/resume-writer/    the skill: persona, tone, formula and self-review (the method)
.opencode/commands/              /resume, /resume-review, /add-fact
.claude/                         links to the skill and commands for Claude Code
AGENTS.md                        rules every agent reads at start-up
CLAUDE.md, GEMINI.md             pointers to AGENTS.md for Claude Code and Gemini CLI
profile/brand.md                  who you are: strengths, numbers, approved wording, names to hide
profile/                          contact, skills, education, projects, recognition
experience/<employer>/            role.md plus one file per customer or project
career_log/<year>.md              dated facts; newer entries win
evidence/                         index of proof (certificates, praise, links)
job_search/                       target roles, job records, application records
resumes/templates/                ATS-friendly LaTeX template
resumes/master/                   your broad master resume
resumes/applications/             job-specific versions
tasks/lessons.md                  your corrections, turned into rules
```

The split matters: the **method** (the skill, commands, `AGENTS.md`) is shared and generic, while **you** live in `profile/brand.md` and the fact files. To pick up future improvements, pull the method files from this repo into your private copy.

## Works with

The skill follows the open [Agent Skills](https://agentskills.io) standard and lives in `.agents/skills/`, the shared folder most agents read.

| Agent | Skill | Rules file | Slash commands |
|---|---|---|---|
| OpenCode | `.agents/skills/` | `AGENTS.md` | Yes |
| Claude Code | `.claude/skills/` (link) | `CLAUDE.md` | Yes (`.claude/commands` link) |
| Codex | `.agents/skills/` | `AGENTS.md` | Use `$resume-writer` |
| Cursor | `.agents/skills/` | `AGENTS.md` | Ask in chat |
| GitHub Copilot | `.agents/skills/` | `AGENTS.md` | Ask in chat |
| Gemini CLI | `.agents/skills/` | `GEMINI.md` | Ask in chat |

**Windows users:** the `.claude/` links need Git symlink support (`git config --global core.symlinks true` before cloning, with Developer Mode on). Otherwise copy `.agents/skills/resume-writer` into `.claude/skills/` by hand.

## Privacy

- Keep your copy private. It will hold your phone number, employers, customers and job applications.
- Never commit confidential employer or customer material, internal documents or code.
- `profile/brand.md` lists internal names the agent must keep off resumes.

## License

[MIT](LICENSE)
