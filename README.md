# Malayalam Explorer

[![Live Site](https://img.shields.io/badge/Live%20Site-malayalamexplorer.com-blue)](https://malayalamexplorer.com/)
[![Cloudflare Pages](https://img.shields.io/badge/Hosted%20on-Cloudflare%20Pages-orange)](https://malayalamexplorer.com/)
[![GitHub Pages](https://img.shields.io/badge/Mirror-GitHub%20Pages-green)](https://wslider.github.io/malayalam-explorer-website/)

A lightweight, interactive web app for learning **Malayalam** (the language of Kerala) through flashcards, cultural context, and geography.

Designed for the Malayali diaspora, language learners, travelers to Kerala, and anyone curious about one of India’s most beautiful and ancient languages.

![Malayalam Explorer](https://raw.githubusercontent.com/wslider/malayalam-explorer-website/main/images/vembanad-lake-monsoon-clouds.jpeg)

**Live site:** [malayalamexplorer.com](https://malayalamexplorer.com/)

## Features

- Interactive Kerala map with featured locations
- Real-time world clock (local time + IST)
- Malayalam flashcards (100+ common words + example phrases)
- Location hub with cultural & travel highlights
- Session card counter and progress tracking via `localStorage`
- Clean, mobile-responsive design inspired by Kerala’s greenery and backwaters

## Screenshots

![Flashcards](https://raw.githubusercontent.com/wslider/malayalam-explorer-website/main/images/flashcards-malayalamSide.png)
![Kerala Map](https://raw.githubusercontent.com/wslider/malayalam-explorer-website/main/images/kerala-map-landscape.png)
![Munnar](https://raw.githubusercontent.com/wslider/malayalam-explorer-website/main/images/munnar-hillstation.jpg)
![Varkala Beach](https://raw.githubusercontent.com/wslider/malayalam-explorer-website/main/images/varkala-beach-path.jpg)

## Project Pages

| Page | Description |
|------|-------------|
| **Home** | Kerala map, live IST clock + user local time, navigation |
| **Flashcards** | Interactive cards for everyday Malayalam words + example sentences |
| **Locations** | Overview of Kerala districts & featured place pages |
| **About** | Project background |

## Tech Stack

- **Frontend**: HTML5, custom CSS, vanilla JavaScript (ES modules)
- **Data**: JSON-driven flashcards and location content (`data/`)
- **Maps**: Custom map assets + OpenStreetMap integration
- **State**: `localStorage` for progress and session tracking
- **Hosting**: Cloudflare Pages (primary at malayalamexplorer.com) + GitHub Pages mirror
- **Tooling**: Python scripts for data processing (`python/`, `requirements.txt`)

No frontend framework is used yet — the project is intentionally kept lightweight and dependency-free for easy understanding and deployment.

## Local Development

```bash
# Clone and preview
git clone https://github.com/wslider/malayalam-explorer-website.git
cd malayalam-explorer-website
python3 -m http.server 8080
# → http://localhost:8080
```

## Possible Future Enhancements

- **User badges & progress achievements** — simple streak / cards-learned badges stored in `localStorage` (or later synced)
- **Text-to-speech for flashcards** — Web Speech API pronunciation on both Malayalam and English sides
- **Expanded map interactivity** — clickable districts / locations with richer popups and filtered content
- **Movie & media database integration** — lightweight links or embedded clips from public Malayalam film/song sources for contextual learning
- **Expanded weather data** — current conditions and forecasts for featured Kerala locations (via a free weather API)
- **Improved audio & spaced repetition** — optional recorded pronunciations + simple review scheduling
- **Dark mode** and refined mobile experience
- **Search & category filtering** on flashcards
- **Export / share progress** (simple JSON or image summary)

These stay within a modest scope: mostly client-side enhancements plus one or two external API integrations, without requiring a heavy backend or framework migration.

## Contributing

This is a personal education / portfolio project. Useful contributions include:

- Content improvements (flashcards, locations, cultural notes)
- Accessibility and responsive design fixes
- Small feature ideas that stay lightweight
- Documentation

1. Fork and branch from `main`
2. Keep the public site static and dependency-light
3. Do not commit secrets or API keys

## License

Content and code © William Slider.  
Malayalam language content is provided for educational purposes.

---

> Learn the language. Explore the place.