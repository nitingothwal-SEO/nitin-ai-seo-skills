# AI SEO Skills by Nitin Gothwal

Agent Skills for [Claude](https://claude.com), [Claude Code](https://claude.com/product/claude-code), Cowork, and any other tool built on the open [agentskills.io](https://agentskills.io) standard. Install with the [`skills` CLI](https://skills.sh) (`npx skills`).

Two skills are included:

| Skill | What it does |
|---|---|
| [`ai-seo-audit-by-nitin-gothwal`](./ai-seo-audit-by-nitin-gothwal) | Diagnoses what's broken: technical SEO, on-page SEO, international SEO, content quality, and AI-crawler/llms.txt access. Use this to find problems. |
| [`ai-seo-aeo-geo-optimizer`](./ai-seo-aeo-geo-optimizer) | Optimizes for AI answer engines: AEO (Answer Engine Optimization) and GEO (Generative Engine Optimization) for Google AI Overviews, ChatGPT, Perplexity, and Claude. Use this to build AI-search visibility. |

They're designed to work together -- run the audit first if you suspect technical problems, then use the optimizer to build AI-search visibility on a healthy foundation.

## Install

Install a single skill:

```bash
npx skills add <your-github-username>/nitin-ai-seo-skills --skill ai-seo-audit-by-nitin-gothwal
```

```bash
npx skills add <your-github-username>/nitin-ai-seo-skills --skill ai-seo-aeo-geo-optimizer
```

Install both:

```bash
npx skills add <your-github-username>/nitin-ai-seo-skills --all
```

List what's in this repo before installing:

```bash
npx skills add <your-github-username>/nitin-ai-seo-skills --list
```

## What's inside each skill

Both skills follow the [Agent Skills open standard](https://agentskills.io): a `SKILL.md` with YAML frontmatter (`name`, `description`) plus a Markdown body the agent reads when the skill triggers, and `references/`/`assets/` subfolders for supporting material the agent loads only when needed.

- `ai-seo-audit-by-nitin-gothwal/` -- crawlability, indexation, Core Web Vitals, on-page SEO, international/hreflang, content quality, AI-crawler access. See its `references/` folder for an AI-writing-detection reference and sourced international-SEO evidence.
- `ai-seo-aeo-geo-optimizer/` -- AI crawler access strategy, llms.txt, structured data for extraction, answer-first content structuring, entity clarity, E-E-A-T/trust signals, corroboration, and AI-visibility measurement. See its `references/` folder for copy-paste JSON-LD schema templates and a measurement-methods comparison, plus `assets/llms-txt-template.md` for a ready-to-fill llms.txt file.

## License

MIT -- see [LICENSE](./LICENSE). Use it, fork it, adapt it.

## Author

Nitin Gothwal
