# GEOINTEL
### Geopolitical Intelligence Automation · OSINT → n8n → OpenAI → Discord

GEOINTEL is a **self-hosted geopolitical open-source intelligence (OSINT) automation project** designed to collect international reporting, screen new articles for relevance, produce source-grounded intelligence briefs, and disseminate them through a Discord channel.

> **Project status:** Documentation and reference architecture. These guides reflect the workflow developed and discussed, but are **not an exported or independently verified live n8n workflow**. Exact deployed feed URLs, node configurations, schedule, processing limits and database schema still require verification.

## Intelligence lifecycle

```mermaid
flowchart TD
    A["01 · Direction<br/>Define intelligence requirements"]
    B["02 · Collection<br/>Collect news using RSS"]
    C["03 · Processing<br/>Normalize, filter and deduplicate"]
    D["04 · Analysis<br/>Generate source-grounded assessments"]
    E["05 · Dissemination<br/>Deliver intelligence to Discord"]
    F["06 · Feedback<br/>Review and improve"]
    A --> B --> C --> D --> E --> F --> A
    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style C fill:#f3e8ff,stroke:#9333ea,color:#581c87
    style D fill:#ffedd5,stroke:#ea580c,color:#9a3412
    style E fill:#dcfce7,stroke:#16a34a,color:#166534
    style F fill:#f1f5f9,stroke:#64748b,color:#334155
```

| Stage | What GEOINTEL does |
| --- | --- |
| 1. Direction | Define priority geopolitical topics, regions and actors |
| 2. Collection | Pull article metadata and excerpts from selected RSS feeds |
| 3. Processing | Merge, normalize, time-filter, check persistent history and prioritize |
| 4. Analysis | Use OpenAI to create evidence-based summaries and labeled implications |
| 5. Dissemination | Post formatted briefs to a dedicated Discord channel |
| 6. Feedback | Review bias, duplication, accuracy and gaps to improve the process |

For details, read [Intelligence Lifecycle](docs/intelligence-lifecycle.md).

## Reference system architecture

```mermaid
flowchart TD
    T["Schedule Trigger"] --> R["RSS Read: multiple sources"]
    R --> M["Merge and normalize"]
    M --> F["Time and geopolitical relevance filters"]
    F --> H["Data Table history lookup"]
    H --> Q{"Already delivered?"}
    Q -->|Yes| S["Skip"]
    Q -->|No| L["Prioritize / limit"]
    L --> X["Extract available article content"]
    X --> AI["OpenAI geopolitical analysis"]
    AI --> V["Format and validate"]
    V --> D["Discord webhook"]
    D --> OK{"Send successful?"}
    OK -->|Yes| DB[("Data Table: processed articles")]
    OK -->|No| ERR["Log / retry"]
    DB -.-> H
```

This diagram is a **reference design**, not an exact reproduction of the live n8n canvas. Persistently record an article **only after successful delivery**. Exact URL deduplication does **not** automatically collapse different outlets' coverage of the same event.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Windows and Docker Desktop | Local hosting |
| n8n | Workflow scheduling and orchestration |
| RSS | Open-source collection |
| OpenAI API | Structured geopolitical analysis |
| n8n Data Tables | Persistent processed-article history |
| Discord webhook | Intelligence delivery |
| Google Sheets | Optional future export/reporting, not a core requirement |

## Rebuild / configuration walkthrough

1. **Install n8n using Docker** with a persistent volume. See [installation guide](docs/installation-guide.md).
2. **Define intelligence requirements:** choose countries, topics and questions to monitor.
3. **Create the n8n workflow** and configure its Schedule Trigger.
4. **Add RSS nodes** for operational, verified news feeds.
5. **Merge and normalize** titles, URLs, author/source fields and timestamps.
6. **Filter out stale and irrelevant news** using date and geopolitical criteria.
7. **Use the Data Table history check** to skip previously published articles.
8. **Prioritize and limit** incoming items to control processing load and API cost.
9. **Extract article text where permitted**, falling back to feed excerpts when needed.
10. **Prompt OpenAI** for a structured, attributable summary with clearly labeled analytical implications.
11. **Validate and format** the report, preserving the original article link.
12. **Send to Discord** and insert into processed history only after delivery succeeds.
13. **Test manual and repeated executions**, then enable scheduled publication.
14. **Review results** for accuracy, gaps and duplicate multi-outlet coverage.

See [the full workflow configuration guide](docs/workflow-configuration.md) and [the analysis prompt template](prompts/geopolitical-analysis.md).

## Example output (illustrative only)

> **GEOINTEL | Regional Security**
>
> **Title:** Example maritime-security development
>
> **Summary:** Source reporting describes maritime activity and associated diplomatic statements.
>
> **Key actors:** Those explicitly named in the article.
>
> **Strategic implications (analysis):** Potential effects on regional stability, stated cautiously.
>
> **Uncertainties:** Single-source or incomplete reporting, if applicable.
>
> **Source:** Original article URL.

The example is **fictional**, not an actual intelligence finding.

## Project files

| File | Description |
| --- | --- |
| [docs/intelligence-lifecycle.md](docs/intelligence-lifecycle.md) | Six-stage intelligence cycle with Mermaid |
| [docs/system-architecture.md](docs/system-architecture.md) | Workflow diagram and processing/data-flow decisions |
| [docs/installation-guide.md](docs/installation-guide.md) | PowerShell and Docker installation/restart commands |
| [docs/workflow-configuration.md](docs/workflow-configuration.md) | Step-by-step n8n GEOINTEL setup and testing |
| [docs/intelligence-sources.md](docs/intelligence-sources.md) | Candidate source perspectives and verification criteria |
| [prompts/geopolitical-analysis.md](prompts/geopolitical-analysis.md) | Structured, source-grounded LLM prompt |

## Operational considerations

- **Quality:** AI output is not an independently validated intelligence assessment. Preserve attribution and separate facts from analytical inference.
- **Source diversity:** Coverage from different governments and media ecosystems provides perspective, not automatic corroboration.
- **Security:** Never commit credentials, OpenAI API keys, webhook URLs or unredacted n8n exports.
- **Cost:** OpenAI API charges are separate from ChatGPT subscriptions.
- **Uptime:** A workflow hosted on a Windows PC cannot collect while Docker or the PC is off.
- **Respect sources:** Follow publisher terms and avoid redistributing full copyrighted articles.

## Roadmap (not implemented in this repository)

- Sanitized, importable n8n workflow export
- Cross-source story clustering and corroboration checks
- Confidence/source-quality labeling
- Daily and weekly geopolitical situation reports
- Regional event dashboards and timelines

## License

See [LICENSE](LICENSE).
