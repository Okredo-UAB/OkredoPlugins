# Okredo plugins for Claude, Codex and Gemini CLI

Small plugins that connect Claude Code, OpenAI Codex and Gemini CLI to the Okredo MCP server at
`https://okredo.com/mcp`, so Okredo users can ask about companies in chat. The server requires signing in with an
Okredo account: the app opens the Okredo sign-in in the browser when the server is first used, and every request
after that carries the user's token. It returns free data only. Each plugin holds only the server's address and a
skill.

This repository is what users install the plugins from. Nothing here is built or deployed: Claude Code, Codex and
Gemini CLI clone it and read the files directly. The server itself is run by Okredo and isn't part of this
repository.

```
.claude-plugin/marketplace.json      Claude marketplace, lists claude/okredo
.agents/plugins/marketplace.json     Codex marketplace, lists codex/okredo
claude/okredo/                       Claude plugin: manifest (MCP server address) and a skill
codex/okredo/                        Codex plugin: manifest, .mcp.json and the same skill
gemini-extension.json, GEMINI.md     Gemini CLI extension: manifest and the skill's text as context
```

Each tool has its own manifest format, so each gets its own files. Gemini CLI reads its extension from the
repository root.

## Install — Claude Code

```
/plugin marketplace add Okredo-UAB/OkredoPlugins
/plugin install okredo@okredo
```

Without the plugin:

```
claude mcp add --transport http okredo https://okredo.com/mcp
```

Then sign in: run `/mcp`, choose `okredo` and **Authenticate**; the browser opens the Okredo sign-in.

## Install — Codex

```
codex plugin marketplace add Okredo-UAB/OkredoPlugins
codex plugin add okredo@okredo
```

Start a new Codex session afterwards. Without the plugin:

```
codex mcp add okredo --url https://okredo.com/mcp
```

Codex asks the user to sign in to Okredo in the browser the first time it connects.

## Install — Gemini CLI

```
gemini extensions install https://github.com/Okredo-UAB/OkredoPlugins
```

Restart Gemini CLI, then sign in: `/mcp auth okredo` opens the Okredo sign-in in the browser. The extension uses
Okredo's registered Gemini CLI client (`okredo-mcp-gemini-cli`), so no client details need to be entered.

## claude.ai, Claude desktop chat, ChatGPT

No plugin needed: add the server address as a custom connector, then connect it. Claude shows **Connect**,
ChatGPT **Authenticate**; either opens the Okredo sign-in and asks the user to allow the app.

## What the user gets

Two read-only tools, both for signed-in users:

| Tool | Returns | Countries |
|---|---|---|
| `search_companies` | Up to 50 companies matching a name in one country, as the okredo.com search box finds them, with their registration codes | lt, lv, ee, gb, pl (one, required) |
| `get_company_info` | One company's registry card and financial indicators, by its registration code, with a link to its okredo.com page | lt, lv, ee, gb, pl |

`get_company_info` returns two sections:

| Section | What |
|---|---|
| registry | Status, legal form, registration and deregistration dates, address, main activity, VAT code, status and dates |
| financials | Indicators such as turnover, profit, assets, equity, margins and liquidity for the last five years with statements, with each year's value, change and currency |

No employees, debts, filings, scores, credit limits, owners, managers or contact details are returned. Requests are limited per
network address (60 a minute). The `company-lookup` skill tells the assistant how to use
the tools and what to say when asked for data they don't have.

The app receives only the user's name, surname and email from Okredo, as the Okredo consent page tells the user.

## Changing the plugins

Tool names, descriptions and country coverage come from the server, not from these files. Change a plugin only for
its own things: the server address and the skill text. Bump `version` in both `plugin.json` files and in
`gemini-extension.json` with every change, or installed copies won't update. When the server's tools or country
coverage change, update both `skills/company-lookup/SKILL.md` files (kept identical) and `GEMINI.md` (the same text
without the skill's front matter).
