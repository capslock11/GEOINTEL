# n8n GEOINTEL workflow — step-by-step guide

**Status:** A detailed implementation/reference guide based on the project discussion, **not a validated export from the running n8n canvas**. Settings that originated in a separate CTI automation (such as a 12-hour schedule or a five-item cap) must not be assumed to be configured in GEOINTEL without checking.

## Step 1: Define intelligence requirements

Scope reporting to geopolitical topics such as armed conflict, international diplomacy, elections and political stability, military deployments, sanctions, territorial disputes, energy security and strategic infrastructure. Prioritize specific regions and questions rather than indiscriminate breaking news.

## Step 2: Create and schedule the workflow

In n8n, create a workflow called `GEOINTEL`. Add a **Schedule Trigger** and choose a cadence that meets your needs. Note that local Docker execution depends on the Windows host being powered on.

## Step 3: Add RSS collection nodes

Add **RSS Read** nodes for selected news feeds. Test each feed URL and its timestamp format. Use **Merge** or a suitable combining strategy to produce one article stream.

## Step 4: Normalize data

Use **Edit Fields** or **Code** to standardize metadata:

```json
{
  "title": "Example headline",
  "source": "Example publisher",
  "url": "https://example.org/story",
  "published_at": "2026-11-28T10:00:00Z",
  "author": null,
  "summary": "Example RSS excerpt"
}
```

The record is synthetic. Map the fields to actual n8n expressions.

## Step 5: Filter recency

Choose a publication lookback window. Convert dates consistently, compare publication time rather than retrieval time, and apply an explicit policy for articles without dates. This helps avoid old items being treated as new intelligence.

## Step 6: Derive a stable article key

Use the normalized original URL or reliable source GUID. Normalize obvious tracking parameters cautiously. Do not deduplicate solely on article titles.

## Step 7: Check article history

Create a Data Table, suggested name: `geointel_processed_articles`. Add **Get Row(s)** to query by `article_key`. If a successful history entry exists, skip the item. This is the basis for persistent duplicate prevention between scheduled runs.

## Step 8: Check geopolitical relevance

Use **IF**, **Code**, or a bounded model classifier to retain only topics linked to intelligence priorities. Reject irrelevant lifestyle, celebrity and sports news. Consider using a label that explains why an item was retained.

## Step 9: Prioritize and limit items

Rank by publication time or intelligence relevance, then apply a **Limit** node to cap model calls and Discord output. Choose the cap based on cost and reporting needs; verify the exact deployed value.

## Step 10: Retrieve article content

When permitted by publisher terms, use **HTTP Request** and extraction nodes to obtain useful article text, author and main content. If access fails, analyze the available RSS excerpt instead and mark the source context as limited.

## Step 11: Configure OpenAI

Add OpenAI credentials through the n8n credential store, not directly in node text. Use the versioned [analysis template](../prompts/geopolitical-analysis.md). Limit input size and avoid fabricated details.

## Step 12: Format and validate

Produce a title, source, publication date, geographic region, summary, supported key actors, and *clearly labeled* strategic implications or uncertainties. Check that original URLs survive the transformation. Keep Discord messages within its size limits.

## Step 13: Deliver to Discord

Create a GEOINTEL-specific Discord channel and webhook. Configure the Discord node or HTTP Request node using secure credentials. Do not place webhook URLs or tokens in screenshots or repository files.

## Step 14: Record successful sends

Only after Discord indicates success, insert the article key and metadata into the history table. On delivery failure, log the error and leave the item eligible for a controlled retry.

## Step 15: Test the workflow end-to-end

1. Run manually with a small sample.
2. Confirm the source title, original URL and date survive.
3. Re-run the same sample; previously delivered items should be skipped.
4. Add one new article; only the new item should be published.
5. Simulate Discord failure; it must not be recorded as delivered.
6. Review whether model output includes unsupported facts or analysis.
7. Enable the Schedule Trigger only after successful testing.

## Step 16: Review quality over time

Review missed news, duplicated reporting, incorrect dates, outlet coverage and source bias. URL deduplication does not merge different outlets covering the same event; that is a separate future enhancement.

## Implementation inventory

| Area | Verified from earlier discussion? |
| --- | --- |
| Windows/Docker n8n host | Yes, previously configured |
| Intended geopolitical intelligence workflow | Discussed |
| Specific geopolitical RSS feed URLs | Not verified |
| Exact GEOINTEL schedule and Limit setting | Not verified |
| Live Data Table name/schema | Not independently verified |
| OpenAI/Discord configuration for GEOINTEL | Intended; live setup not audited |
| Sanitized importable n8n workflow JSON | Not available in this repository |
