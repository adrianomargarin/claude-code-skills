# claude-code-skills

[Claude Code](https://docs.claude.com/en/docs/claude-code) skills I use day to day to set up and ship Python/Django projects. The skill content is written in Brazilian Portuguese.

| Skill | What it does |
|---|---|
| [github-workflows](skills/github-workflows) | Generates GitHub Actions workflows from parameterized templates: CI (lint, tests and a coverage badge), Conventional Commits check, versioning with commitizen (`rc` pre-releases and stable releases), Docker images on ghcr.io and a manual SSH deploy that takes the tag as free text, so no PAT is needed. |
| [developer-tools](skills/developer-tools) | Builds landing pages and websites with a Django backend: Jazzmin admin, client dashboard, technical SEO, Docker for development and production (Nginx, Gunicorn, PostgreSQL, Redis, Celery), security hardening, monitoring and optional modules (blog, gallery, testimonials, WhatsApp button). |

## Install

Copy the skills into your personal skills folder, so they are available in every project:

```bash
git clone https://github.com/adrianomargarin/claude-code-skills.git
cp -r claude-code-skills/skills/* ~/.claude/skills/
```

Or copy a single skill into a project's `.claude/skills/` folder to share it with the team through the repository.

Claude Code picks a skill up from its description when the request matches (for example, "create the CI workflow"), and you can also call it directly with `/github-workflows` or `/developer-tools`.

## License

[MIT](LICENSE)
