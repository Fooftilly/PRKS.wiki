# PRKS Wiki

PRKS (Personal Research Knowledge System) is a local research library for organizing PDFs, notes, video references, bibliographic metadata, people, folders, tags, playlists, and structured research concepts. It runs as a self-hosted web application with a Python/PostgreSQL backend and a browser frontend. The shipped shell is still the legacy JavaScript UI; new UI work starts in the Vue 3 source described in [Architecture](https://github.com/Fooftilly/PRKS/wiki/Architecture).

The wiki is the orientation layer for users and contributors. It explains how the major parts fit together without replacing the repository's detailed implementation documents.

## PRKS at a glance

| Library | Work / PDF | People |
| --- | --- | --- |
| ![PRKS folder showing public-domain research works](https://raw.githubusercontent.com/Fooftilly/PRKS/master/docs/screenshots/folders.png) | ![PRKS Work view with Origin of Species open in the PDF reader](https://raw.githubusercontent.com/Fooftilly/PRKS/master/docs/screenshots/work.png) | ![PRKS People library](https://raw.githubusercontent.com/Fooftilly/PRKS/master/docs/screenshots/people.png) |

These screenshots are generated from the repository's synthetic/public-domain demo library rather than a real personal research collection.


## Start here

- [Getting Started](https://github.com/Fooftilly/PRKS/wiki/Getting-Started) — install, run, Docker, testing mode, and storage basics.
- [User Guide](https://github.com/Fooftilly/PRKS/wiki/User-Guide) — the main library and research workflows.
- [Workspace Tabs and Split View](https://github.com/Fooftilly/PRKS/wiki/Workspace-Tabs-and-Split-View) — tabs, panes, persistence, and navigation.
- [PDFs and Annotations](https://github.com/Fooftilly/PRKS/wiki/PDFs-and-Annotations) — PDF viewing, annotation ownership, search, and materialization.
- [Offline and Sync](https://github.com/Fooftilly/PRKS/wiki/Offline-and-Sync) — local-first behavior, durable operations, and reconciliation.
- [Storage, Backup, and Restore](https://github.com/Fooftilly/PRKS/wiki/Storage-Backup-and-Restore) — canonical data, derived data, backups, and recovery.
- [Research Network](https://github.com/Fooftilly/PRKS/wiki/Research-Network) — Concepts, Positions, Arguments/Stances, and graph views.
- [Accessibility Statement](https://github.com/Fooftilly/PRKS/blob/master/ACCESSIBILITY.md) — accessibility goals, what is tested, known barriers, and how to report one.

## For contributors

- [Architecture](https://github.com/Fooftilly/PRKS/wiki/Architecture) — system boundaries and request/data flow.
- [Domain Model](https://github.com/Fooftilly/PRKS/wiki/Domain-Model) — the main entities and relationships.
- [Testing](https://github.com/Fooftilly/PRKS/wiki/Testing) — unit/API/structural tests, browser E2E, and UX tours.
- [Development Workflow](https://github.com/Fooftilly/PRKS/wiki/Development-Workflow) — where changes belong and how to keep guidance current.
- [Developer Reference](https://github.com/Fooftilly/PRKS/wiki/Developer-Reference) — detailed contributor commands, tooling, and repository layout.
- [Dependencies and Vendoring](https://github.com/Fooftilly/PRKS/wiki/Dependencies-and-Vendoring) — dependency policy and the dependency gate.
- [Security and Operations](https://github.com/Fooftilly/PRKS/wiki/Security-and-Operations) — binding, authentication boundary, logging, and security-sensitive behavior.
- [Configuration and Operations](https://github.com/Fooftilly/PRKS/wiki/Configuration-and-Operations) — environment variables, migrations, logging, and diagnostics.
- [Troubleshooting](https://github.com/Fooftilly/PRKS/wiki/Troubleshooting) — common startup, data, PDF, offline, and test problems.
- [Glossary](https://github.com/Fooftilly/PRKS/wiki/Glossary) — PRKS-specific terms.

## Authoritative references

The wiki intentionally stays higher-level than the following documents:

- [README.md](https://github.com/Fooftilly/PRKS/blob/master/README.md)
- [AGENTS.md](https://github.com/Fooftilly/PRKS/blob/master/AGENTS.md)
- [DESIGN.md](https://github.com/Fooftilly/PRKS/blob/master/DESIGN.md)
- [Local-first sync design](https://github.com/Fooftilly/PRKS/blob/master/docs/local-first-sync.md)
- [Local-first rollout status](https://github.com/Fooftilly/PRKS/blob/master/docs/local-first-rollout-status.md)
- [E2E performance notes](https://github.com/Fooftilly/PRKS/blob/master/docs/e2e-performance.md)
- [Work source identity report](https://github.com/Fooftilly/PRKS/blob/master/docs/work-source-identity.md)
- [SECURITY.md](https://github.com/Fooftilly/PRKS/blob/master/SECURITY.md)

If the wiki and one of those documents disagree about a fast-moving implementation detail, use the authoritative document and update the wiki.
