---
name: company-lookup
description: Look up a company with Okredo (Lithuania, Latvia, Estonia, United Kingdom, Poland) by its registration code - its public registry details (status, legal form, address, main activity, registration dates, VAT details) and its financial indicators for the last five years (turnover, profit, assets, equity, margins, liquidity and more). Use when the user asks about a specific company and its code is known.
---

# Companies with Okredo

The `okredo` MCP server gives you Okredo's public registry data and financial indicators for one company at
a time. It requires the user to be signed in with their Okredo account; the app asks them to sign in when the
server is first used.

## A company's details

1. **Get the country and the registration code.** The server can't search by name yet. If the user gave
   only a name, ask for the company's registration code (for Poland, the KRS number). If the country isn't
   clear, ask which one.
2. **Get the details** with `get_company_report`: name, status, legal form, registration and
   deregistration dates, address, main activity, VAT code and status, and the okredo.com link.
3. **No company found** means the code is wrong for that country: ask the user to check the code and the
   country.

## A company's finances

Call `get_company_financials` with the same country and code when the user asks about turnover, profit,
assets, equity, margins, liquidity or how the company is doing financially.

- `years` lists the years with financial statements, at most the last five, oldest first. Empty means the
  company has filed none: say so, don't guess figures.
- Each indicator has a `name` (amounts carry their currency, e.g. "Turnover(EUR)"), a `unit` and a value per
  year: `amount`, `changePercent` (change from the previous year in %) and `currency`.
- Quote the figures as given and name the year and currency. Present several years as a short table.
- Only compare years and indicators the response contains; don't compute ratios it doesn't give.

## What is not here

No credit scores, credit limits, debts, court cases, owners, managers or contact details are returned. When
the user asks for those, say this source doesn't have them and give the company's okredo.com page
(`okredoProfileUrl`).

## Notes

- Country codes: `lt`, `lv`, `ee`, `gb` (`uk` is accepted), `pl`. For Poland the code is the KRS number.
- Pass `language` (for example `lt`) when the user writes in that language; the default is `en`. It also
  translates the indicator names.
- An error about too many requests means the free limit was reached; wait a minute before trying again.
- If the server can't be reached because the user isn't signed in (or the sign-in expired), ask them to connect
  Okredo again in the app (in Claude Code: `/mcp`, then `okredo` and Authenticate).
