# agent-playground

## Design docs

- [Cross-Repo Service Graph from Tree-sitter Indexing](docs/design/treesitter-codebase-index.md) —
  Rust workspace (`ckg`) that indexes multiple repositories into one local knowledge graph, matching
  outgoing HTTP calls in one repo to the route handlers that serve them in another. Git-worktree aware
  via per-worktree overlay databases, with a deferred JavaScript/MCP surface for the pi coding agent.
