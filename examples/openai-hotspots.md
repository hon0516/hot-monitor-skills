# Example: OpenAI Hotspot Scan

Run:

```bash
cd skills/hotspot-monitor

python3 scripts/search_web.py "OpenAI" --days 1 --limit 8 \
  | python3 scripts/filter_results.py --keyword "OpenAI" \
  | python3 scripts/generate_report.py --keyword "OpenAI"
```

Expected shape:

```markdown
## 热点监控报告 - OpenAI
> 生成时间: ...
> 采集: ... | 可信: ... | 待核验: ... | 去重: ...

### 可信热点
- **...**
  摘要: 此内容与【OpenAI】的关联：...
  来源: ... | 可信度: ... | 相关性: ... | 重要度: ...
  风险标记: ... | [原文链接](...)
```

