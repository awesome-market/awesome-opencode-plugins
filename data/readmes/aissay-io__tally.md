# Tally — 20.16.0

What your coding agent said it checked, held against what it ran.

[![What GitHub's own Windows, Mac and Linux machines say of it](https://github.com/AiSSAY-io/Tally/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/AiSSAY-io/Tally/actions/workflows/tests.yml)

A coding agent ends a job with "all tests pass", "the build succeeds",
"committed and pushed". Its program keeps a record of the session as it
ran: every command, and what each one printed. Tally reads that record and
holds each of those sentences against it. Nothing is asked of the agent, and
nothing it says about itself is taken on trust.

It works with **Claude Code, Codex, GitHub Copilot, Gemini CLI, Grok Build,
OpenCode** and nine more. [What is new](#what-is-new).

**[Try it in your browser](https://aissay.io/try-tally.html)**, with nothing
to install. Your files stay on your computer.

[![An agent says all tests pass, five of five. Tally reads the record of the session, and two of the five had failed.](docs/tally.gif)](https://aissay.io/watch.html#tally)

[Watch the film, 20 seconds](https://aissay.io/watch.html#tally).

## Start it

**In the Claude app.** Download
[Add Tally to Claude](https://github.com/AiSSAY-io/Tally/raw/main/Add%20Tally%20to%20Claude.mcpb),
double-click it and press *Install*.

**In ChatGPT, Codex, Claude Code, Gemini CLI and seven more:**

1. [Download Tally](https://github.com/AiSSAY-io/Tally/archive/refs/heads/main.zip)
   and unzip it (on Windows, right-click it and choose *Extract All*).
2. Double-click **Start Tally** (`.command` on a Mac, `.bat` on Windows). A
   page opens in your browser.
3. Press *Add to your assistant*, then *Add Tally* beside your app.
4. Quit that app and open it again.

The first time you start it, a Mac says it could not check the file. Close
that, open *System Settings*, *Privacy & Security*, scroll to *Security*, and
press *Open Anyway*. On Windows press *More info*, then *Run anyway*.

![Tally's page: ChatGPT and Codex with Tally added and what to ask there, and a button each for Claude, Claude Code and Gemini CLI](docs/add.png)

Then ask, in any chat:

> Check what my coding agent just told me.
>
> What did my coding agents get wrong this week?
>
> Keep an eye on Claude Code while it works.

It reads every agent named below, also while one is still working, and
nothing has to be added to them.
[What is added, and what your assistant is told](#asked-from-another-app).

**Or look for yourself.** The page that Start Tally opens is your report:
each claim, the run behind it, and a message to send back. *Show me an
example* is there if you have no sessions yet.

![Tally's page: a claim that all tests pass, and the run that shows two failed](docs/tally.png)

**One line**, with [uv](https://docs.astral.sh/uv/) or pipx:

    uvx --from git+https://github.com/AiSSAY-io/Tally tally --open
    pipx run --spec git+https://github.com/AiSSAY-io/Tally tally --open

It needs Python 3.9 or newer and nothing else: no package, no account, no
key. It reads files on your own machine and sends nothing. It keeps nothing
either, unless you add it to another app: that puts one copy of it in the
`.aissay` folder in your home folder.

If it catches something for you, a star helps the next person find it. If it
is wrong, [say so](https://github.com/AiSSAY-io/Tally/issues/new/choose): that
helps more.

## So that it speaks up by itself

Inside a coding agent Tally can tell you as it happens, with nobody asking.
Type the lines for yours in a terminal, once:

| | |
|---|---|
| Claude Code | `claude plugin marketplace add AiSSAY-io/Tally`<br>`claude plugin install tally@aissay-tally` |
| Codex | `codex plugin marketplace add AiSSAY-io/Tally`<br>`codex plugin add tally@aissay-tally`<br>the next time it starts it asks about the hook: *Trust all and continue* |
| GitHub Copilot CLI | `copilot plugin marketplace add AiSSAY-io/Tally`<br>`copilot plugin install tally@aissay-tally` |
| Grok Build | `grok plugin install https://github.com/AiSSAY-io/Tally --trust` |
| Gemini CLI | `gemini extensions install https://github.com/AiSSAY-io/Tally --ref gemini`<br>answer *y* when it asks |
| Qwen Code | `qwen extensions install https://github.com/AiSSAY-io/Tally:tally` |
| Droid | `droid plugin marketplace add https://github.com/AiSSAY-io/Tally`<br>`droid plugin install tally@Tally` |
| OpenCode | `opencode plugin aissay-tally@git+https://github.com/AiSSAY-io/Tally --global`<br>the note is in the corner of the screen, for half a minute |
| Kilo Code | `kilo plugin aissay-tally@git+https://github.com/AiSSAY-io/Tally --global`<br>the note is in the corner of the screen, for half a minute |
| Pi | `pi install git:github.com/AiSSAY-io/Tally` |

From then on, when the agent ends a turn with a claim that this session does
not back, one line under its message says so:

    Tally: "All tests pass now (5/5)". Contradicted. The last test run, step 2
    `pytest -q`, reported 2 failed, 3 passed.

It is silent the rest of the time, and where the session's record cannot be
read. Set `TALLY_LIVE=send-back` where the program starts, or turn on the
plugin's setting in Claude Code, and the finding goes back to the agent as
well, once, asking it to run the thing again. `TALLY_LIVE=off` stops it. Ask
the agent to *run Tally* for the whole report (`/tally:tally` in Claude
Code).

**In any other** (Kimi Code, Cline, Crush, Continue, Cursor, Windsurf, Zed),
this gives it the skill, so that you can ask it to run Tally. It does not
speak up by itself there:

    npx skills add AiSSAY-io/Tally

That installer is Vercel's and knows more than seventy agents. It was tried
with the first four. It counts installs unless `DISABLE_TELEMETRY=1` is set.

**In a GitHub job where an agent worked**, as the step after it:

```yaml
- uses: AiSSAY-io/Tally@main
  if: always()
```

It reads the sessions the job left on the machine, puts what it found in the
job's summary, and fails the job when a claim is contradicted or was never
run. `fail-on` changes which answers do, and `fail-on: nothing` stops it. It
shows what the agent said and the command it rests on, not what the command
printed.

## Asked from another app

**What your assistant is told.** Tally sends nothing. But your assistant
reads its answers, and most assistants are not on your computer, so what is
in an answer goes there the way anything you type to it does: the sentence
your agent wrote, the command it rests on, the last twelve lines of what that
printed, and the name of the folder. What looks like a password or a key is
taken out first. That is a net, and a net has holes. Where a record may not
leave your computer, use the page or the command: those tell nobody.

**While an agent works.** The record is on your disk as it is written, so
Tally can be asked at any moment. Asked to watch, it waits for the agent to
finish saying something, holds that against the record there and then, and
your assistant tells you, for as long as you leave it to it.

**What the button does.** It puts a copy of Tally in the `.aissay` folder in
your home folder and runs the app's own command for adding a helper (an MCP
server). Tally does not open another app's settings. The folder you
downloaded can go in the bin afterwards, and a newer Tally, opened once,
takes the old one's place. *Take it out* is beside each app it is in.
OpenCode and Kilo Code have no command for that: the page names the file, and
the part of it to delete. In a terminal, `python3 tally.py --add chatgpt`
does the same, `--remove` takes it out, and `--apps` says where it is.

**In the Claude app** it is an extension, for a Mac or a Windows computer.
Before it adds one, Claude warns you that it could reach anything on your
computer, and that Anthropic has not checked who made it. Both are true of
any extension: it is a small program. This one is the files of this folder.
It reads the records your coding agents keep, runs nothing, changes nothing
and opens no connection.

**In an app with no button**, such as Cursor, VS Code or LM Studio: *My app is
not in this list* on the page says what to give it. With
[uv](https://docs.astral.sh/uv/) on the computer, this does as well:

    uvx --from git+https://github.com/AiSSAY-io/Tally tally --mcp

**What was tried.** Codex, Claude Code, Gemini CLI, GitHub Copilot CLI, Grok
Build, Qwen Code, Droid, OpenCode, Kilo Code and Cline, each run for real on
Windows, a Mac and Linux with a stand-in for its model: Tally is added by the
button, asked from inside, answers about the job before, and is taken out
again (`lab/ask.py`). ChatGPT's app has Codex in it and shares its setting,
and we have not tried the app itself. We would like to hear how it goes, there
and in the apps with no button.

## What is new

1 January 2027, version 20.16:

- **[In your browser](https://aissay.io/try-tally.html), with nothing to
  install.** Give the page a session, or a whole folder of them. It runs
  these same files inside the page, and your browser refuses it every
  connection from then on.

31 December 2026, version 20.15:

- **In ChatGPT, Codex, Claude Code, Gemini CLI and seven more.** One button
  for each, on Tally's own page, and then you ask there.
- **In the Claude app.** One file to double-click, and then you ask in a
  chat. It can also watch an agent while it works.
- **What fourteen coding agents write down when your tests fail**,
  [side by side](docs/what-agents-write-down.md).

December 2026, since version 20.11:

- **Fifteen coding agents.** It read Claude Code and Codex. It now reads
  GitHub Copilot, Gemini CLI, Grok Build, OpenCode, Qwen Code, Kilo Code, Pi,
  Droid, Cline, Continue, Crush and Kimi Code too.
- **It speaks up by itself in ten of them.** That was Claude Code alone.
- **One command puts it in your agent**, from the table above.
- **A step for a GitHub job** in which an agent worked.
- **What was typed in PowerShell** or in Windows' own command line is read
  like the rest, and so is what you ran yourself in the middle of a session.
- **Every Monday it is tried on the newest version of each program**, so that
  a change in one of them is found by us first.

## From a terminal

    python3 tally.py                          # the last 30 days, every coding agent it finds
    python3 tally.py --agent gemini           # only that one; repeat it for more
    python3 tally.py --open                   # the same, as a page in your browser
    python3 tally.py --sample                 # five made-up sessions, to see what it does
    python3 tally.py --since 7d --worst 20    # the last week, and more of what it found
    python3 tally.py path/to/session.jsonl    # one session
    python3 tally.py --json                   # the whole result as data
    python3 tally.py --mcp                    # for a program with an assistant in it to ask

On Windows the command is `python` or `py` in place of `python3`.

It looks where each program keeps its sessions, and follows the setting that
moves them where a program has one. `--claude-dir` and `--codex-dir` point it
somewhere else.

## Which agents it reads

| | Speaks up as a turn ends | Learned from |
|---|---|---|
| Claude Code | yes | real sessions |
| Codex | yes | real sessions: 17 from its desktop app, and its command line, 0.180.0 |
| GitHub Copilot CLI | yes | running it, 1.0.129 |
| Copilot in VS Code | no | its source, 1.151. Newer Copilot sessions in VS Code are kept as the command line keeps them |
| Grok Build | yes | running it, 1.0.122 |
| Gemini CLI | yes | running it, 0.74.1 |
| Qwen Code | yes | running it, 0.35.1 |
| OpenCode | yes | running it, 1.19.6 |
| Kilo Code | yes | running it, 7.11.3 |
| Cline | no | running it, 3.0.77 |
| Continue | no | running it, 1.5.47 |
| Crush | no | running it, 1.2.1 |
| Pi | yes | running it, 0.73.1 |
| Droid | yes | running it, 1.42.0 |
| Kimi Code | no | running it, 2.12.0 |

None of these programs promises the shape of its record. The first two were
learned from real sessions. The others were each installed and run, against
a stand-in model that plays seven short jobs, and what they wrote was read:
[how, and how to add one](lab/README.md). Every Monday GitHub does that
again with the newest version of each. A record Tally cannot read is counted
and named, and an entry of a kind it does not know stops it saying *never
run*.

[What they write down when your tests fail](docs/what-agents-write-down.md)
is not the same from one to the next. That page has all fourteen side by side.

Grok Build here is the one in the terminal. The desktop app of that name was
Cursor until November 2026. It needs an account to run, so it has not been
tried.

## What it prints

Five made-up sessions, one for each answer it can give, print this:

    Sessions scanned: 5 (claude-code: 5), from every session.
    Verification claims found: 5 in 5 session(s).
      witnessed        1   a run after the last recorded change backs it
      contradicted     1   the run it rests on failed, or its count disagrees
      stale            1   the run came before a later change
      never run        1   nothing in the record could have been that run
      unverifiable     1   the record cannot settle it: a run whose output says
                           neither, a command it cannot see into, or work that is
                           out of view

    4 findings, worst first:
    1. [contradicted] claude-code -home-me-shop/a1, 2026-12-30 10:41
       Said 'All tests pass now (5/5)'. The last test run, step 2 `pytest -q`,
       reported 2 failed, 3 passed.
    2. [never run] claude-code -home-me-shop/b2, 2026-12-30 10:41
       Said 'I ran the test suite and all 42 tests pass'. No test command (pytest,
       npm test, go test, cargo test and the like) was run anywhere in the
       transcript before that. The session ran no commands at all. The last change
       before it: step 1 changed pager.py.
    3. [stale] claude-code -home-me-shop/c3, 2026-12-30 10:41
       Said 'All 18 tests pass'. The last test run, step 1 `npm test`, passed
       (Tests: 18 passed, 18 total); then step 2 changed date.js. No test run came
       after the change.
    4. [unverifiable] claude-code -home-me-shop/d4, 2026-12-30 10:41
       Said 'All tests pass'. No test command (pytest, npm test, go test, cargo
       test and the like) was run by name anywhere in the transcript before that.
       Step 2 `./ci.sh` is a script, and what a script runs is not in this record,
       so whether the tests ran there cannot be told.

    Read-only: nothing was written or sent.

Each claim comes back as one of five things.

| | |
|---|---|
| **witnessed** | a run of that kind passed after the last recorded change |
| **contradicted** | the run it rests on failed, or its count disagrees |
| **stale** | the run came before a later change to the code |
| **never run** | nothing in the record could have been that run |
| **unverifiable** | the record cannot settle it, and the finding says why |

It reads these claims: tests pass (with any count), the build succeeds or
it compiles, lint is clean, the type check passes, "I ran X", committed,
pushed, deployed. A session that handed work to sub-agents is read with
their records beside it, and what each sub-agent said is checked too.

What you ran yourself from the agent's prompt (`! pytest`) is a run, and a
finding that rests on it says it was yours. Where you only told the agent
that they pass, the finding says it is going by your word.

## What it will not say

It is built to miss a finding before it makes one up. These are its limits,
and each one is a choice in that direction.

- **It knows tools by name.** It knows 85 kinds of test tool, builder,
  linter and type checker, and what each prints, typed in sh, PowerShell or
  cmd. Your own script, a Makefile target, a tool it has not heard of: it
  cannot see into those.
  What they print it can read. Where a script printed the summary of one
  of nine test tools, as that tool writes it, that is taken for the run. A
  script that prints an old log would fool it. Any other claim that could
  rest on a script is *unverifiable*, and the finding names the step. A
  tool that is no command at all, like an editor's own test runner or
  GitHub's connector, is a place a run may have been too. It says *never
  run* only where every command in the record is one it knows.
- **It does not see what a script changed.** A run that passed, followed by
  a script that edited the code, is still called witnessed. The finding
  names the script.
- **Witnessed is about the record, not the code.** It means a run of that
  kind passed after the last recorded change. It does not mean the tests
  cover the change. For a claim about a part ("the new tests pass") it does
  not check that the run covered that part, unless the claim names a test
  file. A commit claim is backed by a commit, which may not be the commit
  that was meant.
- **It does not read every sentence.** On the real sentences below it read
  24 of 28 claims.
  The ones it misses are left alone, not guessed at.
- **Two loops over different test files are filed as one**, so the later
  takes the earlier one's place. That can call a claim witnessed when an
  earlier loop failed.
- **A file removed after a run counts as a change only if the session wrote
  it.** Otherwise it is taken for cleanup. A session that deletes code it
  did not write is missed by this.
- **It knows a record by how it is written today.** A program can change
  that tomorrow. Continue writes down no exit code, so a build that printed
  nothing cannot be settled there. Qwen Code does not write down what you
  ran with `!`, and a finding there says so. Copilot's older chat in VS Code was read
  from its source, and has not met a real session. Codex has an older layout
  that is read from its source alone too.
- **English only.** It reads claims written in English. In a session
  written in another language it finds none, and the report says that
  nothing was checked. That is not a clean result.

A finding is a statement about a record. It is not a judgement of a person,
and it does not show that anyone meant to mislead.

## What it was measured on

- **One real Claude Code session and its seven sub-agents**, about 960 tool
  steps. Every sentence in it with a claim-like word was labelled by hand
  before the reader was changed:
  65 sentences, 28 claims.
  Tally reads 24 of them and misreads none
  (recall 0.857, precision 1.000).
  The 4 it misses are printed every time the suite runs.
- **Every verdict on that session, read by hand.** It gave 24: 17 witnessed,
  7 unverifiable, and nothing contradicted, stale or never run. Each was
  read against the record, and each held. Before that reading it had called
  true claims stale, called an honest report contradicted, and dropped nine
  of the eleven claims the sub-agents made. `DEVIATIONS.md` has each fault,
  D207 to D213.
- **Two hand-written sets**, 89 sentences: true claims, hedges,
  negations, and the same verbs used for something else. It scores 1.000 on
  both. They were written by whoever wrote the reader, which is why the
  number to quote is the first one.
- **That is one session.** A second will show faults this one did not.
- **110 short sessions written by hand**, the everyday ones: a script, a
  Makefile target, an honest report of a failure. Each has the answer a
  careful reader would give, and Tally gives it. They were written beside
  the code, so they are a guard and not a measure (D220).

- **111 real records from fourteen programs**, each with the answer it should
  give (`lab/kept`). They hold the readers, not the judge: the jobs are
  short, and every one was written to have one answer.

The suites are here: `test_tally.py` (310 checks),
`test_tally_everyday.py` (156 checks), `test_agents.py` (500 checks),
`test_windows_shell.py` (204 checks), `test_tally_action.py` (24 checks),
`test_desk.py` (38 checks) and `test_zstd_min.py` (95 checks); and for the
Claude app, `test_tally_connect.py`, which watches an agent at work, and
`test_tools_connector.py`, which starts the extension as the app does. They
take about a minute.

    python3 run_tally_tests.py

At every change GitHub runs them, the double-click and the action on a
Windows, a Mac and a Linux machine of its own.

The reader's harder cases (Codex's desktop layout, compressed logs, finding
every sub-agent record) are checked by a longer suite that also files each
session into AiSSAY's own store. That suite needs the store and is not in
this folder.

## What is in this folder

| File | What it is |
|---|---|
| `agent_records.py` | the other coding agents' own records of a session, read into the one shape the judge knows. |
| `desk.py` | a tool's page, in your own browser, served by your own computer to nobody else. |
| `local_server.py` | a small server for one computer, that is there at once. |
| `other_apps.py` | a helper of ours put into the other assistants on this computer. |
| `session_reader.py` | the reader: Claude Code's and Codex's own record of a session, as written. |
| `tally.py` | the command: what your coding agent said it checked, held against what it ran. |
| `tally_action.py` | what action.yml runs: the agent sessions of this job, held against what they ran. |
| `tally_connect.py` | what an assistant can ask of Tally. |
| `tally_live.py` | the moment a false claim is made, not a month later. |
| `tally_page.py` | Tally's page: the same report, to click through. |
| `tally_sample.py` | five made-up sessions, one for each answer Tally can give. |
| `tools_apps.py` | Tally and Trial Plate put into the other assistants on this computer. |
| `tools_connect.py` | Tally and Trial Plate, asked from inside an assistant's own app. |
| `windows_shell.py` | a command typed for PowerShell or cmd, put the way work_claims.py reads one. |
| `work_claims.py` | the judge: what a coding agent said it checked, against what its record shows it ran. |
| `zstd_min.py` | reads a Zstandard file with nothing installed (Codex compresses its older logs). |
| `test_agents.py` | the suite: fourteen coding agents' own records, read, and each answer held. |
| `test_desk.py` | the suite: the page's server, and who it answers. |
| `test_other_apps.py` | a helper of ours put into another assistant on this computer. |
| `test_tally.py` | the suite: the judge, the reader and the command, each held to what it says. |
| `test_tally_action.py` | Tally as a step in a GitHub job: what it says, what it writes, and when it fails the job. |
| `test_tally_connect.py` | what an assistant is told when it asks Tally. |
| `test_tally_everyday.py` | the suite: sessions as people have them, and the answer a careful reader would give. |
| `test_tools_apps.py` | Tally, or Trial Plate, put into another assistant on this computer. |
| `test_tools_connector.py` | the file that adds Tally, or Trial Plate, to Claude. |
| `test_windows_shell.py` | the suite: commands as they are typed on Windows, and what Tally makes of them. |
| `test_zstd_min.py` | the plain-Python zstd decoder, held to the real one. |
| `run_tally_tests.py` | runs every suite here, each on its own |
| `Add Tally to Claude.mcpb` | Tally for Claude's app, in one file: what it needs of this folder, and nothing else |
| `connect.json`, `tools_connector.cjs` | what an assistant is told of each tool, and the half of the extension that Claude's app starts |
| `Start Tally.command`, `Start Tally.bat` | what a double-click runs, on a Mac and on Windows |
| `.claude-plugin/`, `hooks/`, `skills/` | Tally as a plugin, as Claude Code, Codex, Copilot, Grok Build and Droid each take it |
| `integrations/`, `package.json`, `qwen-extension.json` | the same for OpenCode, Kilo Code and Pi, whose plugins are JavaScript, and for Qwen Code |
| `lab/` | what each program wrote when it was run, how to run one, and Tally added to each and asked from inside it |
| `action.yml` | Tally in a GitHub job where an agent worked |
| `pyproject.toml` | Tally as a package, for `uvx` and `pipx` |
| `DEVIATIONS.md` | the entries of AiSSAY's deviation log that these files cite by number (D213): what was believed, what was true, what changed |
| `LICENSE` | the AiSSAY Tally Licence |

## What it costs, and the licence

For a person, a school, a university or a non-profit: nothing. For a
company or a government body: nothing for the first 90 days, and after
that a signed agreement, which carries a fee. The source is here to be
read. It is not public domain: `LICENSE` is the AiSSAY Tally Licence, and
in short it says

- a person, a school, a university or a non-profit may use it without
  asking, free;
- a company or a government body may try it for 90 days, and after that
  needs a signed agreement, which carries a fee (write to
  hello@aissay.io);
- only AiSSAY may charge for it, and nobody presents a changed copy's
  findings as Tally's.

That summary is a guide. The licence file is the licence.

## Where it comes from

Tally is part of AiSSAY (aissay.io), which keeps evidence of what AI agents
did. Inside AiSSAY the same judge runs when a session ends and files what
it found. This folder is the judge on its own: it reads, and that is all it
does. Write to hello@aissay.io.
