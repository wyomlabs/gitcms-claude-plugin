---
name: gitcms-search-opportunities
description: "Use when someone asks what to write or update next on a GitCMS site, why a page is losing search traffic, which queries almost rank on page one, why a page gets few clicks, which pages compete with each other, what topics are missing, or whether published changes helped in Google or Bing."
---

# Find search opportunities in GitCMS

`gitcms search` reads Google Search Console or Bing Webmaster Tools, whichever the site has connected. Call `open_site` first unless its guide is already in this conversation; the guide says what is connected. If nothing is, say so and tell the person a workspace owner or admin can connect it in GitCMS. Never guess search numbers.

These commands only read, so they run in the connector's `bash` (where `--json` can be piped to `jq`) or in the `gitcms` tool.

## 1. Find the work

Start with `gitcms search next /sites/example.com/`. It ranks pages and new topics, each with its evidence, one suggested action and the estimated clicks a month it could gain. It already leaves out pages being worked on or changed recently, so don't bring those back.

| To answer | Run |
| --- | --- |
| How is the site or a collection doing? | `gitcms search site <site or collection path>` |
| Which entries of a collection are losing clicks? | `gitcms search pages <collection path> --sort decline` |
| What does one page rank for? | `gitcms search page <entry path or page URL>` |
| Which single searches are worth acting on? | `gitcms search opportunities <site or collection path> --kind all` |
| Did published changes help? | `gitcms search results <site or entry path>` |

`search opportunities` needs a `--kind`:

| Kind | What it finds | Usual action |
| --- | --- | --- |
| `striking_distance` | Searches where the best entry ranks 4 to 20 | Expand that entry |
| `low_ctr` | Shown often, clicked less than usual for its position | Rewrite the title and description |
| `declining` | Losing clicks | Refresh the entry |
| `cannibalization` | Several entries compete for one search | Merge them or set them apart |
| `uncovered_queries` | Searches nothing ranks well for | Expand the weak page it names, or write a new entry |
| `questions` | Question searches and very long ones | Add a direct answer |

For filters, periods and limits, run `gitcms search --help`.

## 2. Check before proposing

- Read the entry, and run `gitcms search page` on it.
- If a page gets no searches, run `gitcms index <entry path>`. A page that isn't indexed needs its indexing fixed, not new wording.
- Run `gitcms task list <site path>` so you don't propose work that already has a task.

## 3. Propose content tasks

Give a short ranked list. For each item: the page or topic, the search, the numbers with their source and period, and the change you suggest. Ask which ones to go ahead with.

For each one they pick, on a review site, run `gitcms task new <site path> "<title>" --brief "<search, numbers, period, intended change>"`. One task per page. If they want it on the content calendar, set its target date with `gitcms task plan <task folder> <YYYY-MM-DD>`. Then draft it with the gitcms-content-workflow skill. A direct site has no tasks, so agree on the change and make it there.

## 4. Check what it did

Once a change has been live for about a month, run `gitcms search results <site or entry path>`. It compares the page's clicks in the 28 days after with the 28 before, next to how the rest of the site moved. If it is still measuring, say which day to ask again. This needs Google data; Bing has none.

## Read the numbers honestly

- Use one source at a time (`--source google` or `--source bing`) and never add their numbers together.
- The newest days aren't final. Don't call a drop on those days a decline.
- Rare searches are left out, so rows add up to less than the totals.
- Estimated clicks are estimates. Say so when you quote them.
- Never promise rankings or traffic.
- Results show what happened after a change, not because of it. Report losses as plainly as gains.
