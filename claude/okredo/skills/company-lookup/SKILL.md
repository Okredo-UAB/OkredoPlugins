---
name: company-lookup
description: Look up a company with Okredo (Lithuania, Latvia, Estonia, United Kingdom, Poland) by name or registration code - its public registry details (status, legal form, address, main activity, registration dates, VAT details) and its financial indicators for the last five years (turnover, profit, assets, equity, margins, liquidity and more). Use when the user asks about a specific company or wants to compare companies.
---

# Companies with Okredo

The `okredo` MCP server gives you a company's public registry details and financial indicators from Okredo, one company
per call. It requires the user to be signed in with their Okredo account; the app asks them to sign in when the server
is first used.

## Two tools

1. **`search_companies`** finds a company by name in one country: up to 50 matches with country, registration code, name, VAT code and
   registration dates. The country is required: if the user hasn't said it, ask them. If several
   could be meant, ask the user which one (name, country, registration date help). No match: ask the user to check the
   name, or for the registration code.
2. **`get_company_info`** returns one company by its country and registration code (for Poland, the KRS number), in two
   sections, `registry` and `financials`, with `okredoProfileUrl`. Call it once per company and answer from the section
   the user asks about. "Company not found" means the code is wrong for that country.

To compare companies, call `get_company_info` for each of them (several calls at once are fine) and compare them side by
side, for the years and indicators all of them have. If one company can't be read, say so and compare the rest.

**Always link the source.** Whenever your answer uses a company's data, link its okredo.com page (`okredoProfileUrl`)
with the company's name, once per company, for example `Source: [UAB "Okredo" on Okredo](https://okredo.com/…)`. In a
comparison, link each company. Use the link exactly as returned; never build or guess one.

## Reading the answers

- **Registry:** status, legal form, registration and deregistration dates, address, main activity, VAT code, status and
  dates. A field the country's register doesn't have is empty.
- **Financials:** `years` lists the years with financial statements, at most the last five, oldest first. Empty
  means the company has filed none: say so, don't guess figures. Each indicator has a `name` (amounts carry their
  currency, e.g. "Turnover(EUR)"), a `unit` and per year an `amount`, `changePercent` and `currency`. Quote the
  figures as given with the year and currency; present several years as a short table. Only compare what the
  response contains; don't compute ratios it doesn't give.
- `unavailableSections` names a section that couldn't be read this time: say so and suggest trying again later.

## What is not here

No employees, debts, filings, credit scores, credit limits, court cases, owners, managers or contact details are
returned. When the user asks for those, say this source doesn't have them and give the company's okredo.com page
(`okredoProfileUrl`).

## Notes

- Country codes: `lt`, `lv`, `ee`, `gb` (`uk` is accepted), `pl`. For Poland the code is the KRS number.
- Pass `language` (for example `lt`) when the user writes in that language; the default is `en`. It also
  translates names such as status, legal form, activity and indicators.
- An error about too many requests means the free limit was reached; wait a minute before trying again.
- If the server can't be reached because the user isn't signed in (or the sign-in expired), ask them to connect
  Okredo again in the app (in Claude Code: `/mcp`, then `okredo` and Authenticate).
