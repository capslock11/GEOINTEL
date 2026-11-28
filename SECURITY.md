# GEOINTEL security guidelines

This public repository is for **documentation and redacted examples only**. Do not commit live API credentials, Discord webhooks, private source subscriptions, auth headers, sensitive indicators, account data, actual n8n credential exports, or raw Docker volumes.

## Safe repository content

- Markdown documentation and Mermaid diagrams
- Synthetic example records using `example.org`
- Instructions that show commands without embedded real secrets
- Sanitized n8n workflow exports **only after manual review**

## Never commit

- OpenAI API keys, GitHub tokens, Discord webhook endpoints, OAuth secrets or passwords
- `.env` files, real `n8n` credentials exports or n8n's encryption key
- Real internal IPs, private hostnames, internal dashboards or identifiable workspace details
- Unredacted workflow JSON: nodes may include webhook paths, authentication headers, example execution data and proprietary URLs
- Local n8n volume databases and backups

## Before each push

1. Run `git status --short` and inspect changed file paths.
2. Review `git diff --cached` and search for token prefixes, URLs and credentials **without publishing the matching secrets**.
3. Consider automated secret scanning (e.g. Gitleaks) before committing.
4. Check uploaded screenshots for secret values and private data.
5. Verify that `.gitignore` covers runtime files. Note: ignored rules do **not** protect files already tracked.
6. Review exported workflow content and remove sensitive execution/test data; placeholders alone are not sufficient if actual secrets remain elsewhere.

## If a secret is accidentally pushed

**Immediately revoke or rotate it** at the provider. Removing it from the latest commit is not enough because previous Git history and caches may retain it. Remove it from history when appropriate, review access logs and enable GitHub repository secret scanning / push protection when available.

## Disclosure

Report a suspected credential leak privately to the repository owner. Do not post the secret in a public issue or pull request.

## Scope of documentation

The guides describe the intended GEOINTEL architecture; they do not contain a live, verified n8n export or production authentication configuration.
