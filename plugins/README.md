# Plugins

Every Inflowenger plugin we know about. Each file here is a **pointer** — the
plugin's source, releases, and issues live in its author's own repository.

| Plugin | Node | Actions | SDK | Runs on | Author | Repository |
|--------|------|--------:|-----|---------|--------|------------|
| [ArangoDB](arangodb.md) **(review)** | `ARANGODB` | 18 | Node | Any host | [@FloMorphic](https://github.com/FloMorphic) | [arangodb-plugin](https://github.com/Inflowenger/arangodb-plugin) |
| [Claude Agent](claude-agent.md) | `CLAUDE AGENT` | 1 | Node | Any host | [@Inflowenger](https://github.com/Inflowenger) | [claude-agent-plugin](https://github.com/Inflowenger/claude-agent-plugin) |
| [Codex Agent](codex-agent.md) **(beta)** | `CODEX AGENT` | 1 | Python | Any host | [@Inflowenger](https://github.com/Inflowenger) | [codex-agent-plugin](https://github.com/Inflowenger/codex-agent-plugin) |
| [DuckDB](duckdb.md) | `DUCKDB` | 7 | Go | Any host | [@FloMorphic](https://github.com/FloMorphic) | [duck-plugin](https://github.com/Inflowenger/duck-plugin) |
| [GitHub (OpenConnector)](github-oc.md) **(beta)** | `GitHub (OpenConnector)` | 13 | Python | FloMorphic ★ | [@FloMorphic](https://github.com/FloMorphic) | [github-oc](https://github.com/FloMorphic/github-oc) |
| [Gmail (OpenConnector)](gmail-oc.md) | `Gmail (OpenConnector)` | 4 | Node | FloMorphic ★ | [@FloMorphic](https://github.com/FloMorphic) | [gmail-oc-plugin](https://github.com/FloMorphic/gmail-oc-plugin) |
| [Google Workspace (OpenConnector)](google-oc.md) **(beta)** | `Google Workspace (OpenConnector)` | 30 | Go | FloMorphic ★ | [@FloMorphic](https://github.com/FloMorphic) | [google-office-oc-plugin](https://github.com/FloMorphic/google-office-oc-plugin) |
| [Jira](jira.md) | `JIRA` | 14 | Go | Any host | [@mehdi-shokohi](https://github.com/mehdi-shokohi) | [jira-plugin](https://github.com/mehdi-shokohi/jira-plugin) |
| [Microsoft SQL Server](mssql.md) | `MSSQL` | 4 | Go | Any host | [@Inflowenger](https://github.com/Inflowenger) | [mssql-plugin](https://github.com/Inflowenger/mssql-plugin) |
| [MinIO](minio.md) **(review)** | `MINIO` | 12 | Go | Any host | [@Inflowenger](https://github.com/Inflowenger) | [minio-plugin](https://github.com/Inflowenger/minio-plugin) |
| [MongoDB](mongodb.md) | `MONGODB` | 4 | Go | Any host | [@FloMorphic](https://github.com/FloMorphic) | [mongodb-plugin](https://github.com/FloMorphic/mongodb-plugin) |
| [MySQL](mysql.md) | `MYSQL` | 4 | Node | Any host | [@Inflowenger](https://github.com/Inflowenger) | [mysql-plugin](https://github.com/Inflowenger/mysql-plugin) |
| [Neo4j](neo4j.md) **(review)** | `NEO4J` | 6 | Go | Any host | [@Inflowenger](https://github.com/Inflowenger) | [neo4j-plugin](https://github.com/Inflowenger/neo4j-plugin) |
| [Nuclei](nuclei.md) **(beta)** | `NUCLEI` | 6 | Go | Any host | [@Venapce](https://github.com/Venapce) | [nuclei](https://github.com/Venapce/nuclei) |
| [Playwright](playwright.md) **(beta)** | `Playwright` | 5 | Node | Any host | [@Venapce](https://github.com/Venapce) | [playwright](https://github.com/Venapce/playwright) |
| [Redis](redis.md) **(review)** | `REDIS` | 22 | Node | Any host | [@FloMorphic](https://github.com/FloMorphic) | [redis-plugin](https://github.com/Inflowenger/redis-plugin) |
| [Postgres](postgres.md) | `POSTGRES` | 3 | Go | Any host | [@FloMorphic](https://github.com/FloMorphic) | [postgres-plugin](https://github.com/FloMorphic/postgres-plugin) |
| [Qwen (OpenConnector)](qwen-oc.md) | `Qwen (OpenConnector)` | 4 | Node | FloMorphic ★ | [@FloMorphic](https://github.com/FloMorphic) | [qwen-oc](https://github.com/FloMorphic/qwen-oc) |
| [Telegram (OpenConnector)](telegram-oc.md) | `Telegram (OpenConnector)` | 5 | Go | FloMorphic ★ | [@mehdi-shokohi](https://github.com/mehdi-shokohi) | [telegram-oc-plugin](https://github.com/mehdi-shokohi/telegram-oc-plugin) |
| [zvec](zvec.md) **(beta)** | `ZVEC` | 12 | Go | Any host | [@Inflowenger](https://github.com/Inflowenger) | [zvec-ai-plugin](https://github.com/Inflowenger/zvec-ai-plugin) |

**(review)** — listed, but not yet tested against a live Infra + Fractal. The
action surface is complete and the entry describes it honestly; what is not
proven is the run. Read the source, try it, and report what breaks — that is
what moves it to `beta`.

[`index.json`](index.json) is the same list in machine-readable form, for tools
that want to consume the catalog.

## Runs on

Every plugin here speaks `inflowv1`, the plain NATS protocol, so it is normally
**portable**: any product that implements `inflowv1` can load it. That is what
**Any host** means in the table.

A **★** marks a plugin that needs more than the protocol — a **host-specific
service** that only one platform provides — so it runs on that platform alone.
[Gmail](gmail-oc.md), [Google Workspace](google-oc.md), [Telegram](telegram-oc.md) and
[GitHub (OpenConnector)](github-oc.md)
hold no provider credentials; they ask FloMorphic's central **Connect / OpenConnector**
proxy to run each action,
reaching it over the `flomorphic.svc.oc.*` NATS subjects. Those subjects are
served by an internal FloMorphic service, so the plugin is bound to FloMorphic and
will not run on a bare `inflowv1` host.

The binding is recorded as a `hostDependency` object in
[`index.json`](index.json) (`platform`, `service`, and the `subjects` it uses).
Omit it and the plugin is treated as portable.

Building one of these? The **`-oc`** suffix marks a plugin whose actions are run
by **OpenConnector**, and they are built from the service's live action catalog
rather than from the provider's API docs —
[`skills/oc-plugin`](../skills/oc-plugin/SKILL.md) is the procedure, for a human
or a coding agent.

## Running one

Every entry's **Install** section is the same shape: clone, copy
`.env.inflow.example` to `.env.inflow`, run the **standard command** for the
plugin's SDK from the repo root — `go run .` · `npm install && npm run build && npm start`
· `pip install -r requirements.txt && python main.py`. On FloMorphic, define the
plugin under **Extensions** and use the generated one-liner instead; it clones,
starts, and leaves a `./plugin.sh` helper for `start / stop / restart / status /
logs / update`. Rule and details: [docs/run-a-plugin.md](../docs/run-a-plugin.md).

## Categories

Entries carry one or more categories so the list stays navigable as it grows.

| Category | Meaning |
|----------|---------|
| `issue-tracking` | Issue trackers and project management |
| `communication` | Chat, e-mail, notification delivery |
| `storage` | Object stores, file systems, document stores |
| `database` | SQL and NoSQL engines |
| `ai` | Model providers, embeddings, MCP bridges |
| `devops` | CI/CD, source hosting, infrastructure |
| `crm` | Sales and customer platforms |
| `protocol` | Generic transports — HTTP, gRPC, MQTT, sockets |
| `utility` | Transforms and helpers with no external I/O |

Need one that isn't here? Propose it in your PR.

## Adding an entry

Copy [`../templates/plugin-entry.md`](../templates/plugin-entry.md) to
`<slug>.md`, fill it in, add the plugin to `index.json` and to both tables (here
and in the root [README](../README.md)), then open a PR. Details in
[CONTRIBUTING.md](../CONTRIBUTING.md).
