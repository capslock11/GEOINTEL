# GEOINTEL — Intelligence Lifecycle

This document describes the geopolitical intelligence lifecycle implemented as a reference workflow in n8n. The diagram renders directly on GitHub.

```mermaid
flowchart TD
  A["1. Direction<br/>Define priority intelligence requirements"] --> B["2. Collection<br/>Gather geopolitical news from RSS"]
  B --> C["3. Processing<br/>Normalize, filter and deduplicate"]
  C --> D["4. Analysis<br/>Generate source-grounded briefs"]
  D --> E["5. Dissemination<br/>Publish to Discord"]
  E --> F["6. Feedback<br/>Review accuracy and improve"]
  F --> A
  style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  style B fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
  style C fill:#f3e8ff,stroke:#9333ea,color:#581c87
  style D fill:#ffedd5,stroke:#ea580c,color:#9a3412
  style E fill:#dcfce7,stroke:#16a34a,color:#166534
  style F fill:#f1f5f9,stroke:#64748b,color:#334155
```

| Stage | Activity | Output |
| --- | --- | --- |
| Direction | Define regions, actors, requirements and reporting scope | Priority intelligence requirements |
| Collection | Schedule RSS reads from multiple reporting perspectives | Original URLs and article metadata |
| Processing | Merge and normalize records, filter date/relevance, check processed history | New relevant articles |
| Analysis | Use a structured OpenAI prompt grounded in available source text | Clearly attributed analytical brief |
| Dissemination | Format and send brief to GEOINTEL Discord channel | Delivered intelligence update |
| Feedback | Review accuracy, omissions, repeats and source diversity | Improved collection and analysis rules |

## Important safeguards

- Cite source URLs and distinguish publication date from event date.
- Separate reported facts from model inference.
- Article URL deduplication alone cannot group the same event across different publishers.
- Record a processed article only after Discord confirms delivery.
- Respect publisher terms and never commit API keys or webhook URLs.

> Status: documentation of the intended architecture, not a verified n8n workflow export.
