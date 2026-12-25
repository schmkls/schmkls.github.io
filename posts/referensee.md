# Referensee

See where your news comes from — and how others see it

## Why it could work

Social media and video platforms are now the world's biggest news source: 54%, ahead of TV and news sites. Among 18–24s, 52% say social platforms and AI chatbots are their main route to news. Trust in news is at its lowest since tracking began ([Reuters Institute, 2026](https://reutersinstitute.politics.ox.ac.uk/digital-news-report/2026/dnr-executive-summary)).

A news item reaches you at the end of a chain: someone reports or films an event, others quote and reframe it, and one version lands in your feed. Posts and articles often point to their sources, but checking what each source says, how the information was first gathered, and what was added or changed along the way takes too long to do by hand. AI makes it cheap to fill feeds with content that shapes opinion, and unlike a journalist, it does not cite its sources.

## What it does

For a single article or post, Referensee would show where its information came from and how other sources tell the same story.

The main view puts one post or article in focus with its connections as smaller cards around it: its sources above, later posts and articles that use it below, and other coverage of the same story to the side.

- **Sources:** traced recursively, each a card with title, date and author. Each link to a source is labeled with the claim it backs and what the source says about that claim, so a citation that only partly supports a statement, or says something else, shows up.
- **Unsupported claims:** statements in the piece that no cited source backs.
- **Later use:** posts and articles that cite, quote or reshare the piece with their own framing.
- **Other coverage:** other versions of the story, each with a one-line summary of what it reports differently, grouped by what they claim rather than by a left–right label.
- **Claim filters:** the contested points of a story become checkboxes. Checking one re-sorts the coverage by stance on that claim. Examples: "Argues Roony Bardghji should have been selected for the national team", "Was less critical of Miljödata's handling of the leak".

You can paste a link to any post or article, or browse a feed from a source such as NY Times, Al Jazeera, an X profile, or an Instagram profile or hashtag, and open the same view from any item.

It would start as a standalone web app. A browser extension that shows the same view on X and news sites could come later.

![Referensee's 'sections' view of a tabloid article: its claims sorted into supports, partial, differs and no source found, each linked to the original source.](referensee/sections.png)

*Mockup*

![Referensee's 'lines' view: the article at the bottom, with lines labelled supports, partial, differs or no source found tracing each claim up to the sources it came from, and how other outlets tell the story on the right.](referensee/lines.png)

*Mockup*

## How it could be built

With a scraping and AI pipeline.

**Data.** News first: article text from readability parsers, RSS for feeds, and [GDELT](https://blog.gdeltproject.org/), which is free, global, updated every 15 minutes, and already tracks a story across outlets. The [X API is costly](https://postproxy.dev/blog/x-api-pricing-2026/) (pay-per-use since 2026, no free tier), which is the main reason X, Instagram and Reddit would come later.

**Pipeline**, for each article:

1. **Claim extraction:** isolate atomic, verifiable statements. This finds the claims with no source.
2. **Provenance linking:** news articles rarely cite explicitly, so each claim's likely origin is inferred with embedding similarity and near-duplicate detection over earlier articles, ordered in time. The academic [NewsDeps](https://arxiv.org/pdf/1909.10266) prototype does this.
3. **Stance detection:** classify how other coverage treats each claim (supports, refutes, differs). This feeds the other coverage, the claim filters and the labels on source links.
4. **Clustering and summarization:** group articles on the same event and write the one-line summaries of what each reports differently.

Current LLMs do claim detection, evidence ranking and stance detection together, which keeps the cost down.

**MVP.** You would paste a news article URL. Referensee would extract its claims and likely source articles, draw the source tree with labeled links, flag unsupported statements, and show a few other-coverage links with one-line stance summaries. Later: the full recursive graph of reshares, live social feeds, and X and Instagram.

## Competitors

[Ground News](https://ground.news/about) is the closest product. It aggregates 50,000+ sources and tags each story with a left/center/right split. But it:

- rates bias per publication, not per article: a careful story in a partisan outlet gets the outlet's label ([CJR](https://www.cjr.org/analysis/the-business-of-balance-ground-news.php));
- uses a fixed left–right axis that is US-centric and conflates political balance with truth;
- shows nothing about how information traveled.

Research tools already trace provenance (NewsDeps, [Hoaxy](https://news.iu.edu/stories/features/expose-the-truth/index.html), GDELT), but none is a consumer product. Referensee would combine provenance and contrasting perspectives, per article, without a fixed political axis.
