# Serve the Graph View at a secret link, open to anyone who has it

On the VPS, the Graph View is a public web page at a long random address, served by Tailscale Funnel at the VPS's free `ts.net` HTTPS name. Anyone I give the link to can open it with no login, so I can share my graph with people. Nobody can find it without the link: it is not listed anywhere, and the page tells search engines not to index it. Tailscale serves one folder that holds only the page, under a long random name, and an empty start page; the data folder around it is never served. Changing the link renames the page, so Hermes needs no rights in Tailscale. Hermes tells me the link when I ask, and I keep it in my bookmarks. One request in Telegram changes the link: the old one stops working at once, and Hermes replies with the new one.

This loosens the spec's rule that Note content goes nowhere but Hermes's own model and web search: the Graph View shows every Note's full text to whoever holds the link. ADR 0002's rule that Notes never enter the public repository still holds.

## Considered Options

- **Private network (Tailscale without Funnel)**: only my own devices could open it. Safest, but I could not share it with people.
- **Login page on my own domain (Caddy with a password)**: works in any browser, but needs a domain and puts a login page on the internet, and sharing means sharing a password.
- **File in Telegram**: nothing to host, but a snapshot that is clumsy to open on a phone.

## Consequences

- Sharing cannot be taken back: whoever opened the link has seen the Notes. Changing the link stops further visits, and every bookmark must then be updated.
- Notes from conversations should not hold anything I would not show the people I share the link with.
