---
name: meetup
description: Meetup Notes. Use for every Telegram message that is a Note from a meetup (a statement or a link, not a question or a request), to save it with meetup.py. Also use when the user asks for the Notes of a Day ("notes from 12 Nov", "what did I note yesterday"), asks about their Notes or Terms, says "look up X again", or asks to run meetup.py.
version: 0.4.2
platforms: [windows]
---

# Meetup notes

The user sends short Notes from meetups. Every read and write goes through one script. It prints JSON. Run it with the terminal tool:

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" <command> ...

Wrap every value in single quotes. Inside a value, write an apostrophe as `'\''`, so `it's` becomes `'it'\''s'`. Nothing else needs escaping.

If the script stops with an error, tell the user the error text exactly. Do not work around it.

**Web lookups** use the built-in web search you already have: just search, the way you would to answer any question. It is not a function you need to find, and there is no `web.run` here. Do not look for it with `tool_search`, do not call `web_search` from `execute_code`, do not fetch pages with the terminal, and do not use `web_extract` or the browser. All of those fail here. Complete required lookups before `save`. Report `lookup failed` only after an actual unsuccessful lookup, never merely because a name is unfamiliar.

## Capture a Note

Every message is a Note unless it is a question or a request to you. Capture statements about adoption or interest as Notes; do not answer them as discussion prompts or research whether the user's claim is true. Asking for a Day's Notes, even as short as "notes from 12 Nov", is a request: follow "Show a Day's Notes" and save nothing. Save every Note; never drop one. Do steps 1 to 4 first, then save once. The only script commands for a capture are `terms` and then `save`; any needed web lookup belongs between them. Do not read the script, and after saving do not run `describe`, `terms` or anything else. Just reply.

1. **Kind and text.**
   - If the message reports that a voice message could not be transcribed or was empty, save nothing and ask the user to resend it or type the Note. Do not save the failure notice or audio path as a Note; neither contains the intended words.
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

## Look up a Term again

When the user says "look up LangGraph again", search the web for it, then run:

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" describe 'LangGraph' 'A library for building stateful agent workflows as graphs.'

Reply with exactly one line and nothing else: `LangGraph: <the description>`. If the search finds nothing, change nothing and reply exactly `No description found for LangGraph.` That line is the whole reply: no explanation of what the search found, no sources, no links.

## List the Terms

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" terms

It prints every Term with its description as a JSON list. `[]` means no Terms are saved yet. Answer with the Terms' names, or "No Terms saved yet."
