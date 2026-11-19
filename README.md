# Sheep CLI

AI agent for your terminal, with Sheep threat intelligence, powered by the [Sheep API](https://sheep.byfranke.com).

<img width="1102" height="580" alt="{2B7BA402-46F2-4CFE-9FC5-EE842C9E0BBD}" src="https://github.com/user-attachments/assets/68b31fc7-ff3e-4e7f-8d07-99ee9de4f4d6" />

## What it does

- **Agent for any task**: organize files, fix a script, investigate a log, set up a project. The agent plans, reads and changes files, runs commands and tells you what it did.
- **Sheep intelligence as tools**: CVEs, MITRE ATT&CK techniques and groups, Ransomware Intel, threat feeds and DFIR reports, looked up by the agent while it works.
- **Scheduled tasks** (1.5.0): run an agent task every day or every week, even with the terminal closed.
- **Desktop notice** (1.5.0): your system tells you when a scheduled task finishes and when an agent task took more than a minute.
- **Scripts and CI**: `sheep-cli -p "<task>"` runs a task without the interactive screen, with `--json` for pipelines.
- **CTI commands**: `/analyze` for IPs, domains, URLs, hashes and CVEs, `/feeds` (no token cost), `/pir` for your coverage profile, `--json`, PDF reports (`--report`) and STIX 2.1 (`--stix`).
- **Models**: `/model auto|scout|hunter|sage` picks Scout 2, Hunter 2 or Sage. On Sheep Pro and Sheep Pro Max the agent uses Sage by default.

## Safety

- Every command the agent wants to run asks you first, unless it only reads inside the folder you started in or matches a rule you saved. A rule never covers chained commands.
- The agent changes ordinary files in that folder without asking, and `/undo` gives back what it changed in the last task. Hidden files (`.env`, `.ssh`...) always ask, and `.git` and Sheep CLI's own settings are never changed.
- Passwords, keys and tokens found in files and command output are masked before anything is sent to Sheep.
- `/agent mode ask` shows each file change and asks before applying it. The `plan` mode (TAB on an empty line) only describes the plan.

## Install

Linux / macOS:

```bash
curl -fsSL https://sheep.byfranke.com/install.sh | bash
```

Windows (PowerShell):

```powershell
iwr https://sheep.byfranke.com/install.ps1 -UseBasicParsing | iex
```

The installer picks the binary for your platform from the latest release, checks its SHA-256 against the published `SHA256SUMS` and installs to `/usr/local/bin/sheep-cli` (Linux / macOS) or `%LOCALAPPDATA%\Programs\sheep-cli` (Windows).

Pin a version or install elsewhere:

```bash
curl -fsSL https://sheep.byfranke.com/install.sh | SHEEP_CLI_VERSION=v1.5.0 bash
curl -fsSL https://sheep.byfranke.com/install.sh | SHEEP_CLI_INSTALL_DIR=$HOME/.local/bin bash
```

### Manual download

Each [release](https://github.com/byfranke/sheep-cli/releases) ships five binaries plus `SHA256SUMS`:

| Platform | Binary |
|---|---|
| Linux x86_64 | `sheep-cli-linux-x64` |
| Linux aarch64 | `sheep-cli-linux-arm64` |
| macOS Intel | `sheep-cli-macos-x64` |
| macOS Apple Silicon | `sheep-cli-macos-arm64` |
| Windows x64 | `sheep-cli-windows-x64.exe` |

Verify before running:

```bash
sha256sum -c --ignore-missing SHA256SUMS
```

## Update

Run the install command again. If you already have the latest version it stops without downloading anything; otherwise it replaces the binary and keeps your token, sessions and preferences (`~/.sheep-cli/`). Sheep CLI also tells you at start-up when a newer version is out (at most once a day; `SHEEP_CLI_NO_UPDATE_CHECK=1` turns it off), and `/update` shows the command for your system.

## Usage

```bash
# Launch the agent. On the first run it asks for your token.
sheep-cli

# Or save the token directly
sheep-cli token <your-token>

# One task without the interactive screen (scripts, CI)
sheep-cli -p "list the open ports in nmap.xml and flag the risky ones" --json

# IOC analysis
sheep-cli analyze 1.2.3.4
sheep-cli analyze CVE-2024-3400 --report report.pdf

# All commands
sheep-cli --help
```

In scripts and CI, set `SHEEP_API_TOKEN` instead of saving the token: it is read on every run and never written to disk.

## Scheduled tasks

```bash
sheep-cli schedule add "Summarise the exploited CVEs of the week" --weekly mon@08:00
sheep-cli schedule add "Check the logs in this folder for failed logins" --daily 07:30
sheep-cli schedule list            # tasks, when they run, last result
sheep-cli schedule run <id>        # run one now
sheep-cli schedule remove <id>
```

Your system runs the task at that time (cron on Linux, launchd on macOS, Task Scheduler on Windows), in the folder where you created it. Nobody is there to confirm, so a scheduled task only reads: file changes and risky commands are refused. `--allow-edits` lets it change files in that folder (risky commands stay refused). Each run has its own token limit (`--budget`, default 100k, up to 500k). Results are saved in `~/.sheep-cli/runs/` (the last 30 per task). The system schedule only holds the task number: the text of the task stays in your private Sheep CLI folder.

Desktop notices: off with `/prefs set notify off` or `SHEEP_CLI_NO_NOTIFY=1`. On Linux they use `notify-send`.

## Get a token

Generate it in the Sheep Platform, under Conta: [sheep.byfranke.com/app#account](https://sheep.byfranke.com/app#account). No plan yet: [sheep.byfranke.com/pages/store](https://sheep.byfranke.com/pages/store).

Trial and paid plans (Sheep Plus, Sheep Pro, Sheep Pro Max, Black Sheep gift cards) all use the same CLI. The agent uses tokens from your plan at every step.

## Support

- Documentation: [sheep.byfranke.com/pages/sheep-cli](https://sheep.byfranke.com/pages/sheep-cli)
- Discord: [sheep.byfranke.com/discord](https://sheep.byfranke.com/discord)
- Issues: [github.com/byfranke/sheep-cli/issues](https://github.com/byfranke/sheep-cli/issues)
- Commercial / security: [byfranke.com/#Contact](https://byfranke.com/#Contact)

## License

[byFranke License](LICENSE): proprietary, with use granted for personal and commercial purposes. Redistribution requires prior written consent. See the [Sheep Terms of Service](https://sheep.byfranke.com/pages/terms) and [Privacy Policy](https://sheep.byfranke.com/pages/privacy).
