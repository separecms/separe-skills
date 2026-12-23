# Separe skills

Agent skills for building websites and plugins on [Separe](https://github.com/separecms/separe), the self-hosted content platform and headless CMS that works like Sanity. They use the open [Agent Skills](https://agentskills.io) format, so Claude Code, Cursor, Codex and other coding agents can load them.

> [!IMPORTANT]
> **Do not edit this repository.** It is generated from [`skills/`](https://github.com/separecms/separe/tree/v0.250.0/skills) in [separecms/separe](https://github.com/separecms/separe) by `scripts/publish-skills.mjs` at every Separe release, and every change made here is overwritten. Open issues and pull requests in the main repository.

## Install

```bash
npx skills add separecms/separe-skills                              # pick skills and agents interactively
npx skills add separecms/separe-skills --skill separe-best-practices # one skill
npx skills add separecms/separe-skills@v0.250.0                     # pinned to a Separe version
```

In a repository that already depends on the `separe` package, the CLI installs the same skills without network access, matching the installed version:

```bash
npx separe agents skills                      # from the package, into .claude/skills
npx separe agents                             # the skills and the Separe MCP server for the coding agents
```

## Plugin (Claude Code, Cursor, Codex)

This repository is also a plugin with the skills, slash commands and the Separe MCP server, like Sanity's agent toolkit:

```text
/plugin marketplace add separecms/separe-skills
/plugin install separe@separe-skills
```

Commands: `/separe-deploy-schema`, `/separe-review`, `/separe-typegen`, `/separe`. The MCP server is your own Separe instance: set `SEPARE_MCP_URL` (default `http://localhost:4400/mcp`) before starting the agent, or run `npx separe agents mcp --url <your server>`, which adds it to Claude Code, Cursor, VS Code, Codex and others with OAuth. Cursor reads `.cursor-plugin/`, Codex `.codex-plugin/`.

## Skills

These are **client skills**: for a coding agent working in a website or plugin repository. They need no MCP connection; where they reach the Separe server (a schema deploy, a webhook test), they use the `separe` CLI or HTTP with a token the user provides.

| Skill | Use it for |
|---|---|
| [`separe-best-practices`](skills/separe-best-practices/SKILL.md) | Separe development best practices for a website, app or plugin repository. |
| [`separe-content-modeling`](skills/separe-content-modeling/SKILL.md) | Design or review a Separe content model the structured-content way. |
| [`separe-migration`](skills/separe-migration/SKILL.md) | Plan and run a content migration into Separe CMS from WordPress (ACF field groups with separe-server migration import-acf, posts over the WP REST API), from Sanity (dataset export archives imported as they are), from Markdown or MDX files with frontmatter, from Notion (a Markdown and CSV export, or the Notion API), and from other CMSes (Contentful, Strapi, Webflow, Drupal, HTML, CSV). |

Agents connected to a Separe server over MCP (editing content, administration, translations, media, automations) get the **server skills** from the server itself, as MCP resources `separe://skill/<name>` and at `GET /v1/skills`. They are not mirrored here.

## Version compatibility

Tags follow Separe: `v0.250.0` here is generated from Separe `v0.250.0`. This version of the skills targets the `separe` package `>=0.90.0 <0.251.0`; each `SKILL.md` states its own range in `metadata.separe-version`, and its documentation links point at the docs of the same version. Install the tag that matches your `separe` version (`npx separe agents skills --from github` does that for you). `skills.json` lists the skills with their ranges for tools.

## Links

- [Separe](https://github.com/separecms/separe): the server, Studio, SDK, CLI, first-party plugins and the server skills.
- [Ecosystem](https://github.com/separecms/separe/blob/v0.250.0/docs/getting-started/ecosystem.md): which repository, package, skill and agent surface to use.
- [Connect an agent](https://github.com/separecms/separe/blob/v0.250.0/docs/getting-started/connect-an-agent.md): MCP and the skills.

## Support and contact

- Bugs and ideas: [open an issue](https://github.com/separecms/separe/issues/new/choose) in separecms/separe, where the skills are written.
- Questions and feedback: [separe@separe.dev](mailto:separe@separe.dev).
- News and releases: [@separecms on X](https://x.com/separecms).

## License

[MIT](LICENSE) © 2026 Jan Horecny
