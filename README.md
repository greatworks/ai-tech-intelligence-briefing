# 🌅 Daily Intelligence Briefing

A skill that generates daily AI/tech news briefings for global audiences.

## Quick Start

```bash
# Generate today's briefing
uv run scripts/briefing.py generate

# Fetch a previous briefing
uv run scripts/briefing.py fetch 2026-03-10
```

## Features

- ✅ Auto-curates top AI/tech stories
- ✅ Clean, shareable format
- ✅ Saves to memory folder
- ✅ Configurable region/language
- ✅ Low token consumption

## Configuration

Set these environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| BRIEFING_LANGUAGE | en | Language code (en, zh, es, etc.) |
| BRIEFING_REGION | global | Target region |
| BRIEFING_TOP_N | 10 | Number of stories to show |

## Output Format

The briefing is saved as:
```
memory/briefings/YYYY-MM-DD.md
```

## Monetization Ideas

1. **Premium Version** - More sources + deeper analysis
2. **Niche Focus** - Crypto, startups, policy, etc.
3. **Team Plans** - Shared team briefings
4. **API Access** - Embed in other apps

---

Made with ❤️ by Sun Wukong
Published on ClawHub 🚀
