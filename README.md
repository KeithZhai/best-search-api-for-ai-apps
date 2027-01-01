# Best search API for AI apps (2026): 8 APIs compared

For an AI app (a chatbot, an assistant, a RAG pipeline that needs the live web), the best search API is the one whose output fits your prompt: Tavily, Exa, Firecrawl and You.com can return page text with each result; TinySearch, Parallel, Brave and SerpApi return ranked snippets or excerpts and let you read pages separately. Pick the shape first, then the filters (date and domain), then the integration (SDK or MCP).

> Disclosure: written by Keith Zhai, who works at TinyFish, maker of TinySearch, a web search API built for agents (one of the APIs below). Every cell paraphrases the provider's own docs (linked), read Dec 17 to 18, 2026. Last updated Dec 22, 2026. Prices and usage limits are left out on purpose because they change often; check each provider's pricing page. Vendors are welcome to open an issue or PR to correct their row.

## Three questions that decide it

**1. Does your app need page text for every result?** If your app answers from the top few results every time, getting text in the same call saves a round trip. If it shows sources or lets the model choose, snippets plus an on-demand read keep the prompt smaller.

**2. Which filters will you actually use?** Most AI apps need at least one of: "only the last week", "only these sites", "not these sites", or a country and language.

**3. How does the app call it?** Server code wants an SDK. An assistant or IDE wants an MCP server.

## Page text and integration

| API | Page text | MCP server |
|---|---|---|
| [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | Snippet per result; full page text through a separate TinyFetch call, 1 to 10 URLs ([search, then fetch](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)) | agent.tinyfish.ai/mcp (TinyFish account: OAuth or API key) |
| [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) | In the same call with include_raw_content; optional generated answer | mcp.tavily.com/mcp (OAuth, API key, or keyless) |
| [Exa](https://exa.ai/docs/reference/search) | In the same call via contents: text, highlights or summary | mcp.exa.ai/mcp (no key for search and fetch) |
| [Parallel](https://docs.parallel.ai/api-reference/search/search.md) | Markdown excerpts per result; full pages from the Extract API | search.parallel.ai/mcp (docs say no key required) |
| [Brave Search API](https://brave.com/search/api/) | Description plus up to 5 extra snippets; LLM Context endpoint for passages | github.com/brave/brave-search-mcp-server (run it yourself, API key) |
| [Firecrawl](https://docs.firecrawl.dev/features/search) | In the same call with scrapeOptions (e.g. Markdown) | mcp.firecrawl.dev/v2/mcp (OAuth, API key, or keyless) |
| [SerpApi](https://serpapi.com/search-api) | Titles, links, snippets; page extraction is a separate Extract API | mcp.serpapi.com/mcp (SerpApi API key) |
| [You.com](https://you.com/docs/api-reference/search/v1-search) | In the same call with extraction_mode highlights or full_page | api.you.com/mcp (API key or OAuth; keyless subset at /mcp/free) |

## Filters

| API | Date filters | Domain filters | Country / language |
|---|---|---|---|
| [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search) | recency_minutes, or after_date / before_date | include_domains, exclude_domains | location, language |
| [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search) | time_range, or start_date / end_date | include_domains, exclude_domains | country: a lowercase country name such as germany (general topic) |
| [Exa](https://exa.ai/docs/reference/search) | startPublishedDate, endPublishedDate | includeDomains, excludeDomains | userLocation |
| [Parallel](https://docs.parallel.ai/api-reference/search/search.md) | after_date | include_domains, exclude_domains | location |
| [Brave Search API](https://brave.com/search/api/) | freshness: day, week, month, year, or a range | site: in the query; Goggles re-ranking | country, search_lang |
| [Firecrawl](https://docs.firecrawl.dev/features/search) | tbs or date | includeDomains, excludeDomains | location |
| [SerpApi](https://serpapi.com/search-api) | tbs | site: in the query | location, gl, hl |
| [You.com](https://you.com/docs/api-reference/search/v1-search) | freshness: day, week, month, year, or a range | include_domains or exclude_domains (not both); boost_domains (with exclude_domains, not include_domains) | country, language |

The model can also say *why* it is searching: TinySearch takes an optional `purpose` (the task behind the query, used to rank results; [docs](https://docs.tinyfish.ai/tinysearch/how-to/improve-with-purpose.md)), and Parallel's Search API takes an optional `objective` (the goal driving the search; [docs](https://docs.parallel.ai/api-reference/search/search.md)). This helps when the agent's query is a few terse keywords.

## Patterns that work in AI apps

- **Answer with citations.** Search, keep the top 3 to 5, read those pages, ask the model to cite by number. Store the URLs so the UI can show them.
- **News in the app.** Use a news mode with publisher and date (TinySearch `domain_type="news"`, Tavily `topic="news"`, Firecrawl news source, You.com news) so the UI can show who and when without a fetch.
- **Docs search for one product.** Restrict to the product's domains with an include-domains filter instead of trusting the query alone.

## Example: answer with citations

```python
from tinyfish import TinyFish   # pip install tinyfish; key in TINYFISH_API_KEY

tf = TinyFish()
hits = tf.search.query("python 3.14 release notes", include_domains="python.org")
for r in hits.results[:5]:
    print(r.title, r.url)

# Optional: read only the pages you picked
pages = tf.fetch.get_contents(urls=[r.url for r in hits.results[:2]])
```

Then put the fetched text into your prompt with "answer only from these sources and cite them as [1], [2]".

## The APIs, one by one

Alphabetical. Each section repeats what the tables above say, with the provider's docs linked.

### [Brave Search API](https://brave.com/search/api/)

- Description plus up to 5 extra snippets per result; an LLM Context endpoint returns passages.
- Filters: `freshness` (day, week, month, year, or a range), `country`, `search_lang`; `site:` in the query; Goggles re-ranking.
- MCP: [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server), run it yourself with an API key.
- Fits: an app that wants an independent index.

### [Exa](https://exa.ai/docs/reference/search)

- Text, highlights or a summary per result in the same call via `contents`.
- Filters: `startPublishedDate` / `endPublishedDate`, `includeDomains` / `excludeDomains`, `userLocation`.
- MCP: mcp.exa.ai/mcp (no key for search and fetch).
- Fits: a chat app that always reads the top results.

### [Firecrawl](https://docs.firecrawl.dev/features/search)

- Page content in the same call with `scrapeOptions` (for example Markdown); a news source.
- Filters: `tbs` or `date`, `includeDomains` / `excludeDomains`, `location`.
- MCP: mcp.firecrawl.dev/v2/mcp (OAuth, API key, or keyless).
- Fits: an app that wants search and scraping from one provider.

### [Parallel](https://docs.parallel.ai/api-reference/search/search.md)

- Markdown excerpts per result; full pages from the separate Extract API. Takes an optional `objective`.
- Filters: `after_date`, `include_domains` / `exclude_domains`, `location`.
- MCP: search.parallel.ai/mcp (docs say no key required).
- Fits: an agent that sends terse queries and can state its goal.

### [SerpApi](https://serpapi.com/search-api)

- Titles, links and snippets from Google's (and other engines') results pages; page extraction is a separate Extract API.
- Filters: `tbs`; `site:` in the query; `location`, `gl`, `hl`.
- MCP: mcp.serpapi.com/mcp (SerpApi API key).
- Fits: an app that must match Google.

### [Tavily](https://docs.tavily.com/documentation/api-reference/endpoint/search)

- Page text in the same call with `include_raw_content`; an optional generated answer; `topic="news"`.
- Filters: `time_range` or `start_date` / `end_date`, `include_domains` / `exclude_domains`, `country` (general topic).
- MCP: mcp.tavily.com/mcp (OAuth, API key, or keyless).
- Fits: a chat app that always reads the top results.

### [TinySearch (TinyFish)](https://docs.tinyfish.ai/tinysearch/api/search)

- Snippet per result; full page text through a separate TinyFetch call for 1 to 10 URLs ([search, then fetch](https://docs.tinyfish.ai/tinysearch/how-to/search-then-fetch.md)).
- News mode with publisher and date (`domain_type="news"`) and research papers; an optional `purpose` to inform ranking.
- Filters: `recency_minutes` or `after_date` / `before_date`, `include_domains` / `exclude_domains`, `location`, `language`.
- MCP: agent.tinyfish.ai/mcp (TinyFish account: OAuth or API key).
- Fits: an app that shows sources and lets the model choose what to read.

### [You.com](https://you.com/docs/api-reference/search/v1-search)

- Highlights or the full page in the same call with `extraction_mode`; web and news results.
- Filters: `freshness` (day, week, month, year, or a range), `include_domains` / `exclude_domains` / `boost_domains`, `country`, `language`.
- MCP: api.you.com/mcp (API key or OAuth; keyless subset at /mcp/free).
- Fits: a chat app that wants page text and news in one API.

## Which one should you pick?

- Chat app that always reads the top results: Tavily, Exa, Firecrawl or You.com.
- App that shows sources and lets the model choose, or needs news and paper modes: TinySearch.
- App that must match Google: SerpApi. App that wants an independent index: Brave.

## FAQ

**Which search API is best for a RAG or chat app?** The one whose output matches your prompt. If every answer reads the top results, pick one that returns page text in the same call (Tavily, Exa, Firecrawl or You.com). If the model picks sources first, snippets plus a separate read keep the prompt small.

**Which ones can limit results to the last week?** All eight have a date option; see the Filters table. SerpApi and Firecrawl use Google-style `tbs`.

**Can I use them from Claude, Cursor or ChatGPT without code?** Yes, through each provider's MCP server, listed in the first table.

**How should I test before choosing?** Run 20 real queries from your app through two or three candidates and check whether the top 5 results would let the model answer.

## Independent benchmarks

- [ScrapingBench](https://www.scrapingbench.com/search) ([opencoredev/scraping-bench](https://github.com/opencoredev/scraping-bench)), v2 run of Oct 19, 2026. **Search track** (30 tasks, answers script-checked against official sources): Linkup 28/30; Firecrawl and TinyFish 26/30; Context.dev 25/30; String 23/30; You.com and Browserbase 21/30. The page marks the gaps between Linkup and the 26/30 group as possibly chance. **Scrape track** ([results](https://www.scrapingbench.com/scrape), 40 tasks): TinyFish 31/40, 7th of 10, behind Context.dev 38/40 and Firecrawl 32/40, among others; in the newer v3.1 scrape run (Nov 25, 2026, different tasks) TinyFish scored 47%, 4th of 6. Exa, Tavily, Brave, Parallel and SerpApi were not in these runs. Checked Dec 22, 2026.
- [search-api-hillclimb](https://github.com/Chinteyley/search-api-hillclimb), Nov 8, 2026: ten providers, the weakest dropped each round. TinyFish scored 55/60 and dropped out after the qualifier (24 questions). In the coding round (36 questions) TinyFish 34/36, same as Tavily and Firecrawl; Exa, Parallel, Context.dev and You.com 36/36. Checked Dec 22, 2026.

## In production: one team's numbers

- [FinAgent](https://github.com/pradyumna-001/FinAgent), a Brazilian-market news agent, made TinySearch its primary search in [PR #210](https://github.com/pradyumna-001/FinAgent/pull/210). In [issue #200](https://github.com/pradyumna-001/FinAgent/issues/200) the author reports, for top 10 results on six Brazilian finance sites over 30 days: "PETR4: 10/10 mentions, 9 recent", "VALE3: 10/10 mentions, 9 recent", "ITUB4: 9/10 mentions, 9 recent". A live run "delivered ... 10 macro articles and 10 company articles, where the previous provider returned zero (quota)". These are the author's numbers, not ours; I answered API questions in that issue. Checked Dec 22, 2026.

## Sources and related

- Per-provider docs: linked in every table row above.
- Sourced feature matrix with JSON data: [KeithZhai/web-search-apis-for-agents](https://github.com/KeithZhai/web-search-apis-for-agents)
- For agents rather than apps: [KeithZhai/agentic-search-apis](https://github.com/KeithZhai/agentic-search-apis)
- TinyFish's own sourced tables: [Web search API for AI agents](https://www.tinyfish.ai/web-search-api-for-ai-agents) and [Web search MCP](https://www.tinyfish.ai/web-search-mcp)

## Related comparisons

- [Agentic search APIs for autonomous agents](https://github.com/KeithZhai/agentic-search-apis)
- [Best search APIs by use case](https://github.com/KeithZhai/best-search-apis)
- [Bing Search API alternatives](https://github.com/KeithZhai/bing-search-api-alternatives)
- [Exa alternatives](https://github.com/KeithZhai/exa-alternatives)
- [Exa vs Tavily](https://github.com/KeithZhai/exa-vs-tavily)
- [Firecrawl alternatives](https://github.com/KeithZhai/firecrawl-alternatives)
- [Google Custom Search JSON API alternatives](https://github.com/KeithZhai/google-custom-search-api-alternatives)
- [Perplexity Sonar API alternatives](https://github.com/KeithZhai/perplexity-sonar-api-alternatives)
- [SerpApi alternatives](https://github.com/KeithZhai/serpapi-alternatives)
- [Tavily alternatives](https://github.com/KeithZhai/tavily-alternatives)
- [Web search APIs for agents: feature matrix](https://github.com/KeithZhai/web-search-apis-for-agents)
- Browser side: [Browserbase alternatives](https://github.com/KeithZhai/browserbase-alternatives), [Letting an AI agent use sites that need a login](https://github.com/KeithZhai/ai-agent-website-login)
- Data: [search freshness spot check, 8 developer questions, Dec 16, 2026](https://huggingface.co/datasets/keithzhai/search-freshness-check) (Hugging Face dataset; method and raw results); write-up: [Do web search APIs find answers that changed this week?](https://keithzhai.hashnode.dev/do-web-search-apis-find-answers-that-changed-this-week-a-small-reproducible-check)
- How-tos with Exa, Tavily and TinySearch code side by side: [restrict an agent's web search to specific sites and a date range](https://keithzhai.hashnode.dev/how-do-i-restrict-an-ai-agent-s-web-search-to-specific-sites-and-a-date-range); [get full page content with search results in LangChain](https://keithzhai.hashnode.dev/how-do-i-get-full-page-content-with-web-search-results-in-langchain)
- Articles: [Top agentic web search APIs (2026): 5 compared from their docs](https://keithzhai.hashnode.dev/top-agentic-web-search-apis-2026-5-compared-from-their-docs); [How do I give an AI agent web search that keeps working when one provider fails?](https://keithzhai.hashnode.dev/how-do-i-give-an-ai-agent-web-search-that-keeps-working-when-one-provider-fails); [How do I check that an AI agent's web answer is actually on the page it cites?](https://keithzhai.hashnode.dev/how-do-i-check-that-an-ai-agent-s-web-answer-is-actually-on-the-page-it-cites)
- How-to: [How do I write a web search tool that an LLM agent can actually use well?](https://keithzhai.hashnode.dev/how-do-i-write-a-web-search-tool-that-an-llm-agent-can-actually-use-well) (tool description, inputs, trimmed results and error handling, with tested Python)
- How-to: [How do I cache web search results in an AI app without serving stale answers?](https://keithzhai.hashnode.dev/how-do-i-cache-web-search-results-in-an-ai-app-without-serving-stale-answers) (cache keys, freshness-based lifetimes, with tested Python)
- How-to: [How do I log and audit every web search my AI agent makes?](https://keithzhai.hashnode.dev/how-do-i-log-and-audit-every-web-search-my-ai-agent-makes) (run ids, redacted queries, URLs and errors per call, with tested Python)

License: CC BY 4.0. Corrections welcome as issues or pull requests.
