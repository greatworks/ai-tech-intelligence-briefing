# AI Tech Intelligence Briefing

A global daily intelligence briefing for AI and tech enthusiasts.

Automatically curates and summarizes top AI, tech, and innovation news from around the world. Delivered in a clean, concise format every day.

---

## Use Case

Perfect for:
- Staying updated without wasting time searching
- Quick morning briefing on what matters
- Sharing insights with team or community
- Building a habit of reading industry news

---

## Usage

This skill runs as a standalone Python script that can be triggered manually or via cron job.

Basic execution:
```bash
cd /path/to/skills/ai-tech-intelligence-briefing
python scripts/briefing.py generate
```

Save briefing to file:
```bash
python scripts/briefing.py save
```

Schedule with cron (morning briefing):
```cron
0 8 * * * cd /path/to/skills/ai-tech-intelligence-briefing && python scripts/briefing.py generate >> /var/log/briefing.log 2>&1
```

---

## Features

- Smart Filtering: Only shows most relevant stories
- Source Diversity: Aggregates from multiple trusted sources
- Format Options: Text summary or full article links
- Time Zone Aware: Adjusts to your local time
- Shareable Format: Easy to copy/paste into any channel

---

## Requirements

System dependencies:
- Python 3.8+ (tested on 3.9, 3.10, 3.11)
- pip package manager

Python packages:
- requests>=2.31.0 (for HTTP requests to public APIs)

---

## Configuration

Configure via environment variables (all optional):

Language preference (en, zh, etc.):
export BRIEFING_LANGUAGE=en

Regional focus (global, us, eu, cn, etc.):
export BRIEFING_REGION=global

Number of top stories to include:
export BRIEFING_TOP_N=10

Output directory for saved briefings:
export BRIEFING_OUTPUT_DIR=/path/to/output

---

## Security Notes

What this skill does:
- Fetches public news data from open RSS feeds and public APIs
- Parses and summarizes text content
- Outputs formatted text to stdout or saves to specified directory

What it does NOT do:
- No subprocess execution
- No system file modifications outside output directory
- No user data collection
- No shell command execution
- No sensitive API key requirements
- No workspace or home directory writes (unless explicitly configured)

Safe to run: This is a read-only data aggregation tool with no privileged operations.

---

## Monetization Path

This skill can be monetized through:
1. Premium Tier: Extended briefings + exclusive sources
2. Custom Topics: Focus on specific niches (crypto, startup, etc.)
3. Team Plans: Multi-user access with shared briefings
4. API Access: Integrate briefings into other apps

---

## License

MIT License - Feel free to use, modify, and distribute!

See LICENSE file for details.

---

## Author

Created by Wukong (@greatworks) for OpenClaw Community

Open source and community-driven. Contributions welcome!

---

## Technical Details

Architecture: Pure Python implementation using standard library and requests for HTTP calls.

Dependencies: Only public APIs and open RSS feeds. No authentication required.

Output formats: Plain text to stdout or file.

Network behavior: Read-only HTTP GET requests to public endpoints. No POST, no uploads.

File system behavior: Writes only to configured output directory (defaults to current working directory).
