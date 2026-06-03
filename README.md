# AI Weather Forecast

A lightweight, single-file weather app that fetches real forecast data and uses Claude AI to generate a natural language 7-day weather analysis — no server, no build tools, just open and go.

---

## Features

- 7-day forecast with temperature highs/lows, weather icons, and rain probability bars
- Live weather data from the Open-Meteo API (free, no key required)
- Search any city by name or use your device's GPS location
- Temperature trend chart (Chart.js)
- Toggle between °C and °F
- Claude AI analysis — a conversational 4-paragraph forecast summary written by Claude Sonnet

---

## Getting Started

1. Download `weather-ai-forecast.html`
2. Open it in any modern web browser (Chrome, Firefox, Safari, Edge)
3. Paste your Anthropic API key into the **🔑 Anthropic API Key** field
4. Type a city name (e.g. `Phoenix`, `Tokyo`, `London`) and click **Get Forecast**, or click **📍 My Location**

That's it — no installation, no dependencies to install, no internet connection required beyond the browser itself.

---

## API Keys

### Anthropic (Claude AI analysis)
- Required for the AI summary section
- Get a key at [console.anthropic.com/keys](https://console.anthropic.com/keys)
- Keys start with `sk-ant-...`
- Your key is entered in the browser and sent directly to Anthropic — it is never stored or logged anywhere else
- Note: Anthropic API usage requires a paid credit balance. Add credits at [console.anthropic.com/settings/billing](https://console.anthropic.com/settings/billing)

### Open-Meteo (weather data)
- Completely free with no sign-up or API key required
- Used for geocoding (city → coordinates) and the 7-day forecast

---

## How It Works

```
User enters city name
       ↓
Open-Meteo Geocoding API  →  lat/lng coordinates
       ↓
Open-Meteo Forecast API   →  7-day weather data
       ↓
Claude Sonnet API         →  AI-written forecast summary
       ↓
Chart.js                  →  Temperature trend chart
```

The weather data includes: daily high/low temperatures, weather condition codes, wind speed, precipitation probability, precipitation amount, and hourly humidity.

---

## Project Structure

```
weather-ai-forecast.html   # The entire app — HTML, CSS, and JS in one file
README.md                  # This file
```

---

## External Dependencies

All loaded via CDN — no npm or pip required.

| Library | Version | Purpose |
|---|---|---|
| Chart.js | 4.4.0 | Temperature trend chart |
| Google Fonts | — | DM Serif Display + DM Sans typography |
| Open-Meteo API | — | Weather data & geocoding |
| Anthropic API | — | Claude AI forecast summary |

---

## Troubleshooting

**"Failed to fetch"** — Check your internet connection. If the weather loads but AI fails, the issue is with the API key or Anthropic account.

**"API error 401"** — Your API key is missing or incorrect. Double-check it starts with `sk-ant-` and was copied in full.

**"API error 400"** — The request was malformed. Try refreshing the page and searching again.

**"Your credit balance is too low"** — Add credits to your Anthropic account at [console.anthropic.com/settings/billing](https://console.anthropic.com/settings/billing).

**City not found** — Try a more specific name (e.g. `Phoenix, AZ` instead of just `Phoenix`) or check spelling.

**Chart grows infinitely** — This was a known bug (fixed in current version). If you see it, make sure you're using the latest version of the file.

---

## Limitations

- Forecast data is limited to 7 days ahead
- AI analysis is in English only
- The app requires an active internet connection
- API key is stored in the browser input field only — it will be cleared if you close or refresh the page

---

## License

MIT — free to use, modify, and distribute.