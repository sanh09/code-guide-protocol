# code-guide-protocol: Claude Code courses (Basics · Intermediate · Advanced)

**English** | [한국어](README.ko.md)

> **Reply language**: every tutor replies in the language the learner writes in (English, Korean, Japanese, and so on).

Tutor skills that teach Claude Code **one step at a time**. Each course is made of tutorials, hands-on exercises, and quizzes.

| Course | Plugin | For | Covers |
|---|---|---|---|
| Basics | `codeguide-basics` (skill `cc-basics`) | People new to the terminal and coding | First conversation, input prefixes (`/` `!` `@`) and shortcuts, managing a conversation (`/clear` `/compact` `/resume` `/rewind`), permissions and modes, `CLAUDE.md`, `settings.json` |
| Intermediate | `codeguide-intermediate` (skill `cc-intermediate`) | Developers, or people who finished Basics | Writing good requests, explore → plan → implement → commit (plan mode), git, PRs and checkpoints, permission rules in depth, your own slash commands (skills), session and context management, `claude -p` |
| Advanced | `codeguide-advanced` (skill `cc-advanced`) | People who finished Intermediate or passed its check quiz | Choosing an extension type, MCP, subagents, hooks, building and publishing skills and plugins, `--bare`, CI and GitHub Actions automation, parallel work with worktrees and review |

## Level checks (Intermediate and Advanced)

- **Intermediate**: asks about your development experience first. With experience, you start right away. Without it, the tutor checks that you finished Basics and sends you to Basics if you haven't. If you say you finished it, a check quiz (4 of 5 correct) confirms it.
- **Advanced**: checks that you finished Intermediate. With development experience, passing the Intermediate check quiz is also enough. Without it, finish Basics and then Intermediate first.
- Progress isn't saved to a file. A new conversation starts with these questions again.

Commands, paths, and settings are checked against the official docs (https://code.claude.com/docs) and kept in each skill's `references/facts.md` (as of 2026-11).

## Install

Inside Claude Code:

```
/plugin marketplace add sanh09/code-guide-protocol
/plugin install codeguide-basics@sanh09-skills
/plugin install codeguide-intermediate@sanh09-skills
/plugin install codeguide-advanced@sanh09-skills
```

Or from a terminal:

```bash
claude plugin marketplace add sanh09/code-guide-protocol
claude plugin install codeguide-basics@sanh09-skills
claude plugin install codeguide-intermediate@sanh09-skills
claude plugin install codeguide-advanced@sanh09-skills
```

You can install only the courses you need.

### Install with curl (no plugin; macOS, Linux, WSL)

One line installs all three courses into `~/.claude/skills/`.

```bash
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash
```

To pick courses or change the location, add arguments after `bash -s --`.

```bash
# Basics and Intermediate only
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash -s -- basics intermediate

# Into .claude/skills/ of the current folder (project), to share with your team through git
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash -s -- --project

# Uninstall
curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | bash -s -- --uninstall
```

| Argument | Meaning |
|---|---|
| `basics` `intermediate` `advanced` | Courses to install (one or more) |
| `all` | All three courses (default) |
| `--project` | Install into `.claude/skills/` of the current folder instead of `~/.claude/skills/` |
| `--uninstall` | Delete the installed skill folders (a progress file from earlier versions stays) |

- Update: run the same command again to overwrite with the latest version.
- After installing, restart Claude Code and call `/cc-basics`, `/cc-intermediate`, or `/cc-advanced`, or just ask in your own words.
- Use **either** the plugin or curl, not both. With both, the same skill shows up twice.
- You can read the script before running it: `curl -fsSL https://raw.githubusercontent.com/sanh09/code-guide-protocol/main/install.sh | less`
- On Windows, run it in WSL or Git Bash, or use the plugin method above.

## Using it in the Claude web or desktop app

The skills in this repository are **for Claude Code only**. To learn in a chat in the Claude web app (claude.ai) or desktop app, use the app versions: https://github.com/sanh09/guide-protocol

## Usage

Say something like this in Claude Code and the right skill starts:

- Basics: "I'm new to Claude Code. Teach me from the start", "Give me a CLAUDE.md quiz"
- Intermediate: "Start the Claude Code intermediate course", "How do I use plan mode well?", "How do I write permission rules?"
- Advanced: "How do I connect an MCP server?", "I want to set up hooks", "How do I build and publish a plugin?"

To call a skill directly, type `/codeguide-basics:cc-basics`, `/codeguide-intermediate:cc-intermediate`, or `/codeguide-advanced:cc-advanced` if you installed the plugins, or `/cc-basics`, `/cc-intermediate`, `/cc-advanced` if you installed with curl.

## What the plugins do on your machine

- They only add skills (instructions and reference files). There are no hooks, MCP servers, or scripts, and nothing is sent over the network.
- They don't write any file or change your settings. Earlier versions could save a progress file (`~/.claude/cc-tutor-progress.md`) with your consent; you can delete it if it is there.
- Hands-on exercises are things you run yourself in your own project, such as creating a `CLAUDE.md` file.

## Structure

```
install.sh                             curl install script
.claude-plugin/marketplace.json        marketplace definition (sanh09-skills)
plugins/
  cc-basics/                        Basics
  cc-intermediate/                  Intermediate
  cc-advanced/                      Advanced
    .claude-plugin/plugin.json
    README.md, README.ko.md
    LICENSE, LICENSE-CC-BY-4.0.txt, NOTICE.txt  licenses (code MIT, content CC BY 4.0)
    skills/<name>/
      SKILL.md                         tutor rules
      references/curriculum.md         lessons, exercises, quiz bank
      references/quiz-answers.md       quiz answer key (read only when grading)
      references/facts.md              facts checked against the official docs
      references/gating.md             level check (Intermediate, Advanced)
      evals/                           test cases (claude plugin eval format)
```

## Tests

Run this in a skill folder to compare the test cases with and without the skill (it calls the model, so it costs usage):

```bash
cd plugins/cc-intermediate/skills/cc-intermediate
claude plugin eval . --allow-tools Write,Edit,Bash
```

## Release notes

### 2026-12-22: Effort shortcut and auto memory load limit in the Basics course (`codeguide-basics` 0.5.6)
- The Basics shortcut table now lists `Shift+Up` / `Shift+Down` (or `Ctrl+X` then `=` / `-`) for changing the effort level in the current session, and the memory facts now say that only the first 200 lines or 25KB of auto memory's `MEMORY.md` load at session start, with a start-up warning and a `/status` line when it is over that limit (Claude Code 2.1.354).

### 2026-12-21: Advanced facts split into three files (`codeguide-advanced` 0.4.11)
- The directory check again read the Advanced `facts.md` as a file Claude Code could load as settings after the skills-from-MCP-servers facts were added. The skills section now lives in its own file, `facts-skills.md`. The content is unchanged.

### 2026-12-21: No progress file and no install steps inside the plugins (`codeguide-basics` 0.5.5, `codeguide-intermediate` 0.4.5, `codeguide-advanced` 0.4.10)
- The Anthropic directory's automatic review now refuses plugins that make lasting changes on the learner's computer or tell the user to install another plugin. The tutors no longer write `~/.claude/cc-tutor-progress.md` or offer to edit your settings file. Intermediate and Advanced confirm earlier courses with questions and the short check quiz instead, as the Claude app versions already do. When a course ends, the tutor names the next course and how to start it, without install commands. Install steps now live only in this README.

### 2026-12-19: Skills from MCP servers in the Advanced course (`codeguide-advanced` 0.4.9)
- The skills facts now cover skills that an MCP server provides alongside its tools (generally available as of Claude Code 2.1.353). They are named `<server>:<skill>` and run like `/docs:pdf`; the facts also give the required versions, which plans and sessions support them, which skill features they ignore, and how to block them or be asked each time with deny or ask rules such as `Skill(mcp__docs__*)`.

### 2026-12-16: CLAUDE.md versus auto memory in the Basics course (`codeguide-basics` 0.5.4)
- The memory facts now explain the difference: CLAUDE.md holds the instructions and rules you write, while auto memory holds what Claude learns from your corrections. Rules that must always hold belong in CLAUDE.md, because auto memory's `MEMORY.md` is no longer treated as instructions to follow exactly (as of Claude Code 2.1.348).

### 2026-12-09: Installing a plugin straight from a git repository in the Advanced course (`codeguide-advanced` 0.4.8)
- The plugins lesson facts now cover `/plugin install` with a git address (GitHub `owner/repo`, an `https://` clone URL or a `git@` address), which installs a plugin without adding its marketplace first (as of Claude Code 2.1.337). It skips the confirmation step, so the tutor reminds you to read the plugin's source first.

### 2026-12-03: Advanced course facts split into two files (`codeguide-advanced` 0.4.7)
- The Anthropic directory policy check read the single `facts.md` as a file Claude Code could load as settings and refused the version. The facts are now in `facts.md` (choosing extensions, MCP, subagents, hooks, skills) and `facts-plugins.md` (plugins and marketplaces, automation, parallel work). What the course teaches is unchanged.

### 2026-12-03: Adding claude.ai connectors from the terminal in the Advanced course (`codeguide-advanced` 0.4.6)
- The MCP lesson now covers `claude mcp add --web <name> <url>`, which adds a remote MCP server to your claude.ai account as a connector instead of to your Claude Code configuration (as of Claude Code 2.1.335).

### 2026-12-02: Auto-compaction in the Intermediate course (`codeguide-intermediate` 0.4.4)
- The tutor now explains that auto-compaction runs as the context nears the auto-compact window, and that `/autocompact` (or the Auto-compact window row in `/config`) changes that size (as of Claude Code 2.1.334).

### 2026-11-26: License file names and a wording fix for the directory
- The license files in each plugin folder are now `LICENSE-CC-BY-4.0.txt` and `NOTICE.txt` (they were `LICENSE-CC-BY-4.0` and `NOTICE`). The Anthropic directory only accepts Markdown, text, JSON, YAML and image files from publishers that are not Verified, so the files needed a `.txt` ending. The license terms are the same.
- Advanced course: the MCP scope lesson no longer spells out the path of the user settings file, and the sample key is written as `YOUR_API_KEY`. The directory check read the path as a credential file. Nothing changes in what the lesson teaches.
- Versions: `codeguide-basics` 0.5.3, `codeguide-intermediate` 0.4.3, `codeguide-advanced` 0.4.5.

### 2026-11-26: Dual license (code MIT, content CC BY 4.0)
- Code stays under MIT; the tutor content is now under CC BY 4.0. See [License](#license) and [`NOTICE.txt`](NOTICE.txt).
- Each plugin folder now has `LICENSE`, `LICENSE-CC-BY-4.0.txt` and `NOTICE.txt`. Versions: `codeguide-basics` 0.5.2, `codeguide-intermediate` 0.4.2, `codeguide-advanced` 0.4.4. Nothing changes in how the tutors teach.

### 2026-11-25: `-ko` dropped from the names (action needed)
- The plugins and skills are renamed: `cc-basics-ko` → `cc-basics`, `cc-intermediate-ko` → `cc-intermediate`, `cc-advanced-ko` → `cc-advanced`. The tutors still reply in the learner's language.
- Plugin names are now `codeguide-basics`, `codeguide-intermediate`, and `codeguide-advanced`; each holds the skill of the same course (`cc-basics` and so on). The short names were too close to existing directory listings.
- Progress records saved under the old names are still recognized.
- Versions: `cc-basics` 0.5.0, `cc-intermediate` 0.4.0, `cc-advanced` 0.4.0

**If you installed the old names, reinstall** (the update command can't move you to a new name):
- Plugins: run these in a terminal, then restart Claude Code.
  ```bash
  claude plugin uninstall cc-basics-ko@sanh09-skills
  claude plugin uninstall cc-intermediate-ko@sanh09-skills
  claude plugin uninstall cc-advanced-ko@sanh09-skills
  claude plugin marketplace update sanh09-skills
  claude plugin install codeguide-basics@sanh09-skills
  claude plugin install codeguide-intermediate@sanh09-skills
  claude plugin install codeguide-advanced@sanh09-skills
  ```
  Uninstall only the ones you had, and install only the courses you want.
- curl install: run the install command again. It removes the old `-ko` folders for you.

### 2026-11-25: English README and license
- The README is now in English by default, with the Korean version in [README.ko.md](README.ko.md). Each plugin folder has its own README and LICENSE.

### 2026-11-25: Replies in the learner's language
- Every tutor replies in the language the learner writes in (English, Korean, Japanese, and so on). The reference files stay in Korean and are translated when the tutor replies.
- Translated quizzes keep the meaning of each option, and grading compares meanings.
- Versions: `cc-basics-ko` 0.4.0, `cc-intermediate-ko` 0.3.0, `cc-advanced-ko` 0.3.0
- Update the same way as below.

### 2026-11-25: Quiz answers no longer leak
- Fixed quiz answers showing up in the question, examples, or hints. Answers now live in `references/quiz-answers.md` and are read only when grading.
- Options are shuffled every time, and answer-format examples use placeholders only, such as `1-?, 2-?`.
- Claude Code's grey prompt suggestions in the input box can show an answer, so the first quiz explains this and how to turn them off in `/config`.
- Versions: `cc-basics-ko` 0.3.0, `cc-intermediate-ko` 0.2.0, `cc-advanced-ko` 0.2.0

**How to update**
- Plugins: run these in a terminal, then restart Claude Code.
  ```bash
  claude plugin marketplace update sanh09-skills
  claude plugin update cc-basics-ko@sanh09-skills
  claude plugin update cc-intermediate-ko@sanh09-skills
  claude plugin update cc-advanced-ko@sanh09-skills
  ```
- curl install: run the install command again.

Full change log: [`maintenance/CHANGELOG.md`](maintenance/CHANGELOG.md)

## Contributing

Changes go through pull requests, not direct pushes to `main`. Make a branch, edit, and merge the PR once checks such as `claude plugin validate .` pass. The automatic updates follow the same flow. Details: [MAINTENANCE.md](maintenance/MAINTENANCE.md)

## Maintenance

The update procedure for Claude and Claude Code releases, and its records, are in [`maintenance/`](maintenance/MAINTENANCE.md). It covers all three repositories (code-guide-protocol, guide-protocol, app-guide-plugin).

## License

This project uses two licenses:
- **Code** — shell scripts (`*.sh`) and JSON/YAML configuration files — is under the [MIT License](LICENSE). Code examples inside the lessons may also be used under MIT.
- **Content** — `SKILL.md`, the reference files (lessons, facts, quizzes, answer keys), evals, READMEs, maintenance documents and images — is under [Creative Commons Attribution 4.0 (CC BY 4.0)](LICENSE-CC-BY-4.0.txt).

When you reuse the content, credit it like this: `code-guide-protocol by sanh09 (https://github.com/sanh09/code-guide-protocol), CC BY 4.0`. [`NOTICE.txt`](NOTICE.txt) has the details and the note on Anthropic trademarks. Each plugin folder has its own copy of all three files.
