# Meetup Intelligence

At a meetup I send short Notes (a text, a voice message or a link) to my Telegram bot. The bot is run by Hermes Agent, an AI agent that runs on my own machine, and Hermes saves each Note through `skill/scripts/meetup.py` into SQLite (a database in one local file). A Term heard on several Days (a tool, model or technique) becomes one linked Term, and the Graph View, a single web page, shows every Day and Term.

```text
Me:      MCP for tool calling
Hermes:  Saved. MCP, new Term.

Me:      notes from 12 Nov
Hermes:  12 Nov
         18:42 LangGraph
         → LangGraph: a library for building AI agents as step-by-step graphs. Also on 3 Dec.

         19:05 MCP for tool calling
         → MCP: a standard way for AI models to call outside tools. Only on this Day so far.
```

![The Graph View: a spiral galaxy with Days as gold stars and Terms as blue stars, and the Index of every Day and Term on the right](docs/graph-view.png)

*The Graph View, made from made-up example Notes. Each gold star is a Day, each blue star a Term, and a line joins a Term to every Day it came up on.*

Words in capitals (Note, Term, Day, Timeline, Graph View) are defined in [CONTEXT.md](CONTEXT.md).

## Install on Windows (the current setup)

You need Windows 10 or 11, Python 3.10 or newer, git and a Telegram bot. The commands are for PowerShell.

1. **Hermes Agent.** Install Hermes Agent and connect your Telegram bot (see Hermes's docs). Hermes runs natively on Windows, without WSL.

2. **This repository.** Clone it and open PowerShell in its folder.

3. **The data folder.** It holds the database and the Graph View (`graph.html`). It must be outside any git repository: the script refuses to run otherwise, so Notes can never be committed by accident. This sets the `MEETUP_DATA` user environment variable:

   ```powershell
   [Environment]::SetEnvironmentVariable("MEETUP_DATA", "$env:USERPROFILE\meetup-data", "User")
   ```

   Then open a new PowerShell window in this folder: only programs started after this see the variable.

4. **The skill.** Copy `skill/` into Hermes's skills folder and make the copy read-only. After a chat, Hermes may rewrite the skills it used; the read-only lock stops it from changing this one. The last line prints nothing when the copy matches. The first time, the first line says "File not found", which is fine. Run all four again after every change to `skill/`.

   ```powershell
   attrib -R "$env:LOCALAPPDATA\hermes\skills\meetup\*" /S
   robocopy skill "$env:LOCALAPPDATA\hermes\skills\meetup" /MIR /XD __pycache__
   attrib +R "$env:LOCALAPPDATA\hermes\skills\meetup\*" /S
   git diff --no-index skill\SKILL.md "$env:LOCALAPPDATA\hermes\skills\meetup\SKILL.md"
   ```

5. **Voice on your own PC.** This installs local Whisper speech-to-text and makes Hermes use it, so audio never leaves your PC and Hermes never falls back to a cloud service. The first voice message downloads Whisper's `base` model (about 150 MB).

   ```powershell
   hermes pm install --extra stt-whisper
   hermes config set stt.provider local
   ```

6. **Keep Notes sent while the PC is off.** Add this to `%LOCALAPPDATA%\hermes\config.yaml`. Otherwise Hermes drops the messages that arrived while it was not running. The channel prompt is optional: a standing instruction for that one chat.

   ```yaml
   platforms:
     telegram:
       extra:
         drop_pending_on_cold_boot: false
         channel_prompts:          # optional
           "<your chat id>": "This chat is only for meetup Notes. <the rest of your instruction>"
   ```

7. **Restart the gateway** (the part of Hermes that talks to Telegram), so it picks up all of the above:

   ```powershell
   hermes gateway restart
   ```

8. **Busy mode.** Send `/busy queue` to the bot once. A message sent while Hermes is still busy with the last one then waits its turn, instead of stopping that turn and maybe losing a Note.

9. **Try it.** Send `LangGraph` to the bot. It answers `Saved. LangGraph, new Term.` Then open the Graph View:

   ```powershell
   Invoke-Item "$env:USERPROFILE\meetup-data\graph.html"
   ```

## Run the tests

The script and its tests use only Python's standard library, so there is nothing to install.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m unittest discover -s tests
```

## Moving to a Linux VPS

Planned, not done yet. Hermes and the skill will move to a Linux VPS (a rented server that is always on), and the Graph View will get a secret link that anyone I give it to can open. The steps are in [the plan, Phase 6](docs/plan.md#phase-6-vps); the reasons are in [ADR 0003](docs/adr/0003-graph-view-at-a-secret-link.md).

## Where to read more

- [docs/spec.md](docs/spec.md): what it does, in detail, and how "done" is checked.
- [docs/plan.md](docs/plan.md): the build plan, phase by phase, with what was tested.
- [CONTEXT.md](CONTEXT.md): the glossary.
- [docs/adr/](docs/adr/): the decision records (ADRs): why each big choice was made.
