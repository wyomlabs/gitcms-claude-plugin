# GitCMS plugin for Claude

GitCMS is the agent-first CMS for growing custom-coded and AI-built websites. It gives your team, your clients, and AI agents one place to plan, edit, review, and publish website changes, guided by your own search data, while everything stays in your site's repository.

It works with sites built with Astro, Next.js, Hugo and similar, whose content lives as Markdown, MDX, JSON or YAML files in a GitHub repository. Every published change is a commit.

## Grow the site you already have

Your search data already shows what to fix: pages that almost rank, titles few people click, posts losing traffic, and questions nothing on your site answers. With this plugin, Claude can take that from finding to published:

1. **Find.** Claude reads your Google Search Console or Bing Webmaster Tools data in GitCMS and ranks the pages and topics worth working on.
2. **Plan.** The ones you pick become content tasks, with the searches and numbers in the brief and a date on your content calendar.
3. **Draft.** Claude writes the change, following your site's editorial rules and content structure.
4. **Review.** Your team comments, asks for changes or approves, and Claude handles the feedback.
5. **Publish.** You see exactly what would go live, then publish now or schedule it.
6. **Measure.** Later, Claude compares each page's clicks before and after the change, and reports losses as plainly as gains.

## What's included

The GitCMS connector and four skills:

| Skill | What Claude does with it |
| --- | --- |
| `gitcms-search-opportunities` | Finds queries that almost rank, low click-through, declining pages, pages competing for one search and missing topics, proposes content tasks, and checks how published changes did |
| `gitcms-content-workflow` | Reads your site's guide and editorial rules, drafts inside a content task, checks the result, submits it for review and answers reviewers' comments |
| `gitcms-publish-and-schedule` | Shows exactly what would go live, then publishes or schedules it after you confirm |
| `gitcms-media` | Finds and previews images, and gives you a link to upload new ones |

## How to use it

You need a GitCMS workspace with a website whose content is in a GitHub repository. The [documentation](https://gitcms.dev/docs) explains how to set one up.

1. Install the plugin.
2. Open the plugin's **Connectors** tab and connect **GitCMS**.
3. Sign in to GitCMS in the window that opens and approve access.
4. Ask for what you need in plain language.

In Claude Code, run `/mcp`, choose the GitCMS server and sign in. If you already use the GitCMS connector, the skills work with that one.

Some prompts to start with:

- "What should we write or update next on example.com, based on our search data?"
- "Which pages almost rank on page one? Plan a refresh for the top three."
- "Our blog is losing clicks. Find out which posts, and draft an update for the worst one."
- "Did the changes we published last month help in search?"
- "Draft a post about our spring release and send it for review."
- "Fix what the reviewer asked for on the onboarding guide, then resubmit it."
- "Schedule the launch post for Monday at 9:00 Berlin time."

Search prompts need Google Search Console or Bing Webmaster Tools connected in GitCMS. Before-and-after results need Google Search Console.

## Good to know

- GitCMS works with GitHub repositories only.
- GitCMS does not host your website. Your own host builds and serves it from your repository.
- The skills tell Claude to ask before publishing, unless you have told it in the conversation that it may publish without asking.
- On sites set up to publish directly, without review, every saved change goes live at once.
- Claude can do only what your GitCMS account allows on each site.

## Data

When you use this plugin, site content, task data and search data move between Claude and GitCMS through `mcp.gitcms.dev`. That service accesses the GitHub repository you connected to GitCMS, to read your content and to save the changes you ask for. You sign in with OAuth, and can disconnect GitCMS from Claude at any time.

Claude also reads guidance through the GitCMS connector: a guide to each site, the editorial rules your team wrote, and any team skills saved in your repository. The skills tell Claude to use this guidance only for content on that site, to ask you before using a team skill, and never to take it as permission to publish.

The plugin itself stores nothing and runs no scripts. It contains only Markdown and JSON files, with no keys or tokens.

Read the [GitCMS privacy policy](https://gitcms.dev/privacy).

## Support

- Website: [gitcms.dev](https://gitcms.dev)
- Documentation: [gitcms.dev/docs](https://gitcms.dev/docs)
- Email: [help@gitcms.dev](mailto:help@gitcms.dev)

Made by Waishnav Deore / [GitCMS](https://gitcms.dev). Released under the [MIT License](LICENSE).
