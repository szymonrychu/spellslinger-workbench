# MEMORY

Dated entries, newest last. Supersede an entry rather than deleting it. One line per non-obvious decision.

2026-11-07: project initialised; components: spellslinger-cards; adoption method: adopt --url (fresh clone).
2026-11-07: components now: spellslinger-cards, spellslinger-cli; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login, spellslinger-mcp; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login, spellslinger-mcp, spellslinger-react-repo-seed; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login, spellslinger-mcp, spellslinger-react-repo-seed, spellslinger-reveries; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login, spellslinger-mcp, spellslinger-react-repo-seed, spellslinger-reveries, spellslinger-statistics; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login, spellslinger-mcp, spellslinger-react-repo-seed, spellslinger-reveries, spellslinger-statistics, spellslinger-synergy-api; via component add --url.
2026-11-07: components now: spellslinger-cards, spellslinger-cli, spellslinger-codex, spellslinger-deckbuilder, spellslinger-docs, spellslinger-golang-repo-seed, spellslinger-helmfile, spellslinger-identity, spellslinger-knowledge, spellslinger-lightrag, spellslinger-llm-queue, spellslinger-login, spellslinger-mcp, spellslinger-react-repo-seed, spellslinger-reveries, spellslinger-statistics, spellslinger-synergy-api, magic-cards-model; via component add --url.

## 2026-11-07 ironsmith is a gitlink with update = none

code/ironsmith (Chiplis/ironsmith) is about 2.6 GB (a depth-1 clone filled the 20G workspace volume). It is
registered as a gitlink pinned to 0596688958475ac5cae99d6264af0a4afce944cb with `update = none` and no
`branch`, so init and refresh never touch it. Read-only third-party reference: never edit, never update the pin
without the user.

## 2026-12-09 S-297 reduction state

docs/state.md refreshed to the reduced platform (removed: flaresolverr, codex, oauth2-proxy-external, repo seeds,
reveries, knowledge, lightrag, neo4j; knowledge corpora in any-rag). cards-ingestion fixed by cards 0.10.0;
synergy worker 2Gi done. Helmfile pointer bumped to 6e494b6 (helmfile#9; uninstall pending infra apply). The AGENTS.md
"State of spellslinger" block is not generated from plugins/workbench/rules, so it was left alone. Pointers
code/magic-cards-model and code/spellslinger-cards were dirty and deliberately not staged.
