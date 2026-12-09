# Spellslinger - current state

Date: 2026-12-09 (S-297 reduction). Sources: phase-1 discovery (`docs/discovery.md`, 2026-11-07), the submodules in
`code/`, and the S-297 reduction facts verified on 2026-12-09. Sections 4 and 5 and parts of 2 and 3 are older
numbers, marked where dated.

## 1. What runs today

Namespace `spellslinger-development`, deployed by `code/spellslinger-helmfile` from semver images in the private
Harbor registry. All in-house services are Go.

| Component | Repo | Deployed | Role |
|---|---|---|---|
| cards | spellslinger-cards | 0.10.0 | card DB API; Scryfall ingestion CronJob; image endpoints 307-redirect to Scryfall (RGW `card_image/` cache deleted, about 339 GiB) |
| identity | spellslinger-identity | running | users and identity |
| statistics | spellslinger-statistics | 0.22.2 | tournament data; scrapers |
| synergy-api | spellslinger-synergy-api | 0.24.0 | synergy and deck evaluation; `synergy-api-worker` CronJob; no reveries or knowledge dependency |
| MCP server | spellslinger-cli (`sscli mcp`) | sscli 0.8.0 | spellslinger-mcp-http; knowledge_search, reveries_* and chat_* tools removed |
| llm-queue | spellslinger-llm-queue | 0.2.0 (ns `ai`) | LLM task queue |
| CNPG Postgres clusters | spellslinger-helmfile | PG 15/16, 1 instance each | databases of the kept services |

Removed from `spellslinger-development` on 2026-12-09:

- flaresolverr, spellslinger-codex, oauth2-proxy-external (development ingress),
  spellslinger-golang-repo-seed (+ harbor-probe CronJob), spellslinger-react-repo-seed (helmfile#7, applied).
- spellslinger-reveries + its database, lightrag and neo4j (helmfile#8, applied).
- spellslinger-knowledge (+ database, worker CronJobs), spellslinger-lightrag (+ database), spellslinger-neo4j
  (helmfile#9 merged 6e494b6; the uninstall is pending an infra apply after a pg_dump of the knowledge DB).

Knowledge corpora (Comprehensive Rules + diffs, MTG wiki, YouTube) moved to any-rag (the any-rag service, ns
`rag`), collections `mtg-rules`, `mtg-wiki`, `mtg-youtube`; agents query them through the any-rag MCP. The play-mtg
website (play-magic) lives in ns `mtg-engine`.

CI: GitHub Actions in cards, cli, knowledge and synergy-api. Tests run on ubuntu-latest; release runs on tag X.Y.Z on
an in-cluster self-hosted runner (`runs-on: spellslinger-ci`) pushing images to the private Harbor containers project
and charts to the Harbor charts OCI repository.

Not deployed: `spellslinger-mcp` (archived 2026-05-18, superseded by `sscli mcp`), `spellslinger-deckbuilder`
(Claude Code plugin, consumer of the MCP), `spellslinger-docs`, `spellslinger-login` (Keycloak theme image).

There is **no rules engine in spellslinger**. The rules work lives in `code/magic-cards-model` (Python, pydantic),
deployed separately as `mtg-stack` (magic-cards-model-api, sha-tagged image) in namespace `mtg-engine`. It consumes
the spellslinger MCP for rules lookups during development. See `docs/maturity-comparison.md`.

## 2. Current usage

- MCP consumers: hermes-agent (ns `ai`, 26 tools: card pool and search, chat, knowledge search, meta banwatch /
  forecast / history / strength, resolve_cards, reveries, upcoming sets, statistics, synergy) and the orchestrator
  presets `mtg` and `marek-mtg`; magic-cards-model sessions via `.mcp.json`; the deckbuilder plugin.
- MCP request volume is not measurable: `sscli` logs only token refreshes and exposes no request metrics, and
  in-cluster traffic bypasses the ingress.
- Web/API ingress over 14 days: synergy-api 394x 200, statistics 35, cards 5, oauth2-proxy about 1046 redirects.
  Light, single-user load.
- Storage (2026-11-07): LightRAG DB PVC at 73% of 5Gi; removed on 2026-12-09.

## 3. Stability challenges (2026-12-09)

1. synergy-api-worker OOMKilled at the 1Gi limit: done, limit raised to 2Gi (helmfile #1, synergy-api #1).
2. `cards-ingestion` stale since 2026-08-24: fixed by cards 0.10.0, which dropped the image phases.
3. Removed with their services (2026-12-09): knowledge-worker-deck and knowledge-worker-enrich problems, the
   reveries/LightRAG/Neo4j restarts and stores, the oauth2-proxy ingress, and the codex front end.
4. statistics-worker-magicgg has never succeeded (Keycloak token fetch times out through the gluetun VPN proxy);
   melee and mtgdecks scrapers suspended (2026-11-07 evidence).
5. No backups: single-instance CNPG clusters without backup spec (2026-11-07 evidence). A pg_dump of the knowledge
   DB is required before the pending uninstall.
6. Single replica MCP, no PDB; an MCP restart drops in-flight agent tool calls.
7. Start-up ordering: services crash once at reschedule until their databases are up.
8. Drift: `spellslinger-llm-queue-database` Helm release failed since 2026-10-19; no renovate coverage.
9. Observability: no MCP request logs or metrics.

## 4. Code and activity snapshot

All 17 spellslinger repos have a single author. Feature work ran 2026-05-06 to 2026-08-25; every main HEAD since
is the docs-only workbench-flow commit of 2026-09-21 (plus today's two memory fixes). Biggest repos by Go/TS LOC:
synergy-api 27.9k, statistics 26.6k, knowledge 25.9k, deckbuilder 15.5k (Python), cli 12.4k, cards 11.4k.
CI was GitLab at that time; it is GitHub Actions now (section 1). No repo carries a LICENSE file.

## 5. Open items

- Run the infra apply that uninstalls knowledge, its lightrag and neo4j, after a pg_dump of the knowledge DB.
- Verify the synergy worker at 2Gi on the cluster.
- Enable CNPG backups; fix the failed llm-queue database release.
- Add request metrics and logs to `sscli mcp`; consider 2 replicas plus a PDB for mcp-http.
