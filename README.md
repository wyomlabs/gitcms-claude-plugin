# GitCMS plugin for Claude

GitCMS is the agent-first CMS for custom-coded and AI-built websites (Astro, Next.js, Hugo and similar) whose content lives as Markdown, MDX, JSON or YAML files in a GitHub repository. Content stays in your repository, and every published change is a commit.

This plugin connects Claude to GitCMS and teaches it your editorial workflow: pick up an idea, draft it, send it for review, and publish it once you agree.

## What it does

The plugin includes the GitCMS connector and four skills:

| Skill | What Claude does with it |
| --- | --- |
| `gitcms-content-workflow` | Reads your site's guide and editorial rules, drafts inside a content task, checks the result, submits it for review and answers reviewers' comments |
| `gitcms-publish-and-schedule` | Shows exactly what would go live, then publishes or schedules it after you confirm |
| `gitcms-search-opportunities` | Uses Google Search Console or Bing Webmaster Tools data to find pages worth improving and topics worth writing, then proposes content tasks |
| `gitcms-media` | Finds and previews images, and gives you a link to upload new ones |

## How to use it

You need a GitCMS workspace with a website whose content is in a GitHub repository. The [documentation](https://gitcms.dev/docs) explains how to set one up.

1. Install the plugin.
2. Open the plugin's **Connectors** tab and connect **GitCMS**.
3. Sign in to GitCMS in the window that opens and approve access.
4. Ask for what you need in plain language.

In Claude Code, run `/mcp`, choose the GitCMS server and sign in. If you already use the GitCMS connector, the skills work with that one.

Some prompts to start with:

- "Open example.com in GitCMS and draft a post about our spring release."
- "Which content tasks are waiting for review?"
- "Fix what the reviewer asked for on the onboarding guide, then resubmit it."
- "What should we update next, based on our search data?"
- "Schedule the launch post for Monday at 9:00 Berlin time."
- "Find a cover image for this post in our media library."

Search prompts need Google Search Console or Bing Webmaster Tools connected in GitCMS.

## Good to know

- GitCMS works with GitHub repositories only.
- GitCMS does not host your website. Your own host builds and serves it from your repository.
- The skills tell Claude to ask before publishing, unless you have told it that it may publish without asking.
- On sites set up to publish directly, without review, every saved change goes live at once.
- Claude can do only what your GitCMS account allows on each site.

## Data

When you use this plugin, site content, task data and search data move between Claude and GitCMS through `mcp.gitcms.dev`. That service accesses the GitHub repository you connected to GitCMS, to read your content and to save the changes you ask for. You sign in with OAuth, and can disconnect GitCMS from Claude at any time.

The plugin itself stores nothing and runs no scripts. It contains only Markdown and JSON files, with no keys or tokens.

Read the [GitCMS privacy policy](https://gitcms.dev/privacy).

## Support

- Website: [gitcms.dev](https://gitcms.dev)
- Documentation: [gitcms.dev/docs](https://gitcms.dev/docs)
- Email: [help@gitcms.dev](mailto:help@gitcms.dev)

Made by Waishnav Deore / [GitCMS](https://gitcms.dev). Released under the [MIT License](LICENSE).
