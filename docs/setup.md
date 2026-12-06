# Setup

## Import workflows

On a self-hosted instance, use the n8n CLI where the instance stores its workflow data. The three demo exports use built-in nodes and sample data. From the repository root, import the publisher with the following command.

```bash
n8n import:workflow --input=workflows/auto-social-publisher.json
```

## Validate exports

Run the repository validation before committing workflow changes:

```bash
node scripts/validate-workflows.mjs
node --test tests/workflows.test.mjs
```

## Back up workflows

Choose a writable backup directory outside the checkout. Backup mode writes one JSON file per workflow. Review exported data before sharing it.

```bash
n8n export:workflow --backup --output=../n8n-workflow-backup/
```

See the [n8n CLI reference](https://docs.n8n.io/hosting/cli-commands/) for import and export options.

## Operational checklist

- Keep credentials out of committed workflow exports.
- Document every required credential in `.env.example`.
- Add a short note for every workflow trigger, target channel, and expected output.
