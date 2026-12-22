# Build plan: Meetup Intelligence, first version

## Context

The [spec](spec.md) was finished and committed on branch `first-version` (commit `c6ba299`) before any code existed. Phases 1 to 5 roll it out, **one per part of the spec, in the spec's build order**. Phase 6, added on 19 Dec 2026, moves the finished version to the VPS in two steps, 6a and 6b. Every phase ends at a **checkpoint**: a fixed list of things that must be true before the next phase starts. Work stops at each checkpoint until you confirm it.

Words in capitals (Note, Term, Day, Timeline, Graph View) are defined in `CONTEXT.md`. "Criterion 1" to "Criterion 15" are the Success Criteria in the spec.

## Overview

| Phase | Part | Who | Checkpoint (short) |
|---|---|---|---|
| 0 | Setup | Claude | Tests run, plan saved in the repository |
| 1 | `store` | Claude | Criteria 1 to 8 pass as automated tests |
| 2 | `capture` | You set up Hermes, Claude writes the skill | Criteria 9 and 10 hold in Telegram |
| 3 | `lookup` | Claude, you try it | Criterion 11 holds in Telegram |
| 4 | `edit` | Claude, you try it | Criterion 12 holds in Telegram |
| 5 | `graph-view` | Claude, you look at it | Criterion 13 holds in the browser |
| 6a | `move` | Claude over SSH; you type sudo and sign in to OpenAI | Criteria 1 to 12 hold on the VPS |
| 6b | `link` | Claude; you type sudo and sign in to Tailscale | Criteria 14 and 15 hold on the VPS |

Phase 5 only needs Phase 1. If your Hermes setup is not ready when Phase 1 ends, Phase 5 moves forward and Phases 2 to 4 follow after it.

## Decisions made in this plan

1. **Graph library: 3d-force-graph, version 1.80.2, loaded from jsDelivr with a checksum.** Changed on 25 Nov 2026: the picture is 3D, so D3 (flat only) was replaced. 3d-force-graph is the usual library for a 3D graph that arranges itself and can be turned, zoomed and dragged. The name tags are ordinary buttons laid over the picture, so every dot stays reachable by keyboard and keeps the square or round key from the approved example.
2. **The real Graph View keeps what the example shows (legend, counts, click panel) around a 3D picture, in its own design.** Changed on 25 Nov 2026, after looking at what recent award-winning sites (Awwwards Sites of the Day) have in common: the page is set like a printed index. It is black and white plus one colour (orange for a Day; a Term is the text colour), with very large type against small monospace labels, a catalogue number for every dot, and the selected name printed large behind the picture. The page opens on the Index, a list of every Day and Term. It drops the two parts that only explain the example: the "Send a new Note" button and the "What is stored behind the picture" table.
3. **"Inside this repository" is checked as "inside any git repository".** The script walks up from the data folder and refuses if it finds a `.git` folder. This still works after `skill/` is copied into Hermes's skills folder.
4. **Term names ignore upper and lower case**, so "langgraph" cannot become a second Term next to "LangGraph". Deciding that "Lang Graph" means LangGraph stays Hermes's job, as the spec says.
5. **The Graph View looks like a real galaxy.** Changed on 18 Dec 2026. This replaces the look in Decision 2 (the printed index) and keeps the rest of it: the Index, legend, counts, click panel, catalogue numbers and layout. The dots sit inside a spiral galaxy that turns and comes closer together with them. The galaxy is a model drawn by the page itself (about 10,000 stars and 800 soft clouds, placed once and drawn again on every frame), not a photo, so the page still needs no picture file. What makes it read as real is copied from telescope pictures such as Hubble's Whirlpool Galaxy: a cream core of old stars, two blue arms strung with star clusters and pink gas clouds, dark dust along the inner side of each arm, far more faint stars than bright ones, and four thin needles of light on the brightest stars. Two more references, picked from a board of 16 real designs, set the rest: the galaxy graph of the Obsidian plugin Vault Orrery (138 upvotes on r/ObsidianMD) and "The Network Behind the Cosmic Web" by Kim Albrecht (Bronze, Information is Beautiful Awards 2016). The dots and lines are drawn as part of that sky, not laid over it (this part was restyled with the Codex CLI, model GPT-6.3-Astra). A Day is a white-hot star with a gold bloom and needles and is no longer orange; it grows with its number of Notes. A Term is a smaller star, tinted from ice blue to violet so that not every Term looks the same (the tint has no meaning); it grows with the number of Days it came up on. A line is a thin curve of light that runs from the gold of its Day to the blue of its Term and fades in the middle. The library's own balls stay in place, invisible, only so that a click or the pointer still hits a dot. The dots are drawn gently toward the galaxy's disc and stay out of its bright core, where a name could not be read; the picture starts seen from above at an angle. The name tags are plain glowing text; a tag's frame only shows when it is pointed at, focused or selected, and a tag moves above its dot when there is no room under it. The counts and panel are set like an instrument: small monospace labels, hairlines and corner marks. The large name printed behind the picture is gone. The light theme is the same sky as a printed star chart: the galaxy's stars as ink points on paper, Days in ochre, no glow. Movement stays calm: the picture turns slowly until touched, and light runs only along the lines of the selected dot. The spec's Graph View section was updated to match on 19 Dec 2026.

## The script's commands

This is the contract between Hermes and `meetup.py`. Every command prints JSON. Every argument is a plain string, so Hermes never has to quote JSON on a Windows command line.

| Command | What it does | Phase |
|---|---|---|
| `terms` | Lists every Term with its description | 1 |
| `save --kind text\|voice\|link --text "…" [--term NAME]… [--describe NAME "…"]… [--at TIME]` | Saves a Note under its Day and links its Terms. Says for each Term whether it is new and which other Days it came up on | 1 |
| `describe NAME "…"` | Sets or replaces a Term's description | 1 |
| `day [YYYY-MM-DD]` | Returns that Day's Timeline. Without a date: the current Day | 1 |
| `recent [--n 10]` | Lists the latest Notes with ids, so Hermes can find "that" Note | 1 |
| `correct NOTE_ID --text "…" [--term NAME]…` | Rewrites a Note and relinks its Terms. Returns old and new text | 1 |
| `rename OLD NEW [--description "…"]` | Renames a Term and replaces the old name in its Notes. Merges if NEW exists | 1 |
| `merge A B [--keep NAME]` | Makes two Terms one. The older keeps its name unless `--keep` says otherwise | 1 |
| `delete NOTE_ID` | Removes a Note | 1 |
| `graph` | Writes `graph.html` into the data folder | 5 |
| `link` | Returns the Graph View's secret link | 6b |
| `new-link` | Gives the Graph View a new secret link; the old one stops working | 6b |

`--at` sets the save time by hand. It exists so the example data (Notes on 12 Nov and 3 Dec) can be loaded for Criterion 13.

## Files

```
.gitignore                          .venv/ and __pycache__/
docs/plan.md                        this plan
skill/scripts/meetup.py             the script
skill/scripts/graph_template.html   the Graph View page without data
skill/SKILL.md                      instructions for Hermes
tests/test_meetup.py                one test per rule
```

The database (`meetup.db`) and `graph.html` live in the folder named by `$env:MEETUP_DATA`, never in the repository. On the VPS, `MEETUP_DATA` is set in Hermes's `.env`, and the published copy of the page lives in its `site/` subfolder.

---

## Phase 0: Setup

1. Add `.gitignore` for `.venv/` and `__pycache__/`.
2. Create `.venv` and an empty `tests/test_meetup.py` that runs.

**Checkpoint 0**
- [ ] `python -m unittest discover -s tests` runs without error.
- [ ] Plan and `.gitignore` are committed on `first-version`.

## Phase 1: `store`

Each task: write the tests first, then the smallest code that passes, run all tests, commit.

| Task | Work | Proves |
|---|---|---|
| 1.1 | Three tables (`notes`, `terms`, `note_terms`) and `day_of()`, the 04:00 rule | Criterion 1 |
| 1.2 | `save_note()` and `list_terms()` | Criterion 2 |
| 1.3 | `timeline()`: a Day's Notes in saved order, each Term with description and other Days | Criterion 3 |
| 1.4 | `correct_note()`, `rename_term()`, `merge_terms()`, `delete_note()`, removal of unused Terms | Criteria 4, 5, 6, 7 |
| 1.5 | Data folder check and the command line for all commands except `graph` | Criterion 8 |

Tests use an in-memory SQLite database. Functions take the database connection as an argument and SQL uses `?` parameters, following the spec's Code Style.

**Checkpoint 1**
- [ ] All tests pass, with at least one test for each of Criteria 1 to 8.
- [ ] This works by hand against a throwaway folder outside the repository:
  ```powershell
  $env:MEETUP_DATA = "$env:TEMP\meetup-try"
  python skill\scripts\meetup.py save --kind text --text "LangGraph" --term LangGraph --at 2026-11-12T18:42
  python skill\scripts\meetup.py day 2026-11-12
  ```
- [ ] The same command with `MEETUP_DATA` pointing into the repository stops with an error.
- [ ] You confirm before Phase 2 starts.

## Phase 2: `capture`

**Your setup (can start today, alongside Phase 1):**

1. Install Hermes on Windows and connect the Telegram bot.
2. Select the `local` voice transcription provider. This answers the spec's second open setup question. Done on 19 Dec 2026: `hermes pm install --extra stt-whisper`, `hermes config set stt.provider local`, then `hermes gateway restart`.
3. Set `drop_pending_on_cold_boot` to `false` (ADR 0002), so Notes sent while the PC is off are not lost.
4. Set the data folder once:
   ```powershell
   [Environment]::SetEnvironmentVariable("MEETUP_DATA", "$env:USERPROFILE\meetup-data", "User")
   ```
5. Find where your own skills go (expected `%LOCALAPPDATA%\hermes\skills\`). This answers the spec's first open setup question.

**Claude's tasks:**

| Task | Work |
|---|---|
| 2.1 | Read the Hermes skill documentation again, then write `skill/SKILL.md` with the capture section only |
| 2.2 | Copy `skill/` into Hermes's skills folder |

Changed on 18 Dec 2026 from a link to a copy. After every chat, Hermes's background review may rewrite the skills it used, and through the link it rewrote `skill/SKILL.md` in this repository (0.3.0 to 0.3.1, right after the 2b test). With a copy, the repository stays as written.

Locked on 19 Dec 2026. The review rewrote the copy twice more (0.4.1, 0.5.1), each time dropping the web-search warnings, so the copy's files are now read-only. Hermes's file writer is refused on a read-only file and the file stays as it was; the review keeps working for Hermes's memory and its other skills. After every change to `skill/`, refresh the copy this way, and before every Telegram test check that it still matches:

```powershell
attrib -R "$env:LOCALAPPDATA\hermes\skills\meetup\*" /S
robocopy skill "$env:LOCALAPPDATA\hermes\skills\meetup" /MIR /XD __pycache__
attrib +R "$env:LOCALAPPDATA\hermes\skills\meetup\*" /S
git diff --no-index skill\SKILL.md "$env:LOCALAPPDATA\hermes\skills\meetup\SKILL.md"
```

Hermes's busy mode is `queue` (set with `/busy queue` in Telegram on 18 Dec 2026). With the default `interrupt`, a message sent before Hermes finished the last one stopped that turn: its reply was lost, and a Note not yet saved could be lost too. With `queue`, each message waits for its own turn.

**Checkpoint 2a: the connection** (the smallest possible check, done first on purpose)
- [x] In Telegram, Hermes runs `meetup.py terms` and reports the result. If this fails, we fix it before writing more instructions.

**Checkpoint 2b: capture** (tested in Telegram on 18 Dec 2026)
- [x] A text and a link each get a one-line answer and appear in the Day's Timeline (Criterion 9).
  Voice skipped for now: Hermes's `local` speech-to-text (faster-whisper) is not installed, so voice messages get "please resend or type it" and are not saved.
- [x] "Model Context Protocol" sent after "MCP" answers "MCP already existed" and creates no new Term (Criterion 10).
- [x] A failed web lookup still saves the Note, and the reply says the description is missing.
  "The Quorvexa toolkit looks interesting" (a made-up name) was saved without a description and answered "lookup failed".
  Hermes searches with OpenAI's built-in web search (the `openai-native` backend), which runs on OpenAI's side and leaves no tool call in Hermes's history. The proof is in `%LOCALAPPDATA%\hermes\logs\agent.log`: the Quorvexa call read about 8,200 more input tokens than its neighbours and took 10.3 s, the same pattern as the 5 Dec test searches, while a call without search reads no extra and takes about 2 s.
- [x] You confirm before Phase 3 starts. (Confirmed 18 Dec 2026.)
- [x] The checks above pass again on skill 0.3.2. The test ran on 0.3.0; Hermes then rewrote it to 0.3.1. 0.3.2 keeps Hermes's new rules (voice failures, exact text, matching search results, adoption statements are Notes) and puts back the web lookup warnings it removed.
  Re-run on 18 Dec 2026 with skill 0.4.0, which holds 0.3.2's capture section unchanged: a text ("Saved. LangGraph already existed. CrewSI, new Term, lookup failed."), the link and "Model Context Protocol …" ("MCP already existed, also on 4 Dec.") and "The zentrivo framework looks promising" ("Saved. zentrivo, new Term, lookup failed."). The CrewSI and zentrivo calls each read about 8,000 extra tokens and took 11 s, so the web lookup ran.
  Known gap until Phase 4: "Ohh sorry its CrewAI" after the CrewSI typo is saved as a new Note, and the junk Term CrewSI stays.
  Hermes's background review rewrote its copy twice during this test (0.4.1: web warnings removed again, corrections saved as Notes, blank lines between Notes). The copy was reset to 0.4.0; the repository was not touched.

## Phase 3: `lookup`

| Task | Work |
|---|---|
| 3.1 | Add the lookup section to `SKILL.md`: turn "notes from 12 Nov" or "yesterday" into a date, run `day`, answer in the spec's format |

**Checkpoint 3** (tested in Telegram on 18 Dec 2026, skill 0.4.0)
- [x] "notes from 12 Nov" returns the Timeline in the spec's format (Criterion 11).
  "Notes from 4 dec" and "What did I note today" returned the right Notes, Terms, descriptions, "Also on" and "Only on this Day so far." lines, and "no description yet" for Zorblax, in the right order. Hermes put a blank line between Notes; you chose to keep it, so the spec and skill 0.4.2 now ask for it. The `**` date is bold in Telegram: Hermes's Telegram adapter turns standard Markdown into Telegram's MarkdownV2, and the log shows no plain-text fallback for that reply.
- [x] A Day without Notes answers "No Notes on …". ("Notes from 1 dec" → "No Notes on 1 Dec.")
- [x] You confirm before Phase 4 starts. (Confirmed 18 Dec 2026.)

## Phase 4: `edit`

| Task | Work |
|---|---|
| 4.1 | Add the edit section to `SKILL.md`: find "that" Note with `recent`, then run `correct`, `rename`, `merge` or `delete`, and answer with old → new |

**Checkpoint 4**
- [x] "that's LangGraph" after a wrong transcript answers with old → new, and the junk Term is gone (Criterion 12).
  Tested in Telegram on 18 and 19 Dec 2026 with skill 0.5.0. Voice is not set up yet, so the wrong transcript was typed:
  - "Land Graph habdles agent loops well", then "That's LangGraph". Hermes had already linked Land Graph to LangGraph, so no junk Term was made. The correction saved "LangGraph habdles agent loops well": only the wrong words changed. Its reply was lost because the next message stopped the turn (busy mode was still `interrupt`, see task 2.2).
  - Sent as a reply to "The Quorvexa toolkit looks interesting": "That's CrewAI". Reply: `Changed. "Quorvexa" → "CrewAI". Now linked to CrewAI. Removed Quorvexa.` The junk Term Quorvexa is gone.
  - Before Telegram: nine simulated runs against example data, all right, and two spec reviews whose ten fixes are in.
- [x] Rename, merge and delete each work once by chat.
  - Merge: "CrewSI and CrewAI are the same, keep CrewAI" gave `Merged. "CrewSI" → "CrewAI".` The 2b junk Term CrewSI is gone, and its Note now reads "We compared LangGraph and CrewAI".
  - Rename: "Rename zentrivo to Zentrivo" gave `Renamed. "zentrivo" → "Zentrivo". Lookup failed.` The Term and its Note text were renamed.
  - Delete, sent as replies: `Deleted. "Ohh sorry its CrewAI".` (the 2b gap) and `Deleted. "Hi".` A first try without Telegram's Reply reached Hermes with no reply attached. Without one, "that" means the newest Note.
  - In queue mode, two messages sent back to back each got their own reply.
- [x] You confirm before Phase 5 starts. Confirmed 19 Dec 2026.

## Phase 5: `graph-view`

| Task | Work |
|---|---|
| 5.1 | `graph_template.html`: the Index, legend, counts and click panel around a 3D picture. 3d-force-graph places the dots. The data comes from one embedded JSON block |
| 5.2 | `write_graph()` and the `graph` command. Every changing command rewrites the page. Note text is embedded safely, so a Note containing HTML cannot break the page. One test for that |
| 5.3 | Load the example data with `save --at …` into a throwaway folder and generate the page |

**Checkpoint 5**
- [x] All tests still pass (31, on 19 Dec 2026, with the galaxy look from PR #5 merged onto the Phase 4 work).
- [x] The page for the example data shows four dots and three lines, and clicking each dot shows the right panel (Criterion 13).
  - Checked on 19 Dec 2026 in a browser. The example data was loaded with `save --at`: "LangGraph" on 12 Nov, then "MCP for tool calling" and the voice Note "Lang Graph" on 3 Dec. The counts read 02 Days, 02 Terms, 03 lines.
  - Each of the four dots opens the right panel, whether clicked in the picture or by its name tag: the Timeline for each Day, and the description and Notes for each Term.
  - A page with no Notes says "No Notes yet". A page built from a copy of the real data (2 Days, 5 Terms, 7 lines) is also right, and the browser showed no console errors.
  - Two independent reviews, one against the spec and one with awkward data, led to four fixes in the page. The button's theme choice is no longer saved, so every reload follows the PC's setting again, as the spec says. A Day now keeps growing up to about 60 Notes, where before it stopped at 5. Long names wrap in the panel, and line breaks in a Note are kept.
  - Two edge cases are left as they are, because Hermes picks the Term names. A carriage return inside a Term name breaks clicking that Term in the panel, and capitals are matched without regard to case only for A to Z, so "Über" and "über" are two Terms.
- [x] The page looks right on the PC and on a phone, in the dark and the light theme. You judge this. You judged your own page on 19 Dec 2026, rebuilt from the real data (3 Days, 7 Terms, 9 lines), after seeing screenshots of the example data on PC and phone in both themes.
- [x] After a new Note in Telegram, the page shows it when reloaded.
  - On 19 Dec 2026, "RAG still beats fine-tuning for our docs" got `Saved. RAG, new Term. Fine-tuning, new Term.` The save rebuilt `graph.html` with the galaxy look from Hermes's locked copy. The page now holds 3 Days (19 Dec is new), 7 Terms and 9 lines.
  - A first try never reached Hermes. At 11:04 its Telegram connection timed out for about a minute, and no message arrived until the second try at 11:46.

## Final checkpoint: first version done

- [x] All 13 Success Criteria hold on your Windows PC. Checked on 19 Dec 2026, with skill 0.5.4 and 32 tests.
  - Criteria 1 to 8 pass as automated tests. An independent audit opened each test and confirmed that it asserts the criterion's exact wording. For Criterion 4, the audit found that a corrected text was gone from every query but could stay as raw bytes in the database file. `meetup.py` now turns on SQLite's `secure_delete`, and a new test reads the raw file. Edits made before this fix can still leave old bytes in the file.
  - Criterion 9, voice: local speech-to-text was installed with `hermes pm install --extra stt-whisper`, `stt.provider` was set to `local` and the gateway was restarted. The first voice test was saved as a text Note with the quote marks kept, because Hermes hands a transcript over as `"<transcript>"` and nothing else. Skill 0.5.3 saves it as `voice`, without the quotes. The retest "Identity AI makes typed agents easy." (Whisper misheard "Pydantic") was saved as a voice Note, got a one-line answer, and showed in the Timeline. Hermes tried the graphics card first and fell back to the processor by itself, because the CUDA library is missing.
  - Criterion 10, re-run on the current skill: "Model Context Protocol is next" got `MCP already existed, also on 4 Dec and 18 Dec.`
  - Criterion 11, re-run: "Notes from today" returned the Timeline in the spec's format, including the voice Note.
  - Criterion 12, with real voice transcripts: three corrections each answered old → new and removed the junk Term. The first two were spoken and misheard again ("Pidentic A-R", "FIDENTIC A-I"). The typed one ended it: `Changed. "FIDENTIC A-I" → "Pydantic AI". Now linked to Pydantic AI (new Term). Removed FIDENTIC A-I.` Whisper's `base` model struggles with this name, so names like it are easier to correct by typing.
  - Deleting by Reply on a voice message worked, but the reply carries the audio, not its text. The agent spent 139 s working out how to transcribe it and downloaded a second speech model. Skill 0.5.4 gives it one command that uses Hermes's own model (about 3 s); that path has not run live yet.
  - In the same turn, Hermes's agent tried to rewrite the skill. The read-only lock refused, which is the first live test of the lock.
  - Criterion 13 was checked in Checkpoint 5.
- [x] The two open setup questions in the spec are answered and written into the spec: the skills folder and `stt.provider`.
- [x] No Notes, database, keys or tokens are in the repository. An audit checked all commits on every branch, including GitHub's, plus the PR descriptions. No database file, key, token, chat id or Windows user id was ever committed.
  - The repository is public. The plan quotes the test messages you sent as evidence, and so do some PR descriptions. You chose to keep them, because they are made-up test sentences.
  - The skill's correct and delete examples used a real Note's text and id. Skill 0.5.2 uses a made-up one, so a copied example cannot touch real data.
- [ ] You decide whether to merge into `main`. PRs #4, #6 and #7 were merged into their stacked branches (`capture`, `lookup`, `edit`), so `main` still lacks Phases 3 to 5. The final checkpoint PR brings all of it to `main`.

## Phase 6: the VPS

Added on 19 Dec 2026, after the first version was done. Hermes and the skill move from the PC to my Linux VPS (2 vCPU, 4 GB RAM, 64 GB HDD, no provider backup), which starts with an empty database. The Graph View gets a secret link ([ADR 0003](adr/0003-graph-view-at-a-secret-link.md)). Split on 19 Dec 2026 into two steps, each with its own checkpoint, commit and PR: **6a** moves the bot and tests it end to end in Telegram (the tests for Criteria 1 to 8, then Criteria 9 to 12 again); **6b** adds the Graph View's link (the new Criteria 14 and 15). Criterion 13 uses the example data, so it stays checked on the PC.

In this phase, "your user" is the admin user you log in to the VPS with. The PC reaches it through the SSH alias `meetup-vps`, and Hermes's own user through `meetup-hermes`. The VPS's address, the user names, the Tailscale names and the time zone stay out of this public repository.

Tailscale (used in 6b) is a service that joins your devices into a private network. Its Funnel feature makes one folder on the VPS reachable from the public internet through Tailscale's servers, at a free HTTPS address like `https://vps.example.ts.net`. In the commands below, `<tailnet>` stands for your Tailscale network's name, shown on Tailscale's admin page. Funnel needs no incoming port: visitors reach the page through Tailscale's servers.

**Decided (settled in a Q&A on 19 Dec 2026):**

1. **Graph View:** Funnel publishes one folder, `site/` inside the data folder. That folder holds only an empty `index.html` and the page under a long random name. The empty `index.html` also stops Tailscale from showing a list of the folder's files. The database sits one folder up, outside what is served. Changing the link renames the page, so Hermes needs no rights in Tailscale. Only your user controls Tailscale. If Hermes's user could control it (Tailscale calls that being its "operator"), Hermes's agent could publish any file on the server, the database included.

   ```
   /home/hermes/meetup-data/      the data folder (MEETUP_DATA), never served
   ├── meetup.db
   ├── graph.html                 the page, as on the PC
   └── site/                      the only folder Tailscale serves
       ├── index.html             empty
       └── k3V9qLm2XyP8.html      the page under its secret name (made-up example)
   ```

2. **Time zone:** the VPS clock follows your home time zone (`timedatectl`). It already did on 19 Dec 2026, so nothing changes. No code changes either. Hermes's own `timezone` setting stays empty, so it follows the clock.
3. **No backup for now.** Known risk: a broken disk loses every Note. `hermes backup` would not help either, because the data folder is outside Hermes's folder.
4. **The VPS starts with an empty database.** The PC keeps its copy as it is.
5. **The PC's bot stops for good.** Two machines polling one bot knock each other off: Telegram answers "409 Conflict", and each Note lands on whichever machine fetched it. Hermes stays installed on the PC, but its `.env` loses the bot token, because any Hermes window there could otherwise start a gateway that polls again.
6. **Hermes starts fresh, settings only** (listed under Phase 6a). Its memory and chat history from testing stay on the PC. It signs in to OpenAI again with a device code, because two machines sharing one sign-in can log each other out.
7. **Voice:** local Whisper `small` on the CPU, with Term names as spelling hints, so the audio stays on the VPS. If `small` is too slow or keeps mishearing, fall back to `base`. OpenAI's speech-to-text stays a later option and its own decision: it sends the audio to OpenAI and needs an API key that you would paste.
8. **Hermes runs as its own Linux user `hermes`, without admin rights,** because its agent runs shell commands. Claude does the server work over SSH and shows each step. Admin steps (`sudo`) run in a Terminal tab, where you type your password yourself.
9. **The skill's copy lives in `/opt/meetup-skills/meetup` and belongs to your user.** Hermes's user can read it but not write it. This replaces the read-only lock from Phase 2, which does not hold on Linux: there, Hermes's file writer replaces a read-only file whenever the folder itself is writable. One gap stays: a copy anywhere in Hermes's own skills folder (`~/.hermes/skills`) that is named `meetup`, by its folder or by `name: meetup` in its `SKILL.md`, would win over this one, and Hermes's agent can write there. The deploy command and Checkpoint 6a check that none exists.
10. **The skill has its own Python on the VPS,** added on 21 Dec 2026. `SKILL.md` calls `python`, but Debian only has `python3`, and Hermes's own Python sits in a folder whose name changes with updates. So `/opt/meetup-venv`, a virtual environment that belongs to your user, holds `faster-whisper`, and a two-line `python` wrapper in `/home/hermes/.local/bin` starts it. It is not inside `/opt/meetup-skills`, because Hermes searches that folder at every depth. `av` is pinned to 18.1.1, the version Hermes uses: `faster-whisper` 1.2.1 fails with `av` 19.1.0.

### Phase 6a: `move`

| Task | Who | Work |
|---|---|---|
| 6a.1 | Claude | `SKILL.md` 0.6.0: drop `platforms: [windows]`, which hides the skill on Linux. The command that transcribes a voice message you replied to uses `small` |
| 6a.2 | You, then Claude | SSH key: done on 19 Dec 2026. The VPS already accepted this PC's key and allows key logins only. The key has a passphrase, so it was loaded once into Windows' key agent (`ssh-agent` set to start automatically, then `ssh-add`), and Claude runs its SSH commands with Windows' own `ssh` (`C:\Windows\System32\OpenSSH\ssh.exe`), which uses that agent; Git Bash's `ssh` does not. The `meetup-vps` alias is in `~/.ssh/config` on the PC. Found on the VPS: Debian 13; `git`, `curl` and `libatomic1` already installed, `rsync` missing; `sudo` asks for your password; 3.8 GB of memory with about 2.9 GB free and no swap; only SSH open to the internet. Another Telegram bot of yours runs there on its own bot token, so it does not clash with Hermes |
| 6a.3 | Claude, you type sudo | Base system: the package `rsync` (the others Hermes needs, `git`, `curl` and `libatomic1`, are already there). The user `hermes`, with no password and no sudo, and this PC's key for it (alias `meetup-hermes` in `~/.ssh/config`). `loginctl enable-linger hermes`, so Hermes's background service runs without anyone logged in and starts at boot |
| 6a.4 | Claude, you type sudo | Skill: clone the public repository into your home folder, create `/opt/meetup-skills` and make it yours, deploy with the command below, and run the tests on the VPS |
| 6a.5 | Claude, you paste and sign in | Hermes, as `hermes`: the installer with `--non-interactive`, which starts no gateway yet, then `hermes pm install --extra stt-whisper`. The settings below. You paste `TELEGRAM_ALLOWED_USERS` into `.env` (the bot token comes later, in 6a.6), then sign in with `hermes auth add openai-codex` and type the code it shows on your phone. Claude's one-off SSH commands call `~/.local/bin/hermes` by its full path, because a one-off command does not read the shell setup that puts it on the PATH |
| 6a.6 | Claude, you watch | Switch-over, in this order. On the PC: close every Hermes window (chat, terminal interface, desktop app), take `TELEGRAM_BOT_TOKEN` out of Hermes's `.env`, run `hermes gateway stop` and `hermes gateway uninstall`, and check that `schtasks /Query /TN Hermes_Gateway` fails and the process check below finds nothing. Only then, on the VPS: you paste `TELEGRAM_BOT_TOKEN` into Hermes's `.env`, and Claude runs `hermes gateway install`, which sets Hermes up as a background service of the `hermes` user. Until the token is there, no Hermes window on the VPS can start a bot by accident. Messages sent in between are kept, because `drop_pending_on_cold_boot` is `false` |

**Done on 22 Dec 2026:** 6a.1 to 6a.6 and Checkpoint 6a. Only the VPS polls.
- 6a.1: skill 0.6.0.
- 6a.3: `rsync` installed. The user `hermes` exists with no password and no sudo, its home folder is private, linger is on, and the `meetup-hermes` alias logs in as it. `/opt/meetup-skills` belongs to your user.
- 6a.4: the clone is on this phase's branch, and all 32 tests pass with Debian's Python 3.13. After the deploy, `hermes` was refused when creating, renaming and changing files in `/opt/meetup-skills/meetup`.
- 6a.5: Hermes 1.0.8, installed with `--non-interactive`. Its optional desktop-control tool, `cua-driver`, failed to install; a server has no screen, so it is not needed. `stt-whisper` is installed, and the Whisper `small` model (484 MB) was downloaded ahead of the first voice Note. The settings below were set and read back, and Hermes lists `meetup` as an external, enabled skill. `TELEGRAM_ALLOWED_USERS` was copied from the PC's `.env`; it is an id, not a secret. The OpenAI sign-in with a device code worked, and a one-shot test (`hermes -z`) answered in 27 s.
- For 6a.6: a one-shot `hermes` command starts a temporary gateway that stops by itself after 10 idle minutes. Run `hermes gateway stop` on the VPS before pasting the bot token, so no such gateway is running when the token arrives.
- 6a.6: the PC's gateway, its scheduled task and its token are gone. The VPS gateway runs as a service and connected to Telegram. The token went from the PC's clipboard to the VPS over SSH, without being shown.
- Decision 10's Python: with the running gateway's `PATH`, `python` saved a Note in a throwaway database, and the skill's transcription command got a short spoken sentence right in 12 s, loading the model included.
- Telegram tests on the VPS: Criteria 9 to 12 hold. A 5.4 s voice message took 8.5 s to transcribe and 20 s until the answer, with about 2 GB of memory still free, so `small` stays. It heard "Asian" for "agent", which a reply to the voice message corrected. "sorry, it's CrewAI" changed CrewAY to CrewAI and removed the wrong Term.
- Reboot: Hermes connected to Telegram by itself about 30 s after boot, and the other bot came back too. It answered "notes from today" correctly and saved a new Note.

The skill's Python (Decision 10), after `sudo` has made `/opt/meetup-venv` and given it to your user. The first two lines run as your user, the last as `hermes`:

```bash
python3 -m venv /opt/meetup-venv && /opt/meetup-venv/bin/pip install faster-whisper==1.2.1 av==18.1.1
chmod -R go-w /opt/meetup-venv
printf '#!/bin/sh\nexec /opt/meetup-venv/bin/python "$@"\n' > ~/.local/bin/python && chmod 755 ~/.local/bin/python
```

The SSH key (6a.2), for a PC that has none on the VPS yet, in PowerShell. The first line makes a key only if the PC has none; press Enter at its passphrase prompt, or load a key that has one into Windows' key agent as above. The second appends the PC's public key to the VPS user's list of allowed keys:

```powershell
if (-not (Test-Path "$env:USERPROFILE\.ssh\id_ed25519.pub")) { ssh-keygen -t ed25519 }
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh <your user>@<VPS address> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

Hermes's settings on the VPS (6a.5), all set with `hermes config set`. It stores list and mapping values as real YAML (checked on 20 Dec 2026), so the channel prompt and `skills.external_dirs` need no hand edits. `/opt/meetup-skills` is the parent folder; Hermes looks inside it for skill folders:

```yaml
model:
  default: "gpt-6.1-sol"
  provider: "openai-codex"
display:
  busy_input_mode: queue
platforms:
  telegram:
    extra:
      drop_pending_on_cold_boot: false
      channel_prompts:              # copied from the PC, under the chat's id
        "<chat id>": This chat is only for meetup Notes. ...
stt:
  provider: local
  language: en
  local:
    model: small
    device: cpu                     # the VPS has no graphics card
    compute_type: int8
    initial_prompt: "Pydantic AI, LangGraph, CrewAI, MCP, RAG, Fine-tuning."   # refreshed by hand when it matters
skills:
  external_dirs:
    - /opt/meetup-skills
```

Hermes's `.env` on the VPS:

```
TELEGRAM_ALLOWED_USERS=...                         # you paste it (6a.5)
MEETUP_DATA=/home/hermes/meetup-data
TELEGRAM_BOT_TOKEN=...                             # you paste it (6a.6)
```

After every change to `skill/`, deploy it from the PC this way. `chmod -R go-w` means nobody but the owner may write. The second command checks that Hermes has no copy of its own, under any folder name:

```powershell
ssh meetup-vps "cd ~/ai_hermes_personal && git pull --ff-only && rsync -a --delete --exclude __pycache__ skill/ /opt/meetup-skills/meetup/ && chmod -R go-w /opt/meetup-skills && diff -r -x __pycache__ skill /opt/meetup-skills/meetup && echo deployed"
ssh meetup-hermes "! grep -rlsx 'name: meetup' ~/.hermes/skills && ! find ~/.hermes/skills -type d -name meetup | grep -q . && echo no local copy"
```

The clone follows this phase's branch until it is merged, then `main`.

The process check on the PC (6a.6). The Windows gateway runs as `python.exe` (or `pythonw.exe`), not as a program called `hermes`, so it is found by its command line:

```powershell
Get-CimInstance Win32_Process -Filter "Name LIKE 'python%'" | Where-Object CommandLine -like '*hermes_cli*gateway*' | Select-Object ProcessId, Name
```

**Checkpoint 6a**
- [x] The tests pass on the PC and on the VPS (`python3 -m unittest discover -s tests` in the clone).
- [x] Only the VPS answers: the PC's task `Hermes_Gateway` is gone, the process check finds no gateway on the PC, and the PC's Hermes `.env` has no bot token.
- [x] Hermes's user cannot change the skill: as `hermes`, writing or renaming a file in `/opt/meetup-skills/meetup` is refused. After the Telegram tests, the second deploy command still prints `no local copy`.
- [x] The `python` that Hermes's terminal finds can import `faster_whisper`. Claude checks it with the folder list (`PATH`) of the running gateway.
- [x] Criteria 9 to 12 hold in Telegram on the VPS. For voice, the gateway log shows how long `small` takes for a short message, and `free -h` shows the memory left while it runs. If it is too slow or keeps mishearing, fall back to `base` and note it here.
- [x] The time a Note was saved, as its Day's Timeline shows it, matches your phone's clock.
- [x] `sudo ss -tulpn` shows only SSH listening on public addresses.
- [x] After `sudo reboot`, the bot comes back by itself, and a new Note is saved.
- [x] You confirm before Phase 6b starts.

Between 6a and 6b, the VPS rewrites the Graph View file after every Note, but nothing publishes it yet. To look at it, Claude copies it to the PC and opens it:

```powershell
scp meetup-hermes:meetup-data/graph.html "$env:TEMP\graph.html"; Start-Process "$env:TEMP\graph.html"
```

### Phase 6b: `link`

| Task | Who | Work |
|---|---|---|
| 6b.1 | Claude | `meetup.py`: two commands. `new-link` gives the published page a new random name in `$MEETUP_DATA/site/`. The first time, it also makes the folder and the empty `index.html`. It returns the link, built from `$MEETUP_SITE_URL` (like `https://vps.example.ts.net`, no slash at the end). `link` returns the current link, or the error `No graph link yet. Say "new graph link" to make one.` `link` joins the commands that only read, so it never rewrites the page. Every page write goes to a temporary file in the data folder first (not served, same disk) and is then swapped in with `os.replace`, so a visitor never gets half a page and never sees the temporary file. One test: new link, save, page updated, new link again, old name gone, and the folder holds only the two files |
| 6b.2 | Claude | `graph_template.html`: `<meta name="robots" content="noindex">` (search engines skip the page) and `<meta name="referrer" content="no-referrer">` (other sites the page loads from are not told its address) |
| 6b.3 | Claude | `SKILL.md` 0.7.0: add "graph link" and "new graph link" with the spec's replies, and add both requests to the `description:` line, which Hermes reads to decide when to use the skill |
| 6b.4 | Claude, you type sudo and sign in | Tailscale: install with the official script, then `sudo tailscale up --hostname=<a neutral name>`. You open the login link it prints, and create a Tailscale account if you have none. The name must be neutral, because turning on HTTPS publishes it in public certificate logs (public lists of every HTTPS address that gets a certificate); only the page's name stays secret. Claude adds `MEETUP_SITE_URL` to Hermes's `.env`, makes the first link with the command below, and checks that `site/` holds `index.html` and one page. Then `sudo tailscale funnel --bg /home/hermes/meetup-data/site`. The first time, you approve Funnel and HTTPS in the browser |

In 6b.4, `MEETUP_SITE_URL=https://<name>.<tailnet>.ts.net` goes into Hermes's `.env`, and `hermes gateway restart` makes Hermes read it.

The first link (6b.4), as `hermes`. Only Hermes itself reads `.env`, so a command run by hand gets the same two values in front:

```bash
MEETUP_DATA=/home/hermes/meetup-data MEETUP_SITE_URL=https://<name>.<tailnet>.ts.net python3 /opt/meetup-skills/meetup/scripts/meetup.py new-link
```

**Progress on 22 Dec 2026:** 6b.1 to 6b.4 are done, and the Graph View is public at its secret link. Checkpoint 6b is open only where a box below is empty.
- The secret name is 32 random hex characters, because `_` and `-` can break a link in a chat message.
- `new-link` and every page write take the database's write lock, so a Note saved while the link changes cannot bring the old link back. 80 saves and link changes in parallel left one page with every Note.
- Tailscale runs with `--accept-dns=false`, so the VPS keeps its own DNS settings.
- From the PC over the public internet: the link answered 200, the bare address was empty, and `/meetup.db`, `/graph.html` and `/../meetup.db` answered 404. After "new graph link", the old link answered 404.
- Added on request: the page starts dark on every device, and the button switches to light.
- To take the page offline: `sudo tailscale funnel reset`.

**Checkpoint 6b**
- [x] The tests pass on the PC and on the VPS, including the new test for `new-link`.
- [x] Criterion 14, on your phone with Wi-Fi off and the Tailscale app off, so the page comes through the public internet. Claude also checks from the PC, which is not in the Tailscale network, with `curl.exe` (the real curl, not PowerShell's `curl` alias): the link answers 200, the bare address gives the empty page, and `/meetup.db`, `/graph.html` and `/../meetup.db` answer 404. The last is sent with `--path-as-is`, because curl would otherwise drop the `/../` itself.
- [x] Criterion 15 holds in Telegram and the browser.
- [x] `sudo ss -tulpn` shows only SSH and Tailscale listening on public addresses.
- [ ] After `sudo reboot`, the link comes back by itself. Skipped on 22 Dec 2026, so not tested. Tailscale's service is set to start at boot, and Hermes came back by itself in Checkpoint 6a. After the next reboot, open the link once.
- [ ] You confirm the move is done.

## Not in this plan

- Scoring, reports and named meetups. The spec parks them.
- Backups (Phase 6, Decision 3), a firewall and SSH hardening. Only SSH needs an open port: Telegram polling and Tailscale make outgoing connections, and the page reaches the internet through Tailscale's servers. Checkpoints 6a and 6b check what listens.

## Verification

Automated, before every commit:

```powershell
python -m unittest discover -s tests
```

By hand: the boxes under each checkpoint above.
