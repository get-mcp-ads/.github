<div align="center">

# getmcpads

### Your advertising work, inside your AI assistant.

Analyze performance. Review creatives. Export reports. Prepare campaigns.

[Website](https://www.getmcpads.com) · [Open-source engine](https://github.com/get-mcp-ads/engine) · [Watch the film](https://www.getmcpads.com/home/film/get-mcp-ads-brand-film-1080p.mp4) · [Documentation](https://www.getmcpads.com/docs) · [Explore the sources](https://www.getmcpads.com/tools)

[![Watch getmcpads: every ad account in one conversation with your AI assistant](https://www.getmcpads.com/home/film/brand-film-poster-promise.webp)](https://www.getmcpads.com/home/film/get-mcp-ads-brand-film-1080p.mp4)

</div>

## The open-source engine

<a href="https://github.com/get-mcp-ads/engine">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/get-mcp-ads/engine/main/.github/assets/banner-dark.png">
    <img alt="Get MCP Ads Engine: your ad accounts, in your AI assistant" src="https://raw.githubusercontent.com/get-mcp-ads/engine/main/.github/assets/banner-light.png" width="100%">
  </picture>
</a>

[**get-mcp-ads/engine**](https://github.com/get-mcp-ads/engine) is the full Get MCP Ads engine, open source under AGPL-3.0. One MCP server for 17 platforms, with **824 platform tools and 121 workflow tools**: campaign launcher, media plans, creative galleries and reviews, Google Sheets exports, alerts, client memory, teams and one workspace per client. No feature is held back for the cloud.

Run it on your own infrastructure with your Postgres database, your Cloudflare Workers and your own platform apps, or let [Get MCP Ads Cloud](https://www.getmcpads.com) run it for you.

[**View the repository**](https://github.com/get-mcp-ads/engine) · [Self-host it](https://github.com/get-mcp-ads/engine#quick-start) · [Cloud or self-hosted](https://github.com/get-mcp-ads/engine#cloud-or-self-hosted)

## One hosted connection for your advertising work

[getmcpads](https://www.getmcpads.com) connects **16 advertising, measurement, analytics and search sources** to compatible AI assistants through a hosted MCP connection. Media buyers, marketers and agencies can move from a performance question to a creative review, a spreadsheet report or a proposed campaign change in the same conversation.

| What you need to do | How getmcpads helps |
| --- | --- |
| Understand performance | Investigate acquisition costs, compare campaigns and prepare reports across connected accounts. |
| Review creatives | Explore a creative gallery and visual comparisons alongside performance data. |
| Retrieve media | Retrieve supported ad images and videos for inspection and reuse. |
| Keep Google Sheets current | Export supported reports to Google Sheets and schedule automatic refreshes. |
| Prepare ads in bulk | Combine a brief with media from Google Drive, Dropbox or supported conversation attachments to prepare batches of ads. |
| Make campaign changes | Preview supported budget, status, targeting and campaign changes before confirming them. |
| Work across clients | Organize workspaces, select accessible accounts and prepare client reviews. |
| Connect advertising to analytics | Bring GA4, Search Console and Adjust into acquisition, search and app performance analysis. |

**The 16 sources:** Meta Ads, Google Ads, TikTok Ads, Pinterest Ads, X Ads, Snapchat Ads, Amazon Ads, Apple Ads, Microsoft Advertising, Reddit Ads, LinkedIn Ads, ChatGPT Ads, RTB House, Adjust, Google Analytics 4 and Google Search Console.

Capabilities vary by source, account permissions, plan and AI client. See the [source documentation](https://www.getmcpads.com/tools) and [current plans](https://www.getmcpads.com/pricing) for availability. The demo uses staged data.

[**Explore getmcpads**](https://www.getmcpads.com) · [Read the guides](https://www.getmcpads.com/guides)

## Fifteen standalone open-source MCP servers

Prefer a single-platform server you run locally with your own credentials?

<!-- servers:start -->
Our Apache 2.0 packages expose **812 tools: 411 reads and 401 optional writes** across 15 standalone catalogs.

| Server | Read tools | Write tools | Latest release | Package |
| --- | ---: | ---: | --- | --- |
| [Meta Ads](https://github.com/get-mcp-ads/meta-ads-mcp-server) | 60 | 56 | [v2.2.0](https://github.com/get-mcp-ads/meta-ads-mcp-server/releases/tag/v2.2.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/meta-ads-mcp-server) |
| [Google Ads](https://github.com/get-mcp-ads/google-ads-mcp-server) | 36 | 22 | [v2.1.2](https://github.com/get-mcp-ads/google-ads-mcp-server/releases/tag/v2.1.2) · November 8, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/google-ads-mcp-server) |
| [TikTok Ads](https://github.com/get-mcp-ads/tiktok-ads-mcp-server) | 39 | 43 | [v2.2.0](https://github.com/get-mcp-ads/tiktok-ads-mcp-server/releases/tag/v2.2.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/tiktok-ads-mcp-server) |
| [Pinterest Ads](https://github.com/get-mcp-ads/pinterest-ads-mcp-server) | 30 | 34 | [v2.2.0](https://github.com/get-mcp-ads/pinterest-ads-mcp-server/releases/tag/v2.2.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/pinterest-ads-mcp-server) |
| [X Ads](https://github.com/get-mcp-ads/x-ads-mcp-server) | 30 | 26 | [v1.2.0](https://github.com/get-mcp-ads/x-ads-mcp-server/releases/tag/v1.2.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/x-ads-mcp-server) |
| [LinkedIn Ads](https://github.com/get-mcp-ads/linkedin-ads-mcp-server) | 18 | 16 | [v1.1.0](https://github.com/get-mcp-ads/linkedin-ads-mcp-server/releases/tag/v1.1.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/linkedin-ads-mcp-server) |
| [Microsoft Advertising](https://github.com/get-mcp-ads/bing-ads-mcp-server) | 23 | 29 | [v1.1.0](https://github.com/get-mcp-ads/bing-ads-mcp-server/releases/tag/v1.1.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/bing-ads-mcp-server) |
| [Amazon Ads](https://github.com/get-mcp-ads/amazon-ads-mcp-server) | 31 | 77 | [v1.1.0](https://github.com/get-mcp-ads/amazon-ads-mcp-server/releases/tag/v1.1.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/amazon-ads-mcp-server) |
| [Reddit Ads](https://github.com/get-mcp-ads/reddit-ads-mcp-server) | 32 | 25 | [v1.1.0](https://github.com/get-mcp-ads/reddit-ads-mcp-server/releases/tag/v1.1.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/reddit-ads-mcp-server) |
| [Snapchat Ads](https://github.com/get-mcp-ads/snapchat-ads-mcp-server) | 21 | 28 | [v1.1.0](https://github.com/get-mcp-ads/snapchat-ads-mcp-server/releases/tag/v1.1.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/snapchat-ads-mcp-server) |
| [Apple Ads](https://github.com/get-mcp-ads/apple-ads-mcp-server) | 9 | 11 | [v1.0.2](https://github.com/get-mcp-ads/apple-ads-mcp-server/releases/tag/v1.0.2) · November 8, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/apple-ads-mcp-server) |
| [ChatGPT Ads](https://github.com/get-mcp-ads/chatgpt-ads-mcp-server) | 30 | 34 | [v1.1.0](https://github.com/get-mcp-ads/chatgpt-ads-mcp-server/releases/tag/v1.1.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/chatgpt-ads-mcp-server) |
| [Adjust](https://github.com/get-mcp-ads/adjust-mcp-server) | 5 | 0 | [v1.0.3](https://github.com/get-mcp-ads/adjust-mcp-server/releases/tag/v1.0.3) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/adjust-mcp-server) |
| [Google Analytics 4](https://github.com/get-mcp-ads/google-analytics-mcp-server) | 27 | 0 | [v2.1.3](https://github.com/get-mcp-ads/google-analytics-mcp-server/releases/tag/v2.1.3) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/google-analytics-mcp-server) |
| [Google Search Console](https://github.com/get-mcp-ads/google-search-console-mcp-server) | 20 | 0 | [v2.2.0](https://github.com/get-mcp-ads/google-search-console-mcp-server/releases/tag/v2.2.0) · December 10, 2026 | [npm](https://www.npmjs.com/package/@getmcpads/google-search-console-mcp-server) |
<!-- servers:end -->

Each repository includes setup instructions, tool schemas, a changelog, versioned releases and CI on Node 22, 24 and 26. Requires **Node.js 22.23.4, 24.22.1, 26.12.1 or a newer release of those lines**, which carry the October 2026 security fixes, and a compatible stdio MCP client.

```bash
npx -y @getmcpads/meta-ads-mcp-server
```

Advertising write tools are disabled by default. When enabled, they preview a change before a call with explicit confirmation applies it, and new campaigns start paused or as drafts. GA4, Search Console and Adjust are read-only.

The hosted product adds its own interface and workflows, including creative galleries, scheduled exports, cloud media imports and shared workspaces. These are separate from the standalone packages listed above.

## Latest releases

Every release of every server, newest first. This page refreshes itself from the repositories every few hours.

<!-- releases:start -->
| Date | Server | Release |
| --- | --- | --- |
| December 10, 2026 | [Adjust](https://github.com/get-mcp-ads/adjust-mcp-server) | [v1.0.3: Active user metrics](https://github.com/get-mcp-ads/adjust-mcp-server/releases/tag/v1.0.3) |
| December 10, 2026 | [ChatGPT Ads](https://github.com/get-mcp-ads/chatgpt-ads-mcp-server) | [v1.1.0: Reach, cost targets, audiences and status tools](https://github.com/get-mcp-ads/chatgpt-ads-mcp-server/releases/tag/v1.1.0) |
| December 10, 2026 | [Amazon Ads](https://github.com/get-mcp-ads/amazon-ads-mcp-server) | [v1.1.0: KENP reporting and clearer refusals](https://github.com/get-mcp-ads/amazon-ads-mcp-server/releases/tag/v1.1.0) |
| December 10, 2026 | [Snapchat Ads](https://github.com/get-mcp-ads/snapchat-ads-mcp-server) | [v1.1.0: Account stats, deletes and rate limits](https://github.com/get-mcp-ads/snapchat-ads-mcp-server/releases/tag/v1.1.0) |
| December 10, 2026 | [Reddit Ads](https://github.com/get-mcp-ads/reddit-ads-mcp-server) | [v1.1.0: Payment methods, deletes and paging fixes](https://github.com/get-mcp-ads/reddit-ads-mcp-server/releases/tag/v1.1.0) |
| December 10, 2026 | [LinkedIn Ads](https://github.com/get-mcp-ads/linkedin-ads-mcp-server) | [v1.1.0: Activation, video thumbnails and listed targeting facets](https://github.com/get-mcp-ads/linkedin-ads-mcp-server/releases/tag/v1.1.0) |
| December 10, 2026 | [Microsoft Advertising](https://github.com/get-mcp-ads/bing-ads-mcp-server) | [v1.1.0: Deletions, negative keywords, ad extensions and location search](https://github.com/get-mcp-ads/bing-ads-mcp-server/releases/tag/v1.1.0) |
| December 10, 2026 | [X Ads](https://github.com/get-mcp-ads/x-ads-mcp-server) | [v1.2.0: Audiences, deletions, promotable users and conclusive refusals](https://github.com/get-mcp-ads/x-ads-mcp-server/releases/tag/v1.2.0) |
| December 10, 2026 | [Pinterest Ads](https://github.com/get-mcp-ads/pinterest-ads-mcp-server) | [v2.2.0: Keywords, audiences, ad previews and long reports](https://github.com/get-mcp-ads/pinterest-ads-mcp-server/releases/tag/v2.2.0) |
| December 10, 2026 | [Google Analytics 4](https://github.com/get-mcp-ads/google-analytics-mcp-server) | [v2.1.3: Access token renewal](https://github.com/get-mcp-ads/google-analytics-mcp-server/releases/tag/v2.1.3) |
| December 10, 2026 | [Google Search Console](https://github.com/get-mcp-ads/google-search-console-mcp-server) | [v2.2.0: Generative AI performance scope](https://github.com/get-mcp-ads/google-search-console-mcp-server/releases/tag/v2.2.0) |
| December 10, 2026 | [TikTok Ads](https://github.com/get-mcp-ads/tiktok-ads-mcp-server) | [v2.2.0: Smart+ migration, audiences, pixels and faster reports](https://github.com/get-mcp-ads/tiktok-ads-mcp-server/releases/tag/v2.2.0) |
<!-- releases:end -->

The tool totals above apply to the standalone catalogs, not the hosted product.

## Maintained by the Get MCP Ads team

Questions or feedback? Open an issue in the relevant repository or contact [hello@getmcpads.com](mailto:hello@getmcpads.com).

The engine is licensed under AGPL-3.0 and the standalone servers under Apache 2.0. Platform names and trademarks belong to their respective owners. These are independent clients of public APIs and are not affiliated with or endorsed by those platforms.
