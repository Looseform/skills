# Looseform skills

[Looseform](https://looseform.com) is a workspace of live apps, called blocks,
that people and their agents use at the same time: docs, sheets, slides, design
canvases, photos, calendars, boards and apps made to order.

This repository has one skill. It tells an agent when Looseform is useful, how
to choose a block, and how to work in it. You need a Looseform account, which
is free to start.

## Claude Code

    claude plugin marketplace add looseform/skills
    claude plugin install looseform@looseform

This adds the skill and the connection. Start Claude Code, run `/mcp`, choose
Looseform and sign in. The page that opens lets you choose what Claude may do
and which folders it may reach.

## Grok Build

    grok plugin marketplace add looseform/skills
    grok plugin install looseform --trust

Grok asks for `--trust` because a plugin can connect to servers; this one
connects only to `https://looseform.com/mcp`. Then sign in to the Looseform
server.

## Codex

Ask Codex:

> Use $skill-installer to install the skill at
> https://github.com/looseform/skills/tree/main/plugins/looseform/skills/looseform

Then add the connection:

    codex mcp add looseform --url https://looseform.com/mcp
    codex mcp login looseform

## Apps that take connectors but not skills

Add `https://looseform.com/mcp` as a custom connector. Looseform gives the
agent its main instructions when it connects.

## Changing the skill

The skill is
[`plugins/looseform/skills/looseform/SKILL.md`](plugins/looseform/skills/looseform/SKILL.md).
Keep it short: how to use each kind of block belongs in Looseform's own `guide`
tool, which reaches every agent without an update. Raise `version` in
`plugin.json` with each change.

## Help and license

[looseform.com/support](https://looseform.com/support) or
hello@looseform.com. The files here are under the [MIT license](LICENSE). It
covers this repository only, not Looseform itself, whose name, logo and
service are covered by its [terms](https://looseform.com/terms).
