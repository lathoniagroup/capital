# capital

Lathonia Capital: sector workspace, open projects and tools.

| | |
|---|---|
| Sector | Capital |
| Kind | sector |
| Default project type | `funding-proposal` |
| Risk tier | high |
| Physical impact | no |

## Systems in this repository

- `capital.funding`: Funding pipeline

## What every pull request here must pass

- 40 % gross margin rule (funding-proposal)
- Legal review (funding-proposal)
- Management approval to merge into the official line (funding-proposal)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/capital/security/advisories/new), never to an issue.
