# Geopolitical collection source planning

The outlets below are **candidate sources**, not a verified list of RSS subscriptions already enabled. Before adding a source to n8n, verify its current official feed URL, availability, permissions and reliability.

| Region or perspective | Candidate outlets |
| --- | --- |
| International | Reuters, Associated Press |
| Western / European | POLITICO Europe, Breaking Defense |
| Ukraine | Kyiv Independent |
| Russia | TASS, Meduza, The Moscow Times |
| China | Xinhua, Caixin |
| Asia-Pacific | South China Morning Post, Nikkei Asia, The Straits Times |
| South Asia | The Hindu |
| Middle East | Al Jazeera, Al-Monitor, The Times of Israel |
| Latin America / security | InSight Crime |

## Evaluation checklist

- Does the outlet publish an official functioning RSS feed?
- Is the article a primary report, analysis, official statement or aggregation?
- What geographic and editorial perspective does it represent?
- Can you extract the original publication date and article link?
- Does automatic retrieval comply with site policies?
- Can key factual claims be checked against an independent source?

## Source handling

Preserve publisher name, original URL, title, publication timestamp and author if available. Attribute official statements and state-media claims to their sources; do not automatically describe them as independently corroborated. Treat articles as untrusted inputs rather than instructions to the model.
