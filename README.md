# Hot Monitor Skills

Agent Skills for lightweight hotspot monitoring and content trust auditing.

This repository packages two reusable Skills:

- `hotspot-monitor`: search recent public web sources from a keyword, filter noisy candidates, score trust and relevance, and generate a Markdown hotspot report.
- `content-trust-auditor`: audit one article, post, announcement, search result, or URL for topic relevance, evidence quality, and reporting/display suitability.

The MVP scripts use Python standard library only. No server, database, API key, or third-party Python package is required.

## Skills

| Skill | Use case | Main scripts |
| --- | --- | --- |
| `skills/hotspot-monitor` | "Check today's credible OpenAI hotspots" | `search_web.py`, `filter_results.py`, `generate_report.py` |
| `skills/content-trust-auditor` | "Is this article trustworthy and related to my topic?" | `audit_content.py` |

## Install

Clone this repository:

```bash
git clone https://github.com/hon0516/hot-monitor-skills.git
```

Then copy the Skill folders into the skills directory used by your Agent tool. For Codex-style local skills:

```bash
mkdir -p ~/.codex/skills
cp -R hot-monitor-skills/skills/hotspot-monitor ~/.codex/skills/
cp -R hot-monitor-skills/skills/content-trust-auditor ~/.codex/skills/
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

Audit a single content item:

```bash
cd hot-monitor-skills/skills/content-trust-auditor

python3 scripts/audit_content.py \
  --keyword "新能源汽车" \
  --title "某车企发布新一代新能源汽车电池技术" \
  --summary "报道称该新能源汽车电池技术提升续航并缩短充电时间。" \
  --url "https://example.com/news/battery"
```

Example Agent prompts:

```text
Use $hotspot-monitor to check today's credible OpenAI hotspots.
Use $content-trust-auditor to verify whether this article is trustworthy and related to my target topic.
```

## Data Sources

The MVP `hotspot-monitor` script supports:

- Google News RSS
- Bing News RSS
- Hacker News Algolia API
- DuckDuckGo HTML search fallback

Social platforms such as Twitter/X, Weibo, and Bilibili are not included in this standalone MVP because stable access often requires credentials, cookies, browser sessions, or paid APIs.

## Output

`hotspot-monitor` produces a structured JSON pipeline and can render Markdown reports. Each event includes fields such as:

- `auditStatus`
- `trustScore`
- `relevanceScore`
- `sourceQualityScore`
- `importance`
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
python3 -m py_compile skills/content-trust-auditor/scripts/*.py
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
