# The 18-agent SDR team

18 AI agents that run a full sales funnel: find the accounts, find the people, write the outreach, run the pipeline.
Each agent does one part of the process end to end, the way a good SDR would.

The data runs on one connection: the [ColdIQ MCP](https://coldiq.com). One account reaches 12 data providers: PredictLeads, TheirStack, Adyntel, Sumble, Openmart, AI Ark, Prospeo, Findymail, FullEnrich, LeadMagic, Limadata and Exa. No 12 subscriptions, no 12 API keys. The same MCP pushes your email leads to Instantly. Your own tools do the rest: folk, Aimfox, Expandi, Wispr Flow, Slack, Customer.io and PostHog.

Works in Grok Bot, Grok Build, Claude Code, Cursor, Codex, ChatGPT and Claude.

## The 18 agents

### Step 1: Find the accounts

1. [ICP Finder](skills/01-icp-finder/SKILL.md) (ColdIQ x folk): turns one sentence into a target account list. *ColdIQ MCP + folk MCP*
2. [Funding Radar](skills/02-funding-radar/SKILL.md) (PredictLeads): companies that just raised. *ColdIQ MCP*
3. [Hiring Radar](skills/03-hiring-radar/SKILL.md) (ColdIQ x PredictLeads x TheirStack): companies hiring SDRs or AEs. *ColdIQ MCP*
4. [Ad Radar](skills/04-ad-radar/SKILL.md) (Adyntel): companies spending on Meta, Google and LinkedIn ads right now. *ColdIQ MCP*
5. [Tech Stack Spy](skills/05-tech-stack-spy/SKILL.md) (Sumble): who uses the tool you replace. *ColdIQ MCP*
6. [Local Finder](skills/06-local-finder/SKILL.md) (Openmart): shops, clinics and agencies by city. *ColdIQ MCP*
7. [Lookalike Finder](skills/07-lookalike-finder/SKILL.md) (AI Ark): 50 companies like your best customer. *ColdIQ MCP*

### Step 2: Find the people

8. [Decision Maker Finder](skills/08-decision-maker-finder/SKILL.md) (ColdIQ): the right title at every account. *ColdIQ MCP*
9. [Email Finder](skills/09-email-finder/SKILL.md) (Prospeo x Findymail): verified work emails only. *ColdIQ MCP*
10. [Phone Finder](skills/10-phone-finder/SKILL.md) (FullEnrich x LeadMagic): mobile numbers through the ColdIQ waterfall. *ColdIQ MCP*
11. [LinkedIn Signals](skills/11-linkedin-signals/SKILL.md) (ColdIQ): role, tenure and what they posted lately. *ColdIQ MCP*
12. [Account Researcher](skills/12-account-researcher/SKILL.md) (Exa): a one-paragraph brief on each company. *ColdIQ MCP*

### Step 3: Write the outreach

13. [Cold Email Writer](skills/13-cold-email-writer/SKILL.md) (Wispr Flow): dictate the campaign, get a 3-step sequence. *ColdIQ MCP + Wispr Flow*
14. [LinkedIn DM Writer](skills/14-linkedin-dm-writer/SKILL.md) (Aimfox): the connection note and the follow-up. *ColdIQ MCP + Aimfox*
15. [Reply Handler](skills/15-reply-handler/SKILL.md) (Slack): drafts every answer and books the call. *ColdIQ MCP + Slack MCP*

### Step 4: Run the pipeline

16. [Multichannel Campaign Launcher](skills/16-multichannel-campaign-launcher/SKILL.md) (Instantly.ai Bot x Expandi): pushes every lead into the right sequence. *ColdIQ MCP + Expandi*
17. [Follow-up Chaser](skills/17-follow-up-chaser/SKILL.md) (Customer.io x PostHog): nudges everyone who went quiet. *ColdIQ MCP + PostHog + Customer.io*
18. [CRM Logger](skills/18-crm-logger/SKILL.md) (folk): every contact and reply lands in your CRM. *ColdIQ MCP + folk MCP*

## Install in 2 steps

### 1. Connect the ColdIQ MCP

Server URL: `https://mcp.coldiq.com/mcp`

It signs in with your ColdIQ account (OAuth). There is no API key to paste and nothing secret in this repo. New accounts get up to 1,450 credits as they get started.

- **Grok Bot**: in a chat, ask: `Add this MCP server: https://mcp.coldiq.com/mcp` and sign in when asked.
- **Claude Code**: `claude mcp add --transport http coldiq https://mcp.coldiq.com/mcp` (or keep the `.mcp.json` of this repo and open Claude Code in this folder).
- **Cursor**: Settings > MCP > Add server, URL `https://mcp.coldiq.com/mcp` (or copy `install/cursor-mcp.json` to `.cursor/mcp.json`).
- **Codex**: add the block of `install/codex-config.toml` to `~/.codex/config.toml`.
- **ChatGPT / Claude (web and mobile)**: Settings > Connectors > Add custom connector, URL `https://mcp.coldiq.com/mcp`.

### 2. Load the agents

- **Grok Bot**: create one Bot per agent. Paste the content of its `SKILL.md` as the Bot instructions. Start with 01, 08, 09 and 13: that is a working funnel already.
- **Grok Build**: `grok plugin install https://github.com/julescoldiq/sdr-17-agents`. The plugin bundles the 18 skills and the ColdIQ MCP. Then open `/mcps`, select `coldiq`, press `i` to sign in.
- **Claude Code**: `./install.sh claude` copies the 18 skills to `~/.claude/skills/`. Then: `/01-icp-finder B2B SaaS in France, 20 to 200 employees`.
- **Cursor**: `./install.sh cursor` writes them to `.cursor/rules/` of the current project.
- **Codex**: `./install.sh codex` writes one `AGENTS.md` with the 18 agents.
- **ChatGPT / Claude projects**: one project per agent, paste its `SKILL.md` as the project instructions.

## Always up to date

Each agent starts by asking the ColdIQ MCP how ColdIQ runs that job today (`search_knowledge` and `load_skill`), so the method follows ColdIQ's playbooks as they improve. The files here fix the scope, the output and the hand-off.

## Agents that use your own tools

They use ColdIQ for the method (and the data, where there is any) and your own accounts for the rest:
- **01 ICP Finder**: folk MCP (optional) to learn from your customers and skip the accounts already in your CRM.
- **13 Cold Email Writer**: you dictate with [Wispr Flow](https://wisprflow.ai) (any voice-to-text works), it writes from the columns the data agents filled.
- **14 LinkedIn DM Writer**: loads the connection note and the follow-up into your Aimfox campaign (Aimfox MCP or API).
- **15 Reply Handler**: reads replies through the ColdIQ MCP, posts drafts in Slack through the Slack MCP.
- **16 Multichannel Campaign Launcher**: email leads to Instantly through the ColdIQ MCP, LinkedIn leads to Expandi through your campaign webhook.
- **17 Follow-up Chaser**: PostHog MCP and Customer.io MCP.
- **18 CRM Logger**: folk MCP or the folk API.

## Guardrails built into every agent

- A paid pull over 10 rows shows its row count and estimated credits, then waits for your yes.
- No agent sends, posts, starts or activates anything. They prepare, you click.
- No invented facts: missing data is reported as missing.

## Run the full funnel

`01 ICP Finder` (or 02 to 07 for a signal) > `08 Decision Maker Finder` > `09 Email Finder` + `10 Phone Finder` > `11 LinkedIn Signals` + `12 Account Researcher` > `13 Cold Email Writer` + `14 LinkedIn DM Writer` > `16 Multichannel Campaign Launcher` > `15 Reply Handler` > `17 Follow-up Chaser` > `18 CRM Logger`

Built by [ColdIQ](https://coldiq.com).
