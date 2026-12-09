# Reddit Insight Radar

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=flat-square&logo=n8n&logoColor=white) ![Reddit](https://img.shields.io/badge/Reddit-RSS%20source%20unavailable-FF4500?style=flat-square&logo=reddit&logoColor=white) ![Slack](https://img.shields.io/badge/Slack-delivery-4A154B?style=flat-square&logo=slack&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-processing-F7DF1E?style=flat-square&logo=javascript&logoColor=000000)

Reddit Insight Radar is an n8n workflow template for **Reddit Topic Curation**. The search source in this draft is unavailable; its topic configuration, ranking, deduplication, AI context, and Slack delivery stages are retained for reuse after a supported source is implemented.

## Current service limitation

**Reddit discontinued support for its native RSS feeds on November 13, 2026.** Reddit states that RSS feeds outside communities a person moderates have no replacement. The native search feed used by this workflow is therefore no longer a dependable data source. Direct checks on December 9, 2026 returned HTTP 404 and HTTP 429 for native search feeds. See Reddit's [November 2026 moderator update](https://www.reddit.com/r/modnews/comments/1xuj8jp/mod_monthly_your_november_2026_newsletter_is_here/).

This repository currently contains a reusable RSS-based draft, not a working Reddit collector. **Importing it does not restore Reddit access. Do not activate it.** No third-party feed service, scraping, paid API, or replacement source is included. The source choice and implementation are pending validation and approval.

## How the workflow is designed

The workflow preserves the project's original processing sequence:

1. A native n8n Schedule Trigger starts the weekly run.
2. `Configuration` validates the required values and creates one search request for each topic.
3. `Reddit RSS Read`, `Filter Reddit Posts`, and `Normalize Reddit RSS Posts` form the RSS source adapter. Downstream nodes consume topic, title, URL, publication date, text, and source rank rather than RSS-specific fields.
4. Requests are processed sequentially with a delay.
5. Normalized posts are ranked using configured-topic text relevance and the source's result order.
6. Duplicate Reddit URLs are removed within the current run and the top configured number is selected per topic.
7. OpenAI produces a short, data-grounded insight for each selected post.
8. Slack receives the original digest structure with topic sections, post links, publication dates, and insights.

The AI step runs after filtering and ranking. It does not select posts or invent engagement metrics.

## Problem and architecture

Monitoring several Reddit topics manually means repeating searches, screening irrelevant results, comparing overlapping discussions, and preparing a digest. Reddit Insight Radar was built to automate that research pipeline and keep the original discussion as the source of truth.

```text
n8n Schedule Trigger
        |
        v
Configuration -> Build Topic Queue -> Loop through RSS searches
                                         |
                                         v
                            Filter and normalize Reddit posts
                                         |
                                         v
                         Relevance score -> Rank -> Deduplicate
                                         |
                                         v
                         Select top posts for each topic
                                         |
                                         v
                       OpenAI context -> Format -> Slack digest
```

Each topic is queried independently. Topic words in the title receive more weight than matches found only in available post text; source result order is a secondary ranking signal. The workflow deduplicates normalized Reddit URLs across topics for a single execution and processes requests sequentially with a 60-second delay. It does not report Reddit upvotes or comments. If all searches return no items, the digest nodes do not run and Slack receives no empty-results notice.

The original public demonstration used automation and engineering topics. That remains an example of how the template was configured, not a default or required search scope. The public template itself has no configured topics or Slack destination.

![Reddit Insight Radar Slack output](image/slack-output.png)

<p align="center"><em><strong>Figure 1.</strong> Example output from the original automation and engineering research configuration.</em></p>

## Requirements

- An n8n instance with the node versions supported by the imported workflow.
- A future supported search source. The included Reddit RSS source is unavailable; see the limitation above.
- An OpenAI API credential connected to `Message a model`.
- A Slack API credential connected to `Send a message`, with permission to post in the chosen channel.

The exported JSON contains no credential values, credential IDs, Slack channel IDs, instance identifiers, or pinned execution data. Credentials must be assigned in your own n8n instance.

## Import and configure

1. Download [the workflow JSON](workflow/reddit-insight-radar.json) from this repository.
2. In n8n, import the JSON as a new workflow. The import is a separate instance; it does not update another workflow.
3. Open the `Configuration` node.
4. Set the values below, then connect your own credentials in the OpenAI and Slack nodes.
5. Select or enter your Slack channel ID in `slack_channel_id`. The Slack integration must be a member of a private channel.
6. Save the workflow. Keep it inactive; this draft is not operational until a supported source is approved, implemented, and tested.

### Configuration fields

| Field | Purpose | Example |
|---|---|---|
| `topics` | One search topic or phrase per line; comma-separated values are also accepted | `n8n`, `Automation`, `AI Engineering` (one per line) |
| `timeframe` | Reddit search period | `week` |
| `limit` | Maximum feed entries requested per topic (1–100) | `30` |
| `top_per_topic` | Maximum selected posts per topic | `4` |
| `slack_channel_id` | Destination channel ID in your Slack workspace | Set in your own instance |

Leave `topics` and `slack_channel_id` blank in the public template. The workflow stops with a configuration error until both are set. Topics are searched independently; a result need only match one query. Search terms are URL-encoded before they are added to the source URL. At present the URL builder and collector still target Reddit RSS, so configuration alone cannot restore collection.

Change the run frequency in the native `Schedule Trigger` node. Its template setting is weekly on Monday at 09:00; n8n uses the timezone configured for your instance or workflow.

Do not run or activate this draft expecting Reddit results. Its RSS request fails against Reddit's retired search feed, and the workflow stops before scoring or Slack delivery. The Slack formatter and downstream processing remain reusable when a replacement source is selected.

## Processing details

- Candidate relevance is based on configured topic words in the post title and available text, weighted above source result position.
- Reddit links are normalized before cross-topic duplicate removal.
- Up to `top_per_topic` unique posts are selected for each topic.
- AI insights use only the available title, text, date, topic, and source rank.
- No subreddit-specific monitoring, semantic classifier, inclusion/exclusion list, or execution-history deduplication is implemented in this workflow.
- A topic with no results produces no post section. Feed failures stop the execution and appear as an n8n error.

## Technology

| Layer | Technology |
|---|---|
| Workflow and schedule | n8n |
| Search source in the existing draft | Reddit RSS (unavailable) |
| Filtering, scoring, ranking, and deduplication | JavaScript Code nodes |
| Post context | OpenAI API through n8n credentials |
| Delivery | Slack through n8n credentials |

## Repository contents

```text
reddit-insight-radar/
├── workflow/
│   └── reddit-insight-radar.json
├── image/
│   └── slack-output.png
├── .gitignore
├── LICENSE
└── README.md
```

## Security

Use n8n's credential manager for OpenAI and Slack. Do not commit personal topics, channel IDs, credential IDs, access tokens, private server URLs, or production exports. The public JSON is a generic template; configuration changes made in an imported n8n workflow do not sync back to this repository.

The earlier Git history contains operational identifiers from the original export (including workflow credential references and Slack/channel metadata). They are identifiers rather than credential secrets; the current JSON removes them. History was preserved, with no rewrite or force push.

## License

This project is licensed under the [MIT License](LICENSE).
