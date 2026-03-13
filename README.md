# Weather Skill for Claude Code

A Claude Code skill that checks the current weather in **Hoboken, NJ**.

## What it does

When you ask Claude anything weather-related, this skill automatically fetches live conditions from [wttr.in](https://wttr.in) and returns a clean, scannable report:

```
📍 Hoboken, NJ
☀️ Sunny
🌡 36°F (2°C) · Feels like 30°F
💨 7 mph SW · 💧 42% humidity
```

It also answers practical questions directly — "should I bring an umbrella?" gets a yes/no answer alongside the conditions.

## Triggers on phrases like

- "What's the weather today?"
- "Should I bring a jacket?"
- "Is it raining?"
- "How cold is it outside?"

## Installation

Copy the `weather/` folder into your Claude Code skills directory:

```
.claude/skills/weather/
```

## Notes

- No API key required — uses the free [wttr.in](https://wttr.in) service
- Only covers **Hoboken, NJ** — requests for other locations are declined gracefully
