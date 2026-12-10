# audit-workbench

Personal study copy, used to read and understand the architecture of a
self-hosted security audit platform (Go back end, Next.js web interface,
PostgreSQL, Docker-based isolated workers).

This repository is for **reading and learning only**. It is not maintained,
takes no issues or pull requests, and offers no support or releases.

## Contents

| Folder | Role |
|---|---|
| `server/`, `cmd/` | Go back end and command-line entry points |
| `web/` | Next.js web interface |
| `db/` | Database schema and migrations |
| `sandbox/`, `guard/`, `egress-guard/` | Isolation and scope-limiting components |
| `docs/` | Upstream documentation |

## Origin and licence

This is a copy of the open-source project
[BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) (itself a continuation of the
original project by Autumn-27), taken at upstream commit `5967e8f`
(2026-12-09).

Changes made on 2026-12-10:
- this `README.md` was rewritten (the upstream one is kept in
  `docs/UPSTREAM-README.md`);
- the GitHub Actions workflows and the Dependabot configuration were removed.

The code is distributed under the **GNU Affero General Public License v3.0**,
whose full text is in [`LICENSE`](LICENSE). All copyright remains with the
upstream authors.
