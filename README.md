# Hot Monitor Skill

Agent Skill for lightweight hotspot monitoring.

This repository packages one reusable Skill:

- `hotspot-monitor`: search recent public web, China-platform, and optional Twitter/X sources from a keyword, filter noisy candidates, score trust/relevance/heat, and generate a Markdown hotspot report.

The default web and China-source scripts use Python standard library only. No server, database, or third-party Python package is required. Twitter/X search is optional and requires a `TWITTER_API_KEY` for `twitterapi.io`.

## Skills

| Skill | Use case | Main scripts |
| --- | --- | --- |
| `skills/hotspot-monitor` | "Check today's credible OpenAI hotspots" | `search_web.py`, `search_china.py`, `search_twitter.py`, `filter_results.py`, `generate_report.py` |

## Install

Clone this repository:

```bash
git clone https://github.com/hon0516/hot-monitor-skills.git
```

Then copy the Skill folders into the skills directory used by your Agent tool. For Codex-style local skills:

```bash
mkdir -p ~/.codex/skills
cp -R hot-monitor-skills/skills/hotspot-monitor ~/.codex/skills/
```

Other tools may use a different Skill directory. The important part is to keep each folder's `SKILL.md`, `scripts/`, `references/`, and `agents/` files together.

## Quick Start

Run a lightweight hotspot scan:

```bash
cd hot-monitor-skills/skills/hotspot-monitor

python3 scripts/search_web.py "OpenAI" --days 1 --limit 8 \
  | python3 scripts/filter_results.py --keyword "OpenAI" \
  | python3 scripts/generate_report.py --keyword "OpenAI"
```

Run a China-heavy scan:

```bash
python3 scripts/search_china.py "AI编程" --sources sogou,bilibili,weibo-hot --limit 8 \
  | python3 scripts/filter_results.py --keyword "AI编程" \
  | python3 scripts/generate_report.py --keyword "AI编程"
```

Run an optional Twitter/X scan:

```bash
TWITTER_API_KEY=... python3 scripts/search_twitter.py "GPT-5" --limit 10 \
  | python3 scripts/filter_results.py --keyword "GPT-5" \
  | python3 scripts/generate_report.py --keyword "GPT-5"
```

Example Agent prompts:

```text
Use $hotspot-monitor to check today's credible OpenAI hotspots.
```

## Data Sources

The MVP `hotspot-monitor` script supports:

- Google News RSS
- Bing News RSS
- Hacker News Algolia API
- DuckDuckGo HTML search fallback
- Sogou web search
- Bilibili public video search
- Weibo hot-search matching
- Twitter/X through `twitterapi.io` when `TWITTER_API_KEY` is set

Social platforms are treated as heat and discovery signals. High-engagement but unverified social items are classified conservatively as `needs_review`.

## Output

`hotspot-monitor` produces a structured JSON pipeline and can render Markdown reports. Each event includes fields such as:

- `auditStatus`
- `trustScore`
- `relevanceScore`
- `sourceQualityScore`
- `importance`
- `heatScore`
- `riskFlags`
- `summary`

The summary follows this format:

```text
此内容与【关键词】的关联：...
```

## Validation

Run syntax checks:

```bash
python3 -m py_compile skills/hotspot-monitor/scripts/*.py
```

Run a small live smoke test:

```bash
cd skills/hotspot-monitor
python3 scripts/search_web.py "OpenAI" --sources hackernews --days 30 --limit 3 \
  | python3 scripts/filter_results.py --keyword "OpenAI" \
  | python3 scripts/generate_report.py --keyword "OpenAI"
```

## Limitations

- This is a lightweight, standalone Skill package. It does not include a database, scheduler, notification center, or long-term history.
- The scripts only perform local rule-based filtering and scoring. They do not perform deep article-body crawling or multi-source fact-checking by default.
- Public web sources may rate-limit requests or change response formats. The scripts keep source errors in output instead of failing the whole run.
- Treat `trusted` as a practical display label, not a legal or journalistic fact-checking guarantee.

## License

MIT
