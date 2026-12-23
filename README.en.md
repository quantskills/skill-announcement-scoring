# skill-announcement-scoring

Signal-type BUILD that scores A-share announcements as bullish/bearish (rule engine + LLM) and writes a production parquet + HTML dashboard.

```powershell
cd 开发产物
python scripts/test.py
python scripts/build.py
python scripts/validate_build.py
```

```python
from scripts.rule_score import score_title
score, direction, reason = score_title("关于终止发行股份购买资产...的公告")
```

See `开发产物/references/quality_evidence.md` for the 142-announcement real-data scoring evidence.

## License and maintenance

This distribution is licensed under [GPL-3.0-only](LICENSE). See [NOTICE.md](NOTICE.md) for the original MIT terms and attribution. Third-party data remains subject to its source terms. [abgyjaguo](https://github.com/abgyjaguo) maintains the QuantSkills release.

Cursor, Claude Code, Codex, Hermes and OpenClaw share the root [SKILL.md](SKILL.md). Keep the package intact and follow the [loader instructions](agents/portable-loader.md) from the repository root.
