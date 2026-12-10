<div align="center">

<img src="assets/logo.svg" alt="cc-ship" width="600"/>

<br/>

Claude Code skills for a brainstorm → plan → implement workflow.<br>
The main agent plans, asking questions as it goes. You review. Haiku implements.

</div>

---

## Skills

| Skill | What it does |
|-------|--------------|
| `/brainstorm` | Explores an idea through dialogue (on Opus), then captures it as GitHub issues or as phases in `docs/plans/implementation-plan.md`. |
| `/cc-ship` | Plans the work, waits for your approval, has Haiku implement it, checks the result against the plan's goal, and opens a PR. |
| `/shipplan` | Planning only: writes `.claude/plan.md`, shows it to you, and stops. |
| `/scope` | Breaks one phase of `implementation-plan.md` into small task docs for a local model (Hermes). Written for the ChurchUp repos; see [Scope](#scope). |

---

## How it works

Start with `/brainstorm` if the idea is still rough, or go straight to `/cc-ship` if you know what you want.

```
               /brainstorm <idea>
                       │
        ┌──────────────┴──────────────┐
        ▼                             ▼
  GitHub issue(s)          implementation-plan.md
        │                             │
        ▼                             ▼
  /cc-ship issue #N             /scope phase N
        │                             │
        ▼                             ▼
   pull request              task docs for Hermes
```

### Ship

`/cc-ship` takes a feature description, an issue number, or a keyword to search open issues for.

1. **Plan.** The main agent reads the issue (if any) and the codebase, asks clarifying questions, and writes `.claude/plan.md`.
2. **Review.** You see the full plan. Nothing is implemented until you reply `yes`; ask for changes and it re-plans.
3. **Implement.** `@implementer` (Haiku) creates a branch if needed and works through the plan. After each step it runs the step's check, runs `make test` if there is a Makefile, and commits. It tries to fix failing tests up to three times before stopping.
4. **Verify.** The main agent compares the result with the plan's goal and sends any gaps back to `@implementer`.
5. **Open a PR.** It pushes the branch and opens a PR against `develop` if the remote has that branch, otherwise the default branch.

If you already ran `/shipplan`, run `/cc-ship` with no arguments: it picks up the saved plan and goes straight to review.

`@implementer` runs in its own context and sees only the plan, so the plan has to settle every decision up front.

### Scope

`/scope` checks a phase against the real code and API contracts, then writes numbered task docs to `docs/plans/tasks/phaseN/`. Each one spells out the decisions so Hermes doesn't have to guess.

It assumes the ChurchUp repos and their Hermes engineer skills. To use it elsewhere, edit the repo-specific parts of `skills/scope/SKILL.md`.

---

## Install

You need:

- [Claude Code](https://claude.ai/code) v2.1+
- [GitHub CLI](https://cli.github.com/) (`gh`), logged in with `gh auth login`, to read issues, file them, and open PRs

```bash
git clone https://github.com/felixlokananta/cc-ship.git ~/.claude/cc-ship
bash ~/.claude/cc-ship/install.sh
```

This symlinks the skills and agents into `~/.claude/`.

## Update

```bash
cd ~/.claude/cc-ship && git pull && bash install.sh
```

Edits to existing skills take effect on pull. Re-running `install.sh` is only needed when a skill or agent is added or renamed, but it's always safe.

**Upgrading from `/ship`:** the skill is now `/cc-ship`, because Claude Code has its own built-in `/ship`. Re-running `install.sh` replaces the old symlink.

---

## Usage

```bash
# Explore an idea, then file it as an issue or add it as a phase
/brainstorm add email notifications to event assignments

# Plan and implement: from a description, an issue, or a keyword
/cc-ship add email notifications to event assignments
/cc-ship issue #12
/cc-ship the auth bug

# Plan only, then implement the saved plan later
/shipplan issue #12
/cc-ship

# Break a phase into task docs
/scope phase 2
```

---

## Structure

```
cc-ship/
├── install.sh
├── skills/
│   ├── brainstorm/          # /brainstorm
│   ├── cc-ship/             # /cc-ship
│   ├── shipplan/            # /shipplan
│   └── scope/               # /scope
├── agents/
│   ├── implementer.md       # Haiku: executes .claude/plan.md, commits per step
│   └── issue-creator.md     # Haiku: files GitHub issues from a brainstorm
├── docs/
│   ├── planning-process.md  # canonical planning process
│   ├── design/              # design docs
│   └── plans/               # implementation plans
└── pi/                      # port to the Pi coding agent
```

---

## Pi port

`pi/` ports the `/cc-ship` workflow to the [Pi coding agent](https://github.com/earendil-works/pi). There the command is still `/ship`, and the plan is written to `.pi/plan.md`. The `question` and `subagent` extensions are vendored from Pi's examples.

```bash
bash ~/.claude/cc-ship/pi/install.sh   # symlinks the pi files into ~/.pi/agent
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Licensed under [MIT](LICENSE).
