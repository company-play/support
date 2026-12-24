# Zipline support

This is where to report a problem with [Zipline](https://zipline.fast) runners or ask for something they lack.

**[Open an issue](../../issues/new/choose)**

## Before you report

1. Look at the [pinned issues](../../issues). A known outage is pinned at the top.
2. Search the [open issues](../../issues). If yours is there, add your run to it.
3. Check [GitHub's status](https://www.githubstatus.com). If GitHub Actions is down, jobs wait on every runner.
4. Run the job once with `runs-on: ubuntu-latest`. If it fails there too, the cause is most likely in the workflow.

These guides answer the most common questions:

- [What is on the machine](https://zipline.fast/docs/machine)
- [Runner sizes and labels](https://zipline.fast/docs/sizes)
- [Which Actions features work](https://zipline.fast/compatibility)
- [What stays on GitHub-hosted runners](https://zipline.fast/docs/github-hosted)

## Issues here are public

Anyone can read them. Do not post:

- tokens, keys, passwords or other secrets
- full logs or source code from a private repository
- the name of a private repository: give only the run ID, the long number after `/runs/` in the run's address

If you posted a secret, revoke it first and then delete it here. Edited text stays in the issue's history.

## Private matters

Write to [support@zipline.fast](mailto:support@zipline.fast) about billing, your account, or a problem you cannot describe in public.

To report a security problem, follow [SECURITY.md](SECURITY.md). Do not open an issue for it.

## What happens to an issue

| Label | Meaning |
| --- | --- |
| `needs triage` | Nobody has looked at it yet |
| `need more info` | We asked you a question |
| `investigating` | We are looking for the cause |
| `fix rolling out` | The fix is made and on its way to the runners |

We close an issue when its fix is live. If the problem comes back, comment with a new run.
