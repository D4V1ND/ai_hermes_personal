---
name: meetup
description: Meetup Notes. Use for every Telegram message that is a Note from a meetup (a statement or a link, not a question or a request), to save it with meetup.py. Also use when the user asks for the Notes of a Day ("notes from 12 Nov", "what did I note yesterday"), corrects or changes a Note or Term ("that's LangGraph", "sorry, it's CrewAI", "rename X to Y", "X and Y are the same", "delete that Note"), asks about their Notes or Terms, says "look up X again", asks for the link to the graph ("graph link", "new graph link"), or asks to run meetup.py.
version: 0.7.0
---

# Meetup notes

The user sends short Notes from meetups. Every read and write goes through one script. It prints JSON. Run it with the terminal tool:

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" <command> ...

Wrap every value in single quotes. Inside a value, write an apostrophe as `'\''`, so `it's` becomes `'it'\''s'`. Nothing else needs escaping.

If the script stops with an error, tell the user the error text exactly. Do not work around it.

**Web lookups** use the built-in web search you already have: just search, the way you would to answer any question. It is not a function you need to find, and there is no `web.run` here. Do not look for it with `tool_search`, do not call `web_search` from `execute_code`, do not fetch pages with the terminal, and do not use `web_extract` or the browser. All of those fail here. Complete required lookups before `save`. Report `lookup failed` only after an actual unsuccessful lookup, never merely because a name is unfamiliar.

## Capture a Note

Every message is a Note unless it is a question or a request to you. Capture statements about adoption or interest as Notes; do not answer them as discussion prompts or research whether the user's claim is true. Asking for a Day's Notes, even as short as "notes from 12 Nov", is a request: follow "Show a Day's Notes" and save nothing. A correction or change, even as short as "that's LangGraph" or "sorry, it's CrewAI", is a request too, and so are "rename X to Y", "X and Y are the same" (when they are two names of one Term) and "delete that Note": follow "Edit by chat" and save nothing. "graph link" and "new graph link" are requests as well: follow "Share the graph" and save nothing. Save every Note; never drop one. Do steps 1 to 4 first, then save once. The only script commands for a capture are `terms` and then `save`; any needed web lookup belongs between them. Do not read the script, and after saving do not run `describe`, `terms` or anything else. Just reply.

1. **Kind and text.**
   - If the message reports that a voice message could not be transcribed or was empty, save nothing and ask the user to resend it or type the Note. Do not save the failure notice or audio path as a Note; neither contains the intended words.
   - `voice`: Hermes hands over a transcribed voice message as the transcript in one pair of double quotes and nothing else, like `"Pydantic AI makes typed agents easy."`. Save the words inside the quotes, without the quotes, exactly as transcribed: a misheard word stays, and the user can correct it.
   - `link`: the message is only a URL. Save the URL exactly as sent, including its original capitalization.
   - `text`: anything else. Save the message exactly as sent, including typos; normalization applies to Term names, not Note text.
2. **Existing Terms.** Run `python "${HERMES_SKILL_DIR}/scripts/meetup.py" terms`.
3. **Find the Terms.** A Term is a technical name or idea worth remembering: a product, library, model, method or standard, such as LangGraph, MCP or RAG. Not people, not everyday words. For a link, read the page with your web search and take at most three Terms from its main subject.
   - Reuse an existing Term when the meaning is the same, however it is written: "Lang Graph" is LangGraph, "Model Context Protocol" is MCP. Pass the existing name exactly as `terms` lists it.
   - Make a new Term only when nothing fits. Use its usual written name.
   - A Note with no Term is fine. It is still saved.
4. **Describe new Terms.** For each new Term, write one sentence saying what it is. When you are not sure what it is, search the web first. Check that results identify the named technical subject, not a similarly named or unrelated entity; name similarity alone does not support a description. If no matching description is established, preserve the unfamiliar Term's spelling and leave the description out; never guess or silently substitute another product. A failed lookup never stops the save.
5. **Save** with one `--term` per Term and one `--describe` per new Term that has a description. Do not pass `--at`.

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" save --kind text --text 'Speaker said LangGraph is like MCP for workflows' --term 'LangGraph' --term 'MCP' --describe 'MCP' 'An open standard for connecting AI models to tools and data.'

6. **Reply with one line** built from the `terms` in the save output, and nothing else. One part per Term, joined with `. `:
   - `new` with a description: `MCP, new Term`
   - `new` without a description: `MCP, new Term, lookup failed`
   - not `new`: `MCP already existed`. When `other_days` is not empty, add them: `MCP already existed, also on 12 Nov` (several days: `also on 12 Nov and 3 Dec`)

   Start with `Saved.` only when a Term is new or no Term was found. When every Term already existed, leave `Saved.` out. Examples:

   > MCP already existed.
   > LangGraph already existed, also on 12 Nov.
   > Saved. LangGraph, new Term. MCP already existed.
   > Saved. MCP, new Term, lookup failed.
   > Saved. No Term found.

## Show a Day's Notes

When the user asks for the Notes of a Day ("notes from 12 Nov", "what did I note yesterday", "today's notes"), answer with that Day's Timeline. This runs only `day`, at most twice: change nothing.

1. **Find the date.** A Day runs from 04:00 to 04:00, so after midnight "today" still means the evening before. Always first run `day` with no date. The `day` field of this first output is the current Day, used for every date below:

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" day

   - "today" or "tonight": this output is the answer. Skip step 2.
   - "yesterday", "last Tuesday" and the like: count back from the current Day. Take weekdays from the current Day's date, not from the clock: before 04:00 the clock is already on the next weekday.
   - A date without a year ("12 Nov"): the latest such date that is not after the current Day.
   - A date with a year: that date.
2. **Read the Day.** Run `day` with the date written as YYYY-MM-DD:

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" day 2026-11-12

3. **Reply** with the Timeline and nothing else: no intro, no summary, no sources.
   - When `notes` is empty, reply only `No Notes on <date>.`, with the date written as below: `No Notes on 12 Nov.`, `No Notes on 20 Dec 2025.`
   - Otherwise: the date in bold on the first line. Then, for each Note in the order given, a line with its `time` and `text`, followed by one line per Term of that Note, and one blank line between Notes:
     - `→ <name>: <description>. Also on <other_days>.` Start the description with a small letter unless its first word is a name. It must end with exactly one full stop: add one only if it has none.
     - When `other_days` is empty, write `Only on this Day so far.` in place of `Also on …`.
     - When `description` is null, write `no description yet` as the description.
     - A Note without Terms is just its time and text.
   - Write every date as day and short month: `12 Nov`. Several dates: `12 Nov and 3 Dec`, or `12 Nov, 3 Dec and 9 Dec`. Add the year only when it differs from the year of the current Day (from the first, no-date run, not the Day being shown): `20 Dec 2025`.

   Example:

   > **12 Nov**
   > 18:42 LangGraph
   > → LangGraph: a library for building AI agents as step-by-step graphs. Also on 3 Dec.
   >
   > 19:05 MCP for tool calling
   > → MCP: a standard way for AI models to call outside tools. Only on this Day so far.

## Edit by chat

Edits apply straight away, with no confirmation. Each one runs only the commands given for it, and the reply is one line and nothing else.

| The user says | Do |
|---|---|
| "that's LangGraph", "sorry, it's CrewAI" | Correct a Note |
| "rename Land Graph to LangGraph" | Rename a Term |
| "MCP and Model Context Protocol are the same" | Merge two Terms |
| "delete that Note" | Delete a Note |

**Which Note.** "That" means the Note the user replied to in Telegram, or else their most recent Note. Run `recent` and take the Note's `id` from its list. When the user replied to a message, pick the Note whose text is that message, or the Note your replied-to answer was about. Otherwise pick the newest Note the request fits: the first in the list, unless it has nothing a correction could fix, then the next one that does (for "sorry, it's CrewAI", the newest Note with a misspelling of CrewAI).

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" recent

If no Note in the list fits, run `recent --n 50` once. If still none fits, ask which Note was meant and change nothing.

A reply to a voice message comes with the replied-to audio file instead of its text. Transcribe that file with the speech model Hermes already has, then pick the Note whose text matches, allowing for a word or two heard differently. Do not look for other tools or download other models:

    python -c 'from faster_whisper import WhisperModel; s, _ = WhisperModel("small", device="cpu", compute_type="int8").transcribe(r"<the audio path>"); print(" ".join(x.text.strip() for x in s))'

**Names and dates.** Lists are joined like `LangGraph and MCP` or `LangGraph, MCP and RAG`. Dates are written as in "Show a Day's Notes": `12 Nov`, with the year only when it is not this year.

### Correct a Note

1. Run `recent` and find the Note.
2. Write the corrected text: the Note's text with only the wrong words replaced by the right ones. Keep everything else exactly as it was.
3. Work out the Terms, starting from the Note's `terms` in the `recent` output. Keep the Terms the correction does not touch. Drop the junk Terms made from the wrong words (those that do not name the right thing), and never pass them again, even though `terms` still lists them. A Term that already names the right thing stays. Add the Terms of the right words: run `terms` and reuse an existing one when it means the same, otherwise make a new one and describe it as in "Capture a Note" step 4. The Note is linked to exactly the Terms you pass.
4. Run `correct` with the Note's `id`, one `--term` per Term and one `--describe` per new Term that has a description:

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" correct 42 --text 'Haystack works well for search pipelines' --term 'Haystack' --describe 'Haystack' 'An open-source Python framework for building search pipelines with language models.'

5. Reply `Changed. "<old words>" → "<new words>". Now linked to <Terms>.`
   - The quoted words are only those that changed between `old_text` and `new_text`, as whole words. When most of the text changed, quote both texts in full.
   - `<Terms>` are the `terms` of the output, in that order. Add `(new Term)` to a new one, `(new Term, lookup failed)` to a new one whose `description` is null, and `(also on 12 Nov)` to one whose `other_days` is not empty. With no Terms, write `Now linked to no Term.`
   - When `removed_terms` is not empty, add `Removed <names>.`

   > Changed. "Land Graph" → "LangGraph". Now linked to LangGraph (also on 12 Nov). Removed Land Graph.

### Rename a Term

1. Run `terms` and find the Term the user means. Pass its name exactly as listed.
2. When the new name is not yet a Term, search the web for it and write a fresh one-sentence description, as in capture step 4. When it already is a Term, skip the search: the two become one and the existing Term keeps its description.
3. Run `rename` with `--description`. The script replaces the description with exactly what it is given, so whenever you have no fresh description (the lookup failed or was skipped), pass the Term's current description from `terms`. Leave `--description` out only when the Term has none:

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" rename 'Land Graph' 'LangGraph' --description 'A library for building stateful agent workflows as graphs.'

4. Reply with the output's `dropped` and `kept` names: `Renamed. "<dropped>" → "<kept>".`, or `Merged. "<dropped>" → "<kept>".` when the output says `"merged": true`. Add `Lookup failed.` when the lookup failed.

### Merge two Terms

Merge only when both names are existing Terms and are spellings or abbreviations of the same thing. A claim that two different things are alike ("Ollama and llama.cpp are basically the same") is a Note: capture it. When the two names mean the same thing but only one of them is a Term, change nothing and reply `MCP is already the only Term for both.` with that Term's name.

1. Run `terms` and find both Terms. Pass their names exactly as listed.
2. Run `merge`. The script keeps the Term that existed first, whatever the order of the names; add `--keep 'NAME'` only when the user said which name to keep:

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" merge 'MCP' 'Model Context Protocol'

3. Reply with the output's `dropped` and `kept` names: `Merged. "<dropped>" → "<kept>".`

### Delete a Note

1. Run `recent` and find the Note.
2. Run `delete` with its `id`:

       python "${HERMES_SKILL_DIR}/scripts/meetup.py" delete 42

3. Reply `Deleted. "<text>".` When `removed_terms` is not empty, add `Removed <names>.`

## Look up a Term again

When the user says "look up LangGraph again", search the web for it, then run:

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" describe 'LangGraph' 'A library for building stateful agent workflows as graphs.'

Reply with exactly one line and nothing else: `LangGraph: <the description>`. If the search finds nothing, change nothing and reply exactly `No description found for LangGraph.` That line is the whole reply: no explanation of what the search found, no sources, no links.

## Share the graph

The Graph View is a web page at a secret link. Anyone who has the link can open it.

- "graph link", or any question for the current link: run `link`. It changes nothing.

      python "${HERMES_SKILL_DIR}/scripts/meetup.py" link

  Reply `Graph link: <link>`
- "new graph link", or a clear request to change or replace the link: run `new-link` once. The old link stops working at once, so never run it for anything else.

      python "${HERMES_SKILL_DIR}/scripts/meetup.py" new-link

  Reply `New link: <link>. The old link no longer works.` When the output says `"replaced": false`, there was no old link: reply only `New link: <link>`

Copy the link exactly as printed. When the output is an `error`, reply with its text exactly.

## List the Terms

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" terms

It prints every Term with its description as a JSON list. `[]` means no Terms are saved yet. Answer with the Terms' names, or "No Terms saved yet."
