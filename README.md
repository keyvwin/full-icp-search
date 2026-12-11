# Full ICP Search for Cursor, Claude Code and Grok Bot

<img src="assets/logo.png" width="64" height="64" alt="Full ICP Search logo">

Find and size your ideal customer profile from 1B+ professional profiles and 115M
companies, then pull B2B leads with live emails, verified mobile numbers, decision makers
by company domain, company lists with funding and hiring signals. Your agent counts a
segment for free first, then pays per row found through your Apify account.

| Tool | What it does |
|---|---|
| `people-database-search` | people by title, seniority, employer, size, industry, past employer, tenure; free counts and market breakdowns |
| `b2b-leads-finder` | people with a live email on every row; paste an Apollo search URL if you have one |
| `company-database-search` | 115M companies by country, industry, HQ, founding year, headcount, last funding round |
| `domain-to-decision-makers` | founders, C-level, VPs and directors at any domain, with the email that reaches them |
| `work-email-finder` | a work address from a name and a domain, with deliverability evidence |
| `linkedin-email-finder` | the email on record for a list of profile URLs |
| `linkedin-to-phone` | verified mobile numbers for a list of profile URLs (mostly US) |
| `linkedin-job-search-api` | 50M+ job postings as hiring signals; free preview with breakdowns |
| `full-icp-search` | one run for the whole profile: the companies that fit, decision makers in each with an email that reaches them, open jobs; free preview first |

Eight skills teach the agent the method: size first, cap the spend, keep lists clean,
report what was skipped. See [skills/](skills/).

Pricing is per row delivered, printed in each tool's description (per 1,000 on the Free
Apify plan: people rows $2, leads with an email $3, companies $2, decision makers $3.20
plus $4.80 for each one delivered with an email). Paid plans pay less. `full-icp-search` bills per row type, per 1,000 (Free / Starter / Scale /
Business and up): company $2 / $2 / $1.75 / $1.50, lead with an email $3 / $2.50 / $2 / $1.50,
person without an email $1 / $1 / $0.90 / $0.80, job $1.60 / $1.60 / $1.40 / $1.20, mobile
number $5 / $4 / $3.50 / $3 (off unless asked); social links on lead rows are free. It takes
`departments` as well as the seniority levels it already had. Nothing is charged per search; counts and previews are free. On the Free Apify
plan each Actor gives an account 500 rows a month and up to 100 rows per run; the
people and leads searches return up to 25 rows per run when an agent starts them.
Any paid Apify plan lifts these limits.

<!-- recipes:start -->
## Commands and ready-made tasks

Type `/` in Cursor or Claude Code (Claude Code shows them with the plugin prefix, such as
`/full-icp-search:b2b-count`). Each command runs the free count or preview first, says the
most the run can cost, waits for your yes and then runs with a spend cap.

| Command | What it does |
|---|---|
| `/b2b-count` | Count a B2B segment for free before buying a single row. |
| `/leads` | Build a B2B lead list where every row has a live email, from your ideal customer profile (titles, seniority, country, company size, industry, domains) or a pasted Apollo search URL. |
| `/call-list` | Build a cold calling list with verified mobile numbers. |
| `/decision-makers` | Find the decision makers at a list of companies by website domain, ranked per company (founder and CEO first, or the leaders of one function such as marketing, engineering or sales), with an email that reaches them today where one is on record. |
| `/hiring-now` | Find the companies hiring for a role right now, in a country or city, or the employers whose job postings mention a technology. |
| `/new-hires` | Find new senior hires at your target accounts by company domain, with the start month, new title and the company and title they came from: a job change signal for outbound. |
| `/crm-bounce-check` | Find the CRM contacts whose email will bounce because they changed jobs. |
| `/hiring-to-calls` | Chain from a hiring signal to a call list. |
| `/weekly-topup` | Add new leads to a list every week without repeats. |
| `/champion-moves` | Find your champions who moved. |
| `/qualify-signup` | Qualify inbound sign-ups by email, Gmail included. |

The `ready-made-tasks` skill holds 31 tested inputs, each a public Apify task page:


Generated from [recipes/tasks.json](https://github.com/keyvwin/b2bsearch-plugin/blob/main/recipes/tasks.json).
<!-- recipes:end -->

## Install

### Grok Bot

- **Prospecting Desk template.** A ready bot on the official Apify plugin: free market
  sizing, lead lists, decision makers, hiring signals, weekly routines. Paste
  [grok-bot/prospecting-desk.txt](grok-bot/prospecting-desk.txt) as the first message to a
  new bot, then add the Apify plugin (**Settings → Plugins → Apify → Add**).
- **Custom MCP server.** Ask your bot to add it; the exact prompt is in
  [docs/grok-bot.md](docs/grok-bot.md).

### Cursor

One click, the MCP server only:

[![Add Full ICP Search to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=full-icp-search&config=eyJ1cmwiOiJodHRwczovL21jcC5hcGlmeS5jb20vP3Rvb2xzPWNhbGwtYWN0b3IsZmV0Y2gtYWN0b3ItZGV0YWlscyxiMmJzZWFyY2gvcGVvcGxlLWRhdGFiYXNlLXNlYXJjaCxiMmJzZWFyY2gvYjJiLWxlYWRzLWZpbmRlcixiMmJzZWFyY2gvY29tcGFueS1kYXRhYmFzZS1zZWFyY2gsYjJic2VhcmNoL2RvbWFpbi10by1kZWNpc2lvbi1tYWtlcnMsYjJic2VhcmNoL3dvcmstZW1haWwtZmluZGVyLGIyYnNlYXJjaC9saW5rZWRpbi1qb2Itc2VhcmNoLWFwaSxiMmJzZWFyY2gvbGlua2VkaW4tZW1haWwtZmluZGVyLGIyYnNlYXJjaC9saW5rZWRpbi10by1waG9uZSxiMmJzZWFyY2gvZnVsbC1pY3Atc2VhcmNoJmNsaWVudD1mdWxsLWljcC1zZWFyY2gifQ==)

With the skills: import this repository as a team marketplace
(**Dashboard → Plugins & MCPs → Add Marketplace → Import from Repo**), or copy the
folder to `~/.cursor/plugins/local/full-icp-search` and reload the window. Connect the
`full-icp-search` MCP server when Cursor asks; the browser opens the Apify sign-in.

### Claude Code

```bash
claude plugin marketplace add keyvwin/full-icp-search
claude plugin install full-icp-search@full-icp-search
```

Run `/mcp` to sign in to the `full-icp-search` server.

### Any other MCP client

The server is Apify's hosted MCP with these tools pre-selected:

```
https://mcp.apify.com/?tools=call-actor,fetch-actor-details,b2bsearch/people-database-search,b2bsearch/b2b-leads-finder,b2bsearch/company-database-search,b2bsearch/domain-to-decision-makers,b2bsearch/work-email-finder,b2bsearch/linkedin-job-search-api,b2bsearch/linkedin-email-finder,b2bsearch/linkedin-to-phone,b2bsearch/full-icp-search
```

Streamable HTTP, OAuth 2.1 with dynamic client registration; an `Authorization:
Bearer <apify token>` header works where OAuth is not available.

## Try it

- "How many heads of sales work at Dutch companies with 50 to 500 employees?" (free)
- "Pull 50 of them with emails."
- "Who runs marketing at linear.app, vercel.com and supabase.com?"
- "Which US companies are hiring SDRs this month, and who is their VP of Sales?"
- "Here are 40 profile URLs from our event list. Get their work emails and, for the US ones, mobile numbers."
- "Who is behind sales@ and jane@ on this signup list, and where do they work?"

## Testing

Locally: point any MCP client at the server URL above, sign in, call
`b2bsearch--people-database-search` with `mode: "count"` and a title; a count comes back
in under ten seconds and costs nothing.

In-app: install the plugin, connect the MCP server, ask one of the prompts above.

## Data and rules

The data is a licensed professional-profile and company database; every row carries
the date its record was last refreshed. The plugin is for B2B research and
outbound. It is not for recruiting, consumer lists or looking up private individuals,
and the skills say so to the agent.

Apify terms and privacy apply to the account you connect:
[General terms](https://docs.apify.com/legal/general-terms-and-conditions) ·
[Privacy policy](https://docs.apify.com/legal/privacy-policy).

## Data sources, legal basis and removal

**Sources.** Rows come from a licensed company and professional-profile database built from public professional profiles, public company pages, company websites, public job posts and public funding announcements. Email addresses are built from the company's own email format and our address records, and work emails can be checked against the company's mail server; phone numbers come from our address records

**Legal basis.** Business contact data is processed on the basis of legitimate interests (GDPR and UK GDPR Article 6(1)(f)) for business-to-business contact about a person's role. You need your own lawful basis for what you do with the results, and you must honour every opt-out you receive

**Removal.** To have a person's data removed, open an issue on any [b2bsearch Actor](https://apify.com/b2bsearch) with only the profile link or the work email, or write to support@sputnik.io. The record is removed from every b2bsearch listing

## Layout

```
plugin.json                 Agent Plugins 1.0.0 manifest
.cursor-plugin/plugin.json  Cursor plugin manifest
.claude-plugin/             Claude Code manifest and marketplace
mcp.json / .mcp.json        the hosted MCP server
skills/*/SKILL.md           eight skills (ready-made-tasks is generated)
commands/*.md               slash commands (generated from b2bsearch/b2bsearch-plugin)
docs/grok-bot.md            connect today, without the listing
grok-bot/prospecting-desk.txt  setup message for the Prospecting Desk bot
```

MIT licence. Issues and requests: the GitHub issue tracker of this repository.

## More b2bsearch plugins

Same data and the same Apify account, split by job:

- [Contact Finder](https://github.com/keyvwin/contact-finder): emails and phone numbers for people you already have, reverse email lookup, bulk enrichment
- [B2B Leads Finder](https://github.com/keyvwin/b2b-leads-finder): lead lists with emails and phones, saved-search import, weekly top-ups
- [Hiring Signals](https://github.com/keyvwin/hiring-signals): who is hiring for a role, postings that mention a technology, decision makers at hiring companies
- [Account Signals](https://github.com/keyvwin/account-signals): new hires and job changes at target accounts, champion tracking, lookalike companies

All of them install from one Claude Code marketplace: `claude plugin marketplace add keyvwin/b2bsearch-plugin`.

<!-- actor-links:start -->
## Apify Actors used here

- [LinkedIn People Search Scraper](https://apify.com/b2bsearch/people-database-search)
- [B2B Leads Finder & Scraper](https://apify.com/b2bsearch/b2b-leads-finder)
- [LinkedIn Company Search Scraper](https://apify.com/b2bsearch/company-database-search)
- [LinkedIn Decision Maker Email Finder by Domain](https://apify.com/b2bsearch/domain-to-decision-makers)
- [Work Email Finder by Name & Domain](https://apify.com/b2bsearch/work-email-finder)
- [LinkedIn Jobs Database API](https://apify.com/b2bsearch/linkedin-job-search-api)
- [LinkedIn Email Finder](https://apify.com/b2bsearch/linkedin-email-finder)
- [LinkedIn Phone Number Finder](https://apify.com/b2bsearch/linkedin-to-phone)
- [Full ICP Search](https://apify.com/b2bsearch/full-icp-search)
<!-- actor-links:end -->
