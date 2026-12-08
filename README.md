# n8n social content workflows

[![Validate Workflows](https://github.com/Tibo2403/n8n/actions/workflows/validate-workflows.yml/badge.svg)](https://github.com/Tibo2403/n8n/actions/workflows/validate-workflows.yml)

Import one of these three workflows to try drafting, approval or weekly reporting in n8n. Each writes sample data to the execution view. Manual runs need no credentials and leave your social accounts untouched.

| Workflow | Schedule when activated | Output to inspect |
| --- | --- | --- |
| [Auto Social Publisher](workflows/auto-social-publisher.json) | Every 6 hours | A topic, target platform and draft post |
| [Content Approval](workflows/content-approval-demo.json) | Every 24 hours | A draft marked `pending_review` |
| [Weekly Content Digest](workflows/weekly-content-digest-demo.json) | Every week | Sample publication and draft counts, plus a next action |

## Try a workflow

1. In the n8n editor, import one of the linked JSON files from disk.
2. Run the workflow manually. Select the last node and open its **Output** panel. In Auto Social Publisher, **Compose Demo Post** contains the generated text in `post`.
3. Leave the workflow unpublished for manual trials. Publish it when you want its schedule to run.

For self-hosted CLI imports and backups, see the [setup guide](docs/setup.md).

## Validate a change

From the repository root with Node.js installed, run:

```bash
node scripts/validate-workflows.mjs
node --test tests/workflows.test.mjs
```

## Portfolio Assets

- [docs/portfolio.md](docs/portfolio.md) explains the project in recruiter/client terms.
- [docs/demo-media.md](docs/demo-media.md) lists workflow screenshots and GIFs to capture.
- [docs/issue-backlog.md](docs/issue-backlog.md) contains ready-to-create GitHub issues.
- [CHANGELOG.md](CHANGELOG.md) tracks release notes.

## Maintenance Checklist

- Keep secrets out of exported workflow JSON.
- Keep `.env.example` synchronized with workflow credentials.
- Commit workflow exports after each validated change.
- Add a short runbook entry in `docs/setup.md` when adding a new workflow.
