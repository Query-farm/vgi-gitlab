<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Query GitLab Projects, Merge Requests and CI Pipelines in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-gitlab/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-gitlab/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-gitlab/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-gitlab?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/gitlab/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-0BSD-blue" alt="License: 0BSD"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-gitlab</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Ask GitLab questions in SQL and get tables back: groups and projects, issues and merge
requests (with notes, approvals and diff sizes), commits, branches, tags, releases,
contributors, CI/CD pipelines and jobs, job logs split into clean lines and timed sections,
environments and deployments. It works with **gitlab.com and self-managed GitLab** and only
ever reads.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/gitlab/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'gitlab' AS gitlab (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-gitlab@v0.2.0 vgi-gitlab-worker'
);

-- Every subgroup of gitlab-org
SELECT full_path, visibility
FROM gitlab.main.groups(parent := 'gitlab-org')
ORDER BY full_path;

-- The most-starred active projects of gitlab-org
SELECT full_name, stargazers_count, last_activity_at
FROM gitlab.main.projects('gitlab-org')
WHERE NOT is_archived AND last_activity_at >= TIMESTAMPTZ '2026-10-01'
ORDER BY stargazers_count DESC
LIMIT 10;

-- Stars, forks and license of one project
SELECT full_name, stargazers_count, forks_count, license_key
FROM gitlab.main.project('gitlab-org/gitlab-runner');
```

## Credentials

| Secret field | Meaning |
|---|---|
| `token` | Personal, project, group or OAuth access token (`read_api` is enough). Redacted. Optional for public gitlab.com data. |
| `base_url` | Instance root, default `https://gitlab.com` (a trailing `/api/v4` is accepted). |
| `send_as` | `bearer` (default, `Authorization: Bearer`), `private` (`PRIVATE-TOKEN`) or `job` (`JOB-TOKEN`, for CI job tokens). |
| `per_page` | Page size, 1–100 (default 100). |
| `timeout` | Per-request timeout in seconds (default 30). |

The token is read from the secret on every call. It never enters table-function state (which
travels with the request over the HTTP transport) or logs, and pagination links from the server
are re-anchored on `base_url` so the token is never sent to another host.

## Documentation

- **[Orchard: Query GitLab Projects, Merge Requests and CI Pipelines](https://query.farm/products/orchard/connectors/gitlab/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/gitlab/#catalog): the full list of functions and tables with their arguments and columns.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test-unit                 # pytest: parsing, pushdown translation, client against the replay
make test-sql                  # test/sql/*.test through DuckDB (stdio)
make test-sql TRANSPORT=http   # …over HTTP (also: launch)
make check                     # everything CI runs
```

## License

0BSD, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
