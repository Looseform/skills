# Looseform

[Looseform](https://looseform.com) is a workspace of live apps, called blocks,
that people and their agents use at the same time: docs, sheets, slides, design
canvases, photos, PDFs, calendars, boards and apps made to order.

This plugin connects your assistant to Looseform and gives it a short skill on
choosing a block and working in it.

## Things to ask

- "Draft the launch announcement in a Looseform doc so I can edit it."
- "Put our trip costs in a sheet with formulas, so I can change the nights."
- "What is left on my launch board? Move the cards you finish."

## What it contains

- One skill, `looseform`: plain text, no scripts and no hooks.
- One remote MCP server, `https://looseform.com/mcp`, run by Looseform. The
  plugin connects to nothing else and installs no code.

## What you need

A Looseform account. The first time it connects, a Looseform page opens where
you sign in, choose whether the assistant may read or also make changes, and
choose which folders it may reach. No password or key is given to the
assistant.

## What is sent

What your assistant asks of Looseform goes to `looseform.com`: the blocks it
reads, the changes it makes and the files you ask it to add. What it reads is
returned to your assistant. The
[privacy policy](https://looseform.com/privacy) says what Looseform keeps and
for how long. You can change or remove the connection at any time in
Looseform, under Settings, Connections.

## Help

[looseform.com/support](https://looseform.com/support) or
hello@looseform.com. [Terms](https://looseform.com/terms).
