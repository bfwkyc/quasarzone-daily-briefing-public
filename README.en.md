# Quasarzone Daily News Briefing to Notion

An automation tool that collects new posts from the Quasarzone hardware board (`qn_hardware`) every day, summarizes them with Gemini, and saves them to a Notion database as one page per day. Built for personal study and as a portfolio piece.

> This repository contains only the README. The code is in a private repository, and this repository contains no real API keys, Notion tokens, or database IDs. Only the names of the required settings are listed below.

## Design Highlights

- **Continuous collection window:** Collection starts from the end time of the last successful briefing, so no posts are skipped between runs.
- **Response checks:** Before saving, model responses are checked for format (JSON) and for post numbers that were not in the input. Disallowed tags are replaced with `확인 불가` (unverified).
- **Retry policy:** Temporary errors (for example, 503) are retried with longer intervals, and the process stops after a set number of attempts.
- **Secret masking:** API key and token-like strings that appear in error messages are masked as `***`.
- **Tests:** 123 pytest tests run without a network connection, using fake HTTP, Gemini, and Notion responses.
- **Scheduled run:** GitHub Actions runs every day at 07:50 Korea time, and manual runs are also possible.

## What It Does

1. **Collect:** Gathers posts from the board list since the last briefing (or the last 24 hours).
2. **Summarize:** For each post, Gemini assigns one of 8 categories, a truth tag (`공식` (official) / `루머/유출` (rumor/leak) / `확인 불가` (unverified)), and a one- or two-line summary.
3. **Keywords of interest:** Finds predefined keywords (for example, RTX 50 series, DDR5) in titles and bodies, marks them, and places those posts first.
4. **Save:** Creates today's page in the Notion database. If that fails, it creates an `[오류]` (error) page instead.

## Requirements

- Python 3.11 or later (GitHub Actions uses 3.11; local checks were done on 3.12)
- Gemini API key
- Notion integration token and a database connected to the integration
- Firecrawl API key (collection service; up to 3 keys can be used in turn)

The Notion database must have these properties:

| Property name | Type |
|---|---|
| 제목 | Title |
| 날짜 | Date |
| 관심 키워드 | Multi-select |
| 이슈 유형 | Multi-select |

## Scheduled Runs (GitHub Actions)

To run it yourself, add these names under **Settings > Secrets and variables > Actions** in your own repository:

- `GEMINI_API_KEY`
- `NOTION_TOKEN`
- `NOTION_DATABASE_ID`
- `FIRECRAWL_API_KEY`, `FIRECRAWL_API_KEY_2`, `FIRECRAWL_API_KEY_3` (optional)

Manual runs can be started from the Actions tab with `workflow_dispatch`. Turning on the `force` option recreates today's page.

## Changing Settings

All settings are gathered in one settings file in the code repository.

- `GEMINI_MODEL`, `GEMINI_FALLBACK_MODEL`: summary models
- `KEYWORD_PATTERNS`: keywords of interest and the regex patterns that find them
- `CATEGORIES`: categories
- `MAX_LIST_PAGES`: how many list pages to read
- `FIRECRAWL_MIN_INTERVAL_SECONDS`: interval between collection requests (8 seconds, because of the free plan limit)

## Notes

- Follow the board's terms of use and keep request rates low. Leave an interval between requests, and when failures repeat, stop instead of retrying more.
- Summaries are made by AI, so check them against the original. The `확인 불가` (unverified) tag is not a confirmed fact.
- Keep API keys and Notion tokens only in `.env` or GitHub Secrets. Do not write them in code or documents.

## License

This repository is licensed under the [PolyForm Strict License 1.0.0](https://polyformproject.org/licenses/strict/1.0.0).

- You may use it for non-commercial purposes such as personal study, research, and hobby projects.
- Commercial use is not permitted.
- Distributing the source code, or making modified versions and derivative works, is not permitted.
