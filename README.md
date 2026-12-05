# kavachkit

[![crates.io](https://img.shields.io/crates/v/kavachkit.svg)](https://crates.io/crates/kavachkit)
[![CI](https://github.com/sachinvikas51/kavachkit/actions/workflows/ci.yml/badge.svg)](https://github.com/sachinvikas51/kavachkit/actions/workflows/ci.yml)

**Armor for your AI coding agent.** kavachkit adds safety hooks, memory, rules, skills and a security scanner to [Claude Code], in one small, fast Rust tool.

*Kavach* (कवच) means "armor" in Hindi.

> **Status: v1.0.0, first stable release.** Commands and config formats are stable now. Please report anything odd.

## Why

AI coding agents are powerful, but out of the box they:

- **forget** everything between sessions,
- **don't always follow** your instructions (a rule is only a request),
- can make **risky moves**, like reading a `.env` file full of secrets.

kavachkit adds real checks that run outside the AI, so they can't be ignored.

## What it does

| Part | What you get |
|---|---|
| 🛡️ **Guard hook** | Blocks Claude from reading or changing `.env` secrets, or changing its own `.claude/` config, whatever tool it tries (Bash, Read, Edit, Write, Grep…) |
| ⚠️ **Warn hook** | After an edit, points out leftover debug lines (`dbg!`, `console.log`) |
| 🧠 **Memory** | Saves a short note after each reply, and loads recent notes when a session starts. Secrets are hidden automatically |
| 🔎 **Memory tools (MCP)** | Claude can search and read older notes on its own, with `memory_search` and `memory_read` |
| 🔍 **Scanner** | `kavachkit scan` checks any project's Claude setup for leaked secrets, risky hooks, over-wide permissions, risky MCP servers and prompt-injection tricks |
| 📜 **Rules** | Coding standards Claude follows; Rust rules load only for `.rs` files |
| 🧰 **Skills, commands, agent** | `kavachkit-tdd` and `kavachkit-review` skills, `/kavachkit:plan` and `/kavachkit:save-session`, and a read-only reviewer agent |

## Install

You need [Claude Code]. There are three steps.

### 1. Install the program

Pick **one** way:

**a) With Rust** (easiest if you have [Rust](https://rustup.rs)):

```bash
cargo install kavachkit
```

**b) Download** (no Rust needed): get the file for your computer from the
[latest release](https://github.com/sachinvikas51/kavachkit/releases/latest):

| Your computer | File |
|---|---|
| Mac with Apple chip (M1 and newer) | `…-aarch64-apple-darwin.tar.gz` |
| Mac with Intel chip | `…-x86_64-apple-darwin.tar.gz` |
| Linux | `…-x86_64-unknown-linux-gnu.tar.gz` |
| Windows | `…-x86_64-pc-windows-msvc.zip` |

Unpack it and put `kavachkit` somewhere on your PATH, for example:

```bash
tar xzf kavachkit-*.tar.gz
sudo mv kavachkit-*/kavachkit /usr/local/bin/
kavachkit --version
```

On a Mac, if it says the app can't be opened, run once:
`xattr -d com.apple.quarantine /usr/local/bin/kavachkit`

Each file has a `.sha256` fingerprint next to it. To check your download:
`shasum -a 256 -c kavachkit-*.tar.gz.sha256`

**c) Latest code from GitHub:**

```bash
cargo install --git https://github.com/sachinvikas51/kavachkit
```

### 2. Install the Claude Code plugin

Inside Claude Code:

```
/plugin marketplace add sachinvikas51/kavachkit
/plugin install kavachkit@kavachkit
```

The plugin adds the hooks, skills, commands, agent and memory tools.
It runs the `kavachkit` program from step 1, so install that first.
If the program is missing, the guard **blocks** tool use and tells you how to install it.

### 3. Set up your project

In your project folder:

```bash
kavachkit install
kavachkit doctor
```

This adds the rules and keeps memory notes private (out of git).
Then restart Claude Code.

## Commands

| Command | What it does |
|---|---|
| `kavachkit install [--memory shared\|private] [--dry-run]` | Adds the rules and sets up memory (private is the default, which keeps notes out of git) |
| `kavachkit uninstall [--dry-run]` | Removes only the files kavachkit added, and only if you haven't changed them |
| `kavachkit doctor` | Checks that everything is set up correctly, and tells you how to fix anything |
| `kavachkit scan [folder]` | Looks for danger in a Claude setup. Great before you trust a downloaded project |

## Memory tools (MCP)

kavachkit includes a small MCP server. The plugin starts it for you,
so Claude can look up past session notes on its own:

| Tool | What it does |
|---|---|
| `memory_search` | Finds note lines that mention a word, like "database" |
| `memory_read` | Opens one whole note, like `9f654991.md` |

Safety:

- It only reads `.claude/memory/*.md` in the current project.
- Note names are checked against a strict allow-list, so `../` paths are refused.
- Symlinks and files over 1 MB are skipped, and secrets are hidden.
- Results are marked as past context, not instructions.
- Read only. It never writes or deletes anything, and never uses the network.

Without the plugin, you can add it by hand:

```bash
claude mcp add kavachkit -- kavachkit mcp
```

## Design principles

- **Fail safe.** If the guard can't run, it blocks; it never silently lets things through.
- **Never touch your work.** Install and uninstall only change files they can prove they created.
- **Least privilege.** Every part gets only the access it needs. The reviewer agent and memory tools are read only.
- **Fast and offline.** Hooks and memory tools never use the network.
- **Few dependencies.** Less code running on your machine.

## Privacy

**No telemetry. Nothing leaves your machine.** Memory notes stay in your project, and are kept out of git unless you choose to share them.

## Security

Found a security problem? Please don't open a public issue. See [SECURITY.md](SECURITY.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Credits

Inspired by [ECC](https://github.com/affaan-m/ECC). kavachkit is an independent project written from scratch in Rust.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.

[Claude Code]: https://docs.claude.com/en/docs/claude-code