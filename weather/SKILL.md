---
name: weather
description: Check the current weather in Hoboken, NJ. Use this skill whenever the user asks about weather conditions, temperature, what to wear, whether to bring an umbrella, or anything that involves knowing the current weather. Triggers on phrases like "what's the weather", "how's the weather", "is it raining", "temperature outside", "should I bring a jacket", or any question implying they want to know current conditions. Use this skill proactively even for casual weather questions.
---

# Weather Checker (Hoboken, NJ)

This skill checks the current weather in **Hoboken, NJ only**. If the user asks about a different location, politely let them know this skill only covers Hoboken.

## How to get the weather

```bash
curl -s "wttr.in/Hoboken,+NJ?format=j1"
```

## Parsing the response

The JSON response has a `current_condition` array. The first element contains:

| Field | Meaning |
|-------|---------|
| `temp_F` | Temperature in Fahrenheit |
| `temp_C` | Temperature in Celsius |
| `weatherDesc[0].value` | Text description (e.g., "Partly cloudy") |
| `humidity` | Relative humidity % |
| `windspeedMiles` | Wind speed in mph |
| `winddir16Point` | Wind direction (e.g., "NW") |
| `FeelsLikeF` / `FeelsLikeC` | Feels-like temperature |

## What to report

Keep it short and scannable:

```
📍 Hoboken, NJ
🌤 Partly Cloudy
🌡 52°F (11°C) · Feels like 48°F
💨 12 mph NW · 💧 65% humidity
```

If the user asked a specific question (e.g., "should I bring an umbrella?"), answer it directly after the summary.

## Other locations

If the user asks for weather in a place other than Hoboken, respond:
> "This weather skill only covers Hoboken, NJ."

## Error handling

If `curl` fails, tell the user wttr.in may be temporarily unavailable and suggest trying again.
