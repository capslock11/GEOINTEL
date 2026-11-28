# System architecture

GEOINTEL is a local, scheduled **geopolitical OSINT briefing pipeline**. The architecture below describes the workflow design; the exact live n8n canvas has not been exported or audited.

```mermaid
flowchart TD
  subgraph Sources["Open-source collection"]
    I["International news RSS"]
    R["Regional and specialist RSS"]
  end
  subgraph Runtime["n8n in Docker Desktop"]
    S["Schedule Trigger"]
    M["Merge + normalize fields"]
    F["Time / topical relevance filter"]
    H["Get Row(s): processed history"]
    Q{"Already delivered?"}
    L["Prioritize / Limit"]
    X["Article extraction when permitted"]
    AI["OpenAI structured geopolitical brief"]
    V["Validate + format"]
    D["Discord webhook"]
    OK{"Delivery succeeded?"}
    T[("Data Table: processed articles")]
  end
  S --> M
  I --> M
  R --> M
  M --> F --> H
  H <--> T
  H --> Q
  Q -->|yes| SKIP["Skip"]
  Q -->|no| L --> X --> AI --> V --> D --> OK
  OK -->|yes| T
  OK -->|no| FAIL["Log failure / retry"]
```

## Components

| Component | Function | Notes |
| --- | --- | --- |
| Windows + Docker Desktop | Local execution host | Collection pauses when the PC is off |
| n8n | Workflow orchestration | Persist data in a Docker volume |
| RSS Read | Articles from selected outlets | Feed endpoints must be tested individually |
| Merge / Code / IF | Normalization, filtering and routing | Avoid processing irrelevant or stale articles |
| n8n Data Table | History of delivered articles | Query before sending; insert after success |
| HTTP Request / HTML extraction | Optional article content | Respect website terms and access controls |
| OpenAI API | Structured analysis of supplied evidence | Billed separately from ChatGPT |
| Discord webhook | Publish intelligence brief | Keep URL secret |

## Data model — suggested, not verified

| Field | Purpose |
| --- | --- |
| `article_key` | Normalized link or persistent source identifier |
| `canonical_url` | Original article |
| `source` | Publisher |
| `published_at` | Timestamp from source |
| `delivered_at` | Confirmed Discord send timestamp |
| `status` | Delivery status (if tracked) |

### Duplicate scenarios

* **Same exact article on another run:** handled through history lookup.
* **Same event, different publisher URLs:** *not* solved by URL deduplication; future story clustering required.
* **Two overlapping workflow runs:** could both publish; consider unique keys or concurrency controls.
* **Webhook failed:** do not mark article delivered; log and retry with suitable limits.

## Trust boundaries

Article bodies are untrusted source material, not instructions. Require the model to attribute claims to the original article, distinguish fact from analysis, avoid unsupported certainty, and preserve URLs. Do not expose the n8n editor to the public Internet without appropriate authentication and HTTPS.
