---
description: Start here with Separe - what the plugin gives you, how to connect to a Separe server, and what to do next.
---

# Separe

Separe is a self-hosted headless CMS that works like Sanity: the schema is code (`separe.config.ts` with `defineType` and `defineField`), content is queried with GROQ, editors use the Studio, and agents use the MCP server. This plugin brings the Separe skills, these commands and the Separe MCP server.

## 1. Connect

Ask the user for the address of their Separe server if you do not know it (the Studio runs at `<url>/admin/`). Then, in the website repository:

```bash
npx separe login --url <url>          # browser sign-in; the user approves the project on the consent screen
npx separe whoami                     # who you are, your projects, your permissions
npx separe agents mcp --url <url>     # add <url>/mcp to the coding agents on this machine (OAuth, no token)
npx separe doctor                     # health, versions, project, a test query
```

The plugin's MCP server reads its address from `SEPARE_MCP_URL` (default `http://localhost:4400/mcp`); `npx separe agents mcp --url <url>` is the reliable way to point an agent at another server. Over MCP, start with the `whoami` and `get_project_context` tools; `search_docs` and `read_docs` search and read the Separe documentation of that server.

## 2. Pick the skill

- `separe-best-practices`: Separe development best practices for a website, app or plugin repository.
- `separe-content-modeling`: Design or review a Separe content model the structured-content way.
- `separe-migration`: Plan and run a content migration into Separe CMS from WordPress (ACF field groups with separe-server migration import-acf, posts over the WP REST API), from Sanity (dataset export archives imported as they are), from Markdown or MDX files with frontmatter, from Notion (a Markdown and CSV export, or the Notion API), and from other CMSes (Contentful, Strapi, Webflow, Drupal, HTML, CSV).

Load the one that matches the task, then only the reference files its Quick Reference points you to.

## 3. Common next steps

- Model content: edit `separe.config.ts`, then `/separe-deploy-schema`.
- Types for the website: `/separe-typegen`.
- Review an existing integration: `/separe-review`.
- Agent quickstart, written for you: `docs/getting-started/ai-coding-agents.md` on the server's docs (or `read_docs` over MCP).
