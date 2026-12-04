---
name: meetup
description: Meetup notes kept by the meetup.py script. Use when the user asks about their meetup Notes or Terms, or asks to run meetup.py.
version: 0.1.0
platforms: [windows]
---

# Meetup notes

Every read and write goes through one script. It prints JSON. Run it with the terminal tool:

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" <command>

If the script stops with an error, tell the user the error text exactly. Do not work around it.

## List the Terms

    python "${HERMES_SKILL_DIR}/scripts/meetup.py" terms

It prints every Term with its description as a JSON list. `[]` means no Terms are saved yet. Answer with the Terms' names, or "No Terms saved yet."
