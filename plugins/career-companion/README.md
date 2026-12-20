# Career Companion

Career companion for frontier tech industries. Searches live job openings, tailors resumes, runs mock interviews, and looks up companies and people.

Powered by [Zero G Talent](https://zerogtalent.com) — live openings from about 2,000 space, AI, robotics and defense companies via direct ATS integrations, plus 180k+ profiles of people at those companies and the VC firms behind them.

## What it does

- **Find jobs** — search 40,000+ live openings across space, AI, robotics, and defense; relevance-ranked (hybrid keyword + semantic, so "guidance navigation and control engineer at SpaceX" just works), with salary data and direct apply links
- **Read the full job description** — requirements, responsibilities, tech stack, plus related open roles at the same company
- **Resume help** — review, critique, and tailor resumes to a specific job description's language
- **Interview prep** — mock interviews with role- and company-specific questions and honest feedback
- **Company & people lookup** — resolve a company to its profile and open-job count, or list companies by industry, YC batch, stage or investor; people search by name (word for word, any case) or an exact-name lookup narrowed to a company, with profile links
- **Pay research** — median and p25/p75 by industry for a role family, or a company's p10/median/p90 band, computed from disclosed ranges on open postings and normalised to annual USD

## Trigger phrases

Activates when you mention jobs, careers, hiring, resumes, interviews, salaries, or frontier tech companies (SpaceX, OpenAI, Anthropic, Blue Origin, NASA, Boston Dynamics, etc.).

## How it works

Bundles the Zero G Talent MCP connector — `https://zerogtalent.com/api/mcp` (Streamable HTTP, read-only, no account needed) — exposing six read-only tools: `search_jobs` (relevance-ranked, like the site's AI chat; `sort: "new"` for a freshness listing), `get_job`, `resolve_company`, `search_people` (by name), `resolve_person` (exact name), `get_salary_stats` (pay statistics from disclosed salary ranges). Where the connector isn't available, the skill opens the same public API's web addresses, which its API reference lists. Either way you get live job listings with salary data, company info, and direct apply links.

The connector also works outside Claude Code: in Claude.ai / Desktop / mobile add it as a custom connector (Customize → Connectors → Add custom connector → `https://zerogtalent.com/api/mcp`), or open [the prefilled dialog](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Zero%20G%20Talent&connectorUrl=https%3A%2F%2Fzerogtalent.com%2Fapi%2Fmcp). If both the connector and this plugin are present, Claude Code shows one set of tools (same server).

## What's inside

- **The connector:** Zero G Talent's remote MCP server, 6 read-only tools.
- **The skill:** the workflow, the output templates and the tips.
- **Two references:** the API (addresses, parameters, sample answers) and a list of the largest employers by industry.

## Privacy

The connector processes only the tool inputs Claude sends it and stores no conversation data. When the connector isn't available, the skill sends the same search inputs to Zero G Talent's public REST API (`https://zerogtalent.com/api/agent/`), under the same policy. See the [privacy policy](https://zerogtalent.com/privacy).

## License

MIT — see the repository [LICENSE](../../LICENSE).
