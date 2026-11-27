# Okredo plugins for Claude and Codex

Two small plugins that connect Claude Code and OpenAI Codex to the Okredo MCP server at
`https://okredo.com/mcp`, so Okredo users can ask about companies in chat. The server requires signing in with an
Okredo account: the app opens the Okredo sign-in in the browser when the server is first used, and every request
after that carries the user's token. It returns free data only. Each plugin holds only the server's address and a
skill.

This repository is what users install the plugins from. Nothing here is built or deployed: Claude Code and
Codex clone it and read the files directly. The server itself is run by Okredo and isn't part of this
repository.

```
.claude-plugin/marketplace.json      Claude marketplace, lists claude/okredo
.agents/plugins/marketplace.json     Codex marketplace, lists codex/okredo
claude/okredo/                       Claude plugin: manifest (MCP server address) and a skill
codex/okredo/                        Codex plugin: manifest, .mcp.json and the same skill
```

The two plugins are separate folders because each tool has its own manifest format.

## Install — Claude Code

```
/plugin marketplace add Okredo-UAB/OkredoMcp
/plugin install okredo@okredo
```

Without the plugin:

```
claude mcp add --transport http okredo https://okredo.com/mcp
```

Then sign in: run `/mcp`, choose `okredo` and **Authenticate**; the browser opens the Okredo sign-in.

## Install — Codex

```
codex plugin marketplace add Okredo-UAB/OkredoMcp
codex plugin add okredo@okredo
```

Start a new Codex session afterwards. Without the plugin:

```
codex mcp add okredo --url https://okredo.com/mcp
```

Codex asks the user to sign in to Okredo in the browser the first time it connects.

## claude.ai, Claude desktop chat, ChatGPT

No plugin needed: add the server address as a custom connector, then connect it. Claude shows **Connect**,
ChatGPT **Authenticate**; either opens the Okredo sign-in and asks the user to allow the app.

## What the user gets

Two read-only tools, both for signed-in users:

| Tool | Returns | Countries |
|---|---|---|
| `get_company_report` | One company's registry card, by its registration code: status, legal form, registration and deregistration dates, address, main activity, VAT code, status and dates, okredo.com link | lt, lv, ee, gb, pl |
| `get_company_financials` | One company's financial indicators for its last five years with statements, as its okredo.com page shows them: figures such as turnover, profit, assets and equity and ratios such as margins and liquidity, with each year's value, the change from the previous year and the currency | lt, lv, ee, gb, pl |

There is no company search yet: the user has to give the registration code. Search is planned. No scores, debts, owners, managers or contact details are returned. Requests are
limited per network address (60 a minute). The `company-lookup` skill tells the assistant how to use
the tools and what to say when asked for data they don't have.

The app receives only the user's name, surname and email from Okredo, as the Okredo consent page tells the user.

## Changing the plugins

Tool names, descriptions and country coverage come from the server, not from these files. Change a plugin only for its own things: the server address and the skill text. Bump
`version` in both `plugin.json` files with every change, or installed copies won't update. When the
server's tools or country coverage change, update both `skills/company-lookup/SKILL.md` files (they
are kept identical).
