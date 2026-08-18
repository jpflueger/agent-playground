# Design: Cross-Repo Service Graph from Tree-sitter Indexing

**Status:** Draft / proposed
**Author:** j12r@pm.me
**Date:** 2026-08-18
**Working name:** `ckg` (code knowledge graph)

---

## 1. Summary

`ckg` parses source trees with [tree-sitter](https://tree-sitter.github.io/), extracts symbols and the
relationships between them, and stores the result as a property graph in **one user-level SQLite
database spanning every repository the user has registered**.

The primary use case is **cross-repository**: given a service that issues `GET /v1/invoices/{id}/lines`,
find the handler in the other repo that serves it, and the reverse — given a route handler, find every
caller across every repo on the machine. That is the reason for a global database. A per-repo index
physically cannot answer it, because neither side of the edge is present in a single repo's index.

Intra-repo structure (defs, refs, callers, callees, impact) is still first-class, and it is what makes
the HTTP layer work: reconstructing a URL through a client wrapper function requires the call graph.

Agent worktrees add to the index incrementally without touching the shared base: each worktree writes
a small **overlay database** in its own directory and `ATTACH`es the global DB read-only at query time.
Reads resolve per file path — overlay wins, base fills in the rest.

Everything is local. No network calls, no build system invocation, no running language servers.

---

## 2. Goals and non-goals

### Goals

| # | Goal |
|---|------|
| G1 | **Match outgoing HTTP calls in one repo to route handlers in another**, with a confidence score |
| G2 | Answer the inverse: every caller of a route, across all registered repos |
| G3 | Intra-repo structural queries (defs, refs, callers, callees, impact) |
| G4 | Agent worktrees index incrementally and privately; reads fall back to the main-branch base |
| G5 | Work on code that does not compile, is mid-edit, or has missing dependencies |
| G6 | Cold-index a 100k-LOC repo in seconds; single-file re-index in tens of milliseconds |
| G7 | Add a language by adding a grammar + `.scm` query files, not by writing Rust |
| G8 | Clean library boundary suitable for FFI (N-API) and for an MCP server |

### Non-goals (v1)

- **Not a type checker.** Name resolution is heuristic and confidence-scored (§10).
- **Not runtime tracing.** We reconstruct URLs statically. Endpoints assembled from runtime service
  discovery are, and will remain, invisible to us — see §8.5 for what we do about it.
- **Not protocols beyond HTTP.** gRPC, GraphQL, and message queues are out of scope, but the schema
  uses a protocol discriminator (§6.2) so they slot in without a migration.
- **Not semantic/vector search.** Complementary, not v1 (§16).
- **Not hosted or multi-user.** One database per user, on one machine.

### Success criteria

A subagent working in a worktree of `web-dashboard` asks "what serves the endpoint this component
calls?" and gets `billing-api::routes::list_lines` with a file and line — including when the call is
``this.api.get(`/v1/invoices/${id}/lines`)`` through a wrapper, and including edits the subagent has
made but not committed.

---

## 3. Storage topology

This section comes first because it frames everything else.

```
$XDG_DATA_HOME/ckg/
  global.db          repos, services, endpoints, and the base layer for every registered repo root
  config.toml        service registry: base URLs, env aliases, OpenAPI paths

<repo-root>/                    main checkout, stays on the default branch → indexed into global.db
<worktree>/.ckg/overlay.db      per-worktree delta, ATTACHes global.db read-only
```

Two access modes, deliberately non-overlapping in what they write:

| Mode | Opens | Writes | Used by |
|------|-------|--------|---------|
| **Base sync** | `global.db` read-write | repo base layer, endpoints, cross-repo edges | `ckg sync` on a repo root |
| **Worktree session** | `overlay.db` read-write, `ATTACH global.db` **read-only** | overlay only | subagents |

```rust
let conn = Connection::open_with_flags(overlay_path, OpenFlags::SQLITE_OPEN_READ_WRITE
    | OpenFlags::SQLITE_OPEN_CREATE | OpenFlags::SQLITE_OPEN_URI)?;
conn.execute_batch(&format!(
    "ATTACH DATABASE 'file:{}?mode=ro' AS base;", global_path.display()))?;
```

The read-only attach is not a nicety — it is the guarantee that a subagent cannot corrupt the shared
base for every other worktree on the machine.

**Why this splits cleanly.** Writers to `global.db` are user-initiated repo syncs: infrequent, batched,
one at a time. Writers to overlays are agents: frequent, small, and each in its own file. WAL on
`global.db` gives concurrent readers throughout. The contention that would have come from routing every
subagent write through one database never arises.

**Constraint: `SQLITE_MAX_ATTACHED` defaults to 10.** A session attaches global plus itself, so normal
operation is nowhere near the limit. A query comparing more than nine worktrees at once must iterate,
or the bundled build must raise it (`LIBSQLITE3_FLAGS="-DSQLITE_MAX_ATTACHED=125"`). Noted rather than
designed around — cross-worktree fan-out is not a v1 use case.

**Scope and privacy.** A user-level database spans every repo the user registers, potentially mixing
work and personal code. Mitigations: registration is explicit (`ckg repo add`), `--store` relocates or
partitions the database, and `ckg repo rm` purges a repo's rows including its endpoints. We store
symbol names, signatures, spans, and URL templates — never file contents (§5.5).

---

## 4. Architecture

```mermaid
flowchart TB
    subgraph P1["Phase 1 — parallel, per file, no cross-file deps"]
        A[Walk<br/>ignore rules] --> B[Parse<br/>tree-sitter]
        B --> C[Extract symbols<br/>tags.scm]
        B --> D[Extract HTTP surface<br/>routes.scm / calls.scm]
    end
    subgraph P2["Phase 2 — global"]
        E[Resolve names<br/>intra-repo]
        E --> F[Propagate calls<br/>through wrappers]
        F --> G[Normalize URLs<br/>to signatures]
        G --> H[Match endpoints<br/>cross-repo]
    end
    C --> E
    D --> E
    H --> I[(global.db<br/>or overlay.db)]
    I --> J[Shadowed read views]
    J --> K[Query layer]
```

Phase 1 is embarrassingly parallel and identical for base syncs and worktree overlays. Phase 2 is where
the layers matter: intra-repo resolution runs against the merged view of one repo, and endpoint matching
runs against the merged view of *all* repos.

### Crate layout

```
crates/
  ckg-core/      ids, spans, symbol kinds, url patterns, errors. No I/O.
  ckg-lang/      grammar registry; embedded tags.scm / routes.scm / calls.scm; extractors
  ckg-http/      URL expression evaluation, signature normalization, endpoint matching
  ckg-store/     GraphStore trait, SQLite backend, layer views, migrations
  ckg-index/     walker, parser pool, resolver, sync engine, worktree lifecycle
  ckg-query/     traversal, ranking, context packing, cross-repo queries
  ckg-cli/       `ckg` binary
  ckg-mcp/       DEFERRED (§15): stdio MCP server
  ckg-napi/      DEFERRED (§15): napi-rs bindings
bindings/node/   DEFERRED (§15): npm package
```

---

## 5. Ingestion

### 5.1 Discovery

`ignore::WalkBuilder` (the crate behind ripgrep) provides `.gitignore`, `.ignore`, and global git
excludes plus parallel traversal. On top: a `.ckgignore` file with the same syntax; hard skips for files
over `max_file_bytes` (default 2 MiB), non-UTF-8 files, files with a zero byte in the first KiB, and
files with a line longer than 5000 chars (minified bundles parse fine and yield nothing useful).
Symlinks are not followed by default; when enabled, a visited-inode set breaks cycles.

### 5.2 Language detection

Extension map first, then shebang sniffing, then `lang = unknown` with no symbols. Unparsed files are
still tracked as nodes so path-level queries and impact analysis stay complete.

### 5.3 Parsing

One `tree_sitter::Parser` per rayon worker in a thread-local pool — parsers are not `Sync` and
construction is not free. Old trees are retained in an LRU so in-session edits use
`Parser::parse(src, Some(&old_tree))`.

Parse failures are not fatal: tree-sitter yields a tree with `ERROR` nodes, we extract what matched and
set `parse_status = partial`, surfaced in query results.

### 5.4 Extraction

Three query files per language, compiled at startup and embedded via `include_str!`:

- `tags.scm` — symbol definitions and references (community `tags.scm` capture convention)
- `routes.scm` — incoming HTTP route declarations (§8.1)
- `calls.scm` — outgoing HTTP client calls (§8.2)

A per-language Rust `Extractor` interprets the captures: builds fully-qualified names by walking
enclosing scope captures, computes visibility, grabs signature spans, attaches doc comments, and hands
URL-bearing captures to `ckg-http`. Typically under 300 lines per language, and **the only per-language
Rust in the system** (G7).

Phase 1 output is pure data, no ids resolved:

```rust
pub struct FileFacts {
    pub path: RepoPath,
    pub lang: Lang,
    pub content_hash: Blake3Hash,
    pub symbols:    Vec<RawSymbol>,
    pub imports:    Vec<RawImport>,
    pub refs:       Vec<RawRef>,
    pub routes:     Vec<RawRoute>,      // §8.1
    pub http_calls: Vec<RawHttpCall>,   // §8.2
}
```

### 5.5 Source text is not stored

Symbols carry `(start_byte, end_byte, start_line, end_line)` plus the file's content hash. Snippet
retrieval reads from disk and verifies the hash; a mismatch marks the file stale and triggers a sync
rather than returning wrong text. This keeps the database small and makes "index says X, disk says Y"
impossible to serve silently — which matters more with a long-lived global DB than it would per-repo.

---

## 6. Graph schema

### 6.1 Identity

All ids are content-addressed, never auto-incremented — this is what lets rows in different layers and
different databases refer to each other without a join table:

```
repo_id     = blake3(normalized_remote_url  or  canonical_root_path)[0..8]
file_id     = blake3(repo_id || path)[0..8]
symbol_id   = blake3(repo_id || path || kind || fqn || ordinal)[0..8]
endpoint_id = blake3(service_id || method || signature)[0..8]
```

Two consequences worth stating:

- **Editing a function body does not change its id.** Inbound edges from other files survive a re-index
  of that file untouched. Renaming or moving does change it, which is correct — it is a different symbol.
- **A symbol shadowed by a worktree overlay keeps the same id as its base version.** Base edges pointing
  at `id(foo)` keep working when a worktree redefines `foo`'s file. Cross-layer resolution becomes a
  shadowed join, not an edge rewrite. This is the property that makes §7 cheap.

Repo identity prefers the normalized remote URL so a re-clone to a different path is still the same repo
(and its cross-repo edges survive); the root path is a fallback for repos with no remote.

### 6.2 Nodes

| Node | Key attributes | Layer |
|------|----------------|-------|
| `Repo` | identity, root path, default branch, last sync | global |
| `Service` | name, repo, subpath, base URLs, env aliases, OpenAPI path | global |
| `File` | path, lang, content_hash, size, mtime, parse_status | base or overlay |
| `Symbol` | kind, name, fqn, signature, visibility, span, doc, parent | base or overlay |
| `Import` | raw specifier, alias, resolved file, span | base or overlay |
| `Endpoint` | **protocol**, method, path template, signature, service, handler symbol | base or overlay |
| `EndpointCall` | **protocol**, method, url pattern, signature, base expr, caller symbol | base or overlay |

`Endpoint` and `EndpointCall` carry a `protocol` discriminator (`http` in v1) so gRPC and GraphQL become
new extractors and matchers rather than new tables.

### 6.3 Edges

| Edge | From → To | Notes |
|------|-----------|-------|
| `CONTAINS` | File → Symbol, Symbol → Symbol | Lexical nesting |
| `IMPORTS` | File → File | Only when the specifier resolves to an indexed file |
| `CALLS` | Symbol → Symbol | Call-site span + confidence |
| `REFERENCES` | Symbol → Symbol | Type mentions, field reads, non-call uses |
| `EXTENDS` / `IMPLEMENTS` | Symbol → Symbol | Inheritance, trait impls |
| `HANDLES` | Endpoint → Symbol | Route to its handler |
| `ISSUES` | Symbol → EndpointCall | Function to the call it makes |
| **`CALLS_ENDPOINT`** | EndpointCall → Endpoint | **Cross-repo.** Confidence-scored (§9.3) |
| `DEPENDS_ON` | Service → Service | Derived aggregate over `CALLS_ENDPOINT` |

Every edge carries `confidence: f32` and, where meaningful, the span of the syntax that produced it.

Edges are **owned by the file that asserts them**, not by either endpoint. Per-file invalidation is one
`DELETE ... WHERE file_id = ?`, in base and overlay alike.

### 6.4 SQL

Layer-independent tables — the same DDL is applied to `global.db` and to every `overlay.db`, which is
what makes the shadowing views in §7 uniform:

```sql
CREATE TABLE files (
  id            INTEGER PRIMARY KEY,        -- content-addressed
  repo_id       INTEGER NOT NULL,
  path          TEXT NOT NULL,
  lang          TEXT NOT NULL,
  content_hash  BLOB NOT NULL,
  size          INTEGER NOT NULL,
  mtime_ns      INTEGER NOT NULL,
  parse_status  INTEGER NOT NULL,           -- 0 ok, 1 partial, 2 skipped
  tombstone     INTEGER NOT NULL DEFAULT 0, -- overlay only: file deleted in this worktree
  indexed_at    INTEGER NOT NULL,
  UNIQUE (repo_id, path)
);

CREATE TABLE symbols (
  id         INTEGER PRIMARY KEY,
  file_id    INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  parent_id  INTEGER,
  kind       INTEGER NOT NULL,
  name       TEXT NOT NULL,
  fqn        TEXT NOT NULL,
  signature  TEXT,
  visibility INTEGER NOT NULL,
  doc        TEXT,
  attrs      TEXT,                          -- JSON, language-specific extras
  start_byte INTEGER NOT NULL, end_byte INTEGER NOT NULL,
  start_line INTEGER NOT NULL, end_line INTEGER NOT NULL
);
CREATE INDEX symbols_by_file ON symbols(file_id);
CREATE INDEX symbols_by_name ON symbols(name);

CREATE TABLE edges (
  src INTEGER NOT NULL, dst INTEGER NOT NULL, kind INTEGER NOT NULL,
  file_id INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  start_byte INTEGER, end_byte INTEGER, start_line INTEGER,
  confidence REAL NOT NULL DEFAULT 1.0,
  PRIMARY KEY (src, dst, kind, file_id, start_byte)
) WITHOUT ROWID;
CREATE INDEX edges_out ON edges(src, kind);
CREATE INDEX edges_in  ON edges(dst, kind);     -- reverse traversal: the common agent query

CREATE TABLE endpoints (
  id            INTEGER PRIMARY KEY,
  service_id    INTEGER NOT NULL,
  file_id       INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  handler_sym   INTEGER,
  protocol      INTEGER NOT NULL DEFAULT 0,  -- 0 http
  method        TEXT NOT NULL,
  path_template TEXT NOT NULL,               -- as written: /v1/invoices/:id/lines
  signature     TEXT NOT NULL,               -- normalized: GET /v1/invoices/{}/lines
  source        INTEGER NOT NULL,            -- 0 ast, 1 openapi, 2 annotation
  framework     TEXT,
  start_line    INTEGER NOT NULL
);
CREATE INDEX endpoints_by_sig ON endpoints(signature, method);

CREATE TABLE endpoint_calls (
  id           INTEGER PRIMARY KEY,
  file_id      INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  caller_sym   INTEGER,
  protocol     INTEGER NOT NULL DEFAULT 0,
  method       TEXT NOT NULL,
  url_pattern  TEXT NOT NULL,                -- reconstructed, may contain {} wildcards
  signature    TEXT NOT NULL,
  base_expr    TEXT,                         -- env(API_BASE) | literal host | NULL
  reconstruction INTEGER NOT NULL,           -- 0 literal, 1 concat, 2 propagated, 3 partial
  start_line   INTEGER NOT NULL
);
CREATE INDEX calls_by_sig ON endpoint_calls(signature, method);

CREATE TABLE unresolved_refs (
  file_id INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  from_sym INTEGER, name TEXT NOT NULL, ref_kind INTEGER NOT NULL,
  start_byte INTEGER NOT NULL, end_byte INTEGER NOT NULL, start_line INTEGER NOT NULL
);
CREATE INDEX unresolved_by_name ON unresolved_refs(name);

CREATE VIRTUAL TABLE symbols_fts USING fts5(
  name, fqn, doc, content='symbols', content_rowid='id', tokenize='trigram');
```

Global-only tables (`repos`, `services`, `worktrees`) live in `global.db` alone.

`unresolved_refs` is retained, not discarded: it is both the resolver's retry queue (§11) and the honest
answer to "we saw this name and could not place it."

---

## 7. Layer semantics

### 7.1 The rule

A read at worktree `W` resolves **per file path**:

1. `W`'s overlay has a row for that path → the overlay wins, base is ignored for that file entirely.
2. `W`'s overlay has a **tombstone** row for that path → the file does not exist in this view.
3. Otherwise → the base row from `global.db` is used.

Resolution is whole-file, never per-symbol. A worktree that touches a file owns that file's facts
completely, which is what keeps the merge a set operation rather than a diff.

Tombstones are why deletes need an explicit row: without one, rule 3 would resurrect the base version of
a file the worktree deleted.

### 7.2 The views

Created as temp views once per session, after the ATTACH:

```sql
CREATE TEMP VIEW v_files AS
SELECT * FROM (
    SELECT 'overlay' AS origin, f.* FROM main.files f
  UNION ALL
    SELECT 'base' AS origin, b.* FROM base.files b
    WHERE b.repo_id = :repo
      AND NOT EXISTS (SELECT 1 FROM main.files o WHERE o.id = b.id)
) WHERE tombstone = 0;

CREATE TEMP VIEW v_symbols AS
  SELECT s.* FROM main.symbols s
    WHERE s.file_id IN (SELECT id FROM v_files WHERE origin = 'overlay')
  UNION ALL
  SELECT s.* FROM base.symbols s
    WHERE s.file_id IN (SELECT id FROM v_files WHERE origin = 'base');
```

`v_edges`, `v_endpoints`, and `v_endpoint_calls` follow the identical shape, keyed on `file_id` — which
works precisely because file ids are content-addressed on `(repo_id, path)` and therefore identical
across layers (§6.1). Every query in `ckg-query` reads `v_*`, never a physical table, so a query written
once behaves correctly in a base session and a worktree session alike.

`v_endpoints` is the exception to the repo filter: cross-repo matching needs endpoints from **all** repos,
so it unions overlay endpoints with base endpoints from every repo, applying the shadow rule only within
the worktree's own repo.

### 7.3 Worktree lifecycle

Discovery is `git worktree list --porcelain`, parsed for path, branch, and HEAD. A worktree row records
`worktree_id = blake3(canonical_path)`, its branch, and `base_commit` (the HEAD of the main checkout at
overlay creation).

| Event | Action |
|-------|--------|
| Worktree created | Lazy — no overlay file until the first fact is written |
| Subagent edits a file | Parse, write overlay rows for that file (plus tombstones for deletions) |
| Base advances (main pulled) | Mark live overlays `stale_base`; **do not** invalidate |
| Branch merged into main | Reindex the merged paths in base, then delete the overlay file |
| Worktree removed | Delete the overlay file; drop the `worktrees` row |

**On base drift:** a subagent's view should stay stable mid-task, so a moving base does not invalidate
its overlay. The skew is recorded and surfaced in query results (`base_commit` vs. current), and the
caller decides. The alternative — freezing base while any worktree is live — makes a `git pull` wait on
agents, which is worse.

**On merge:** reindex-then-drop rather than promoting overlay rows into base. Promotion is only valid
for a conflict-free fast-forward and needs the reindex path as a fallback anyway; the saving is not
worth two code paths that must agree.

### 7.4 Dangling edges are a feature

When a worktree deletes or renames a symbol that base files still reference, the base edges pointing at
it now dangle in that worktree's view. These are **surfaced as a first-class result type**, not filtered
out:

```
$ ckg refs billing_api::invoice::list_lines --worktree feat-pagination
  3 references (2 resolved, 1 DANGLING)
  DANGLING  base  services/web/src/invoices.ts:88  → symbol removed in this worktree
```

"You broke your callers" is exactly the signal a subagent needs. Silently dropping them makes a
breaking change look clean.

The same applies across repos: deleting a route handler in a worktree leaves `CALLS_ENDPOINT` edges from
other repos dangling, which is the cross-repo breaking-change check falling out of the model for free.

---

## 8. HTTP surface extraction

This is the part that serves G1/G2, and the part with the most novel machinery.

### 8.1 Incoming routes

Query-driven per framework, captured in `routes.scm`. Representative patterns:

```scheme
; typescript/routes.scm — express
(call_expression
  function: (member_expression
    object: (identifier) @_app (#match? @_app "^(app|router)$")
    property: (property_identifier) @method
      (#match? @method "^(get|post|put|patch|delete|all)$"))
  arguments: (arguments . (string) @path . (_) @handler)) @route.express

; rust/routes.scm — axum
(call_expression
  function: (field_expression field: (field_identifier) @_r (#eq? @_r "route"))
  arguments: (arguments . (string_literal) @path . (call_expression
      function: (identifier) @method
      arguments: (arguments (identifier) @handler)))) @route.axum

; python/routes.scm — fastapi / flask decorators
(decorated_definition
  (decorator (call
    function: (attribute attribute: (identifier) @method)
    arguments: (argument_list (string) @path)))
  definition: (function_definition name: (identifier) @handler)) @route.py
```

Frameworks targeted in v1: express/fastify/NestJS (TS/JS), axum/actix/rocket (Rust), FastAPI/Flask/Django
(Python), gin/chi/net-http (Go). Adding a framework is a query block plus a capture-name mapping.

Two composition problems the extractor must handle, both common:

- **Prefix nesting.** `app.use('/v1', router)`, axum's `.nest("/v1", routes())`, NestJS's
  `@Controller('users')`. Route paths are assembled by walking mount points, resolving the mounted
  router through the intra-repo call graph, and concatenating prefixes. Bounded to 4 levels.
- **Route tables.** Django's `urlpatterns` list, Go mux registration loops. Handled where the table is
  a literal collection; a loop over a runtime-built list becomes `partial` and is reported by
  `ckg doctor` rather than silently missed.

### 8.2 Outgoing calls

`calls.scm` captures the client libraries: `fetch`/`axios`/`ky` (TS/JS), `reqwest`/`hyper` (Rust),
`requests`/`httpx`/`aiohttp` (Python), `net/http`/`resty` (Go). The capture yields a method (sometimes
literal, sometimes an argument) and a **URL expression node**, which is where the work starts.

### 8.3 URL expression evaluation

URLs are almost never string literals. `ckg-http` runs a small bounded abstract interpreter over the
captured expression:

```rust
enum UrlValue {
    Literal(String),
    Concat(Vec<UrlValue>),
    Param { name: String },      // interpolated expression → a path parameter
    Env(String),                 // process.env.X, std::env::var("X"), os.environ[...]
    Unknown { reason: Reason },
}
```

Fold rules, per language: string literals fold to `Literal`; template literals, f-strings, `format!`,
`+` concatenation, and `urljoin`/`path.join` fold to `Concat`; an identifier folds by looking up a
`const`/`static`/module-level binding in the same file (bounded: depth 8, 32 bindings); an environment
read folds to `Env`; anything else folds to `Unknown` with a reason that `ckg doctor` aggregates.

### 8.4 Normalization to a signature

Both sides — route templates and reconstructed call URLs — normalize into one space:

1. Split off scheme and host into `base_expr`; keep the path.
2. Split the path on `/`.
3. Replace any framework parameter (`:id`, `{id}`, `<int:id>`, `*`, `[id]`) or interpolated
   `Param`/`Unknown` segment with `{}`.
4. Lowercase, strip the trailing slash, strip the query string (retain its keys separately).
5. Signature = `METHOD path`.

```
axum      "/v1/invoices/:id/lines"            → GET /v1/invoices/{}/lines
fastapi   "/v1/invoices/{invoice_id}/lines"   → GET /v1/invoices/{}/lines
fetch     `${API_BASE}/v1/invoices/${id}/lines` → GET /v1/invoices/{}/lines  base=env(API_BASE)
requests  "%s/v1/invoices/%s/lines" % (b, id) → GET /v1/invoices/{}/lines  base=Unknown
```

All four land on the same signature. That is the join key.

### 8.5 Propagation through wrappers, and the escape hatch

The common real-world shape is not a direct `fetch` — it is a client wrapper:

```ts
class ApiClient {
  get(path: string) { return fetch(`${this.base}${path}`, { method: 'GET' }); }
}
// elsewhere:
this.api.get(`/v1/invoices/${id}/lines`);
```

The wrapper's own URL is `Concat[Env(base), Param(path)]` — a signature of `{}`, useless alone. So after
intra-repo name resolution, a propagation pass walks `CALLS` edges **backwards** from any `EndpointCall`
whose pattern is dominated by a parameter of its enclosing function, and re-evaluates the URL with that
parameter bound to the caller's argument. Bounded to 2 hops, marked `reconstruction = propagated`.

**This is why the intra-repo call graph is a prerequisite for the cross-repo feature, not a separate
deliverable.** Without it, every wrapped HTTP client in the codebase is invisible.

For what static analysis genuinely cannot see — URLs from runtime service discovery, dynamically
assembled paths — an annotation escape hatch:

```ts
// ckg:calls GET /v1/invoices/{}/lines
const url = await this.discovery.resolve('billing', invoicePath(id));
```

Annotations are `source = annotation`, matched at confidence 1.0, and reported by `ckg doctor` so their
staleness is visible.

---

## 9. Cross-repo endpoint matching

### 9.1 Service identity

A `Service` is a **deployable unit**, not a repo — a monorepo hosts several. Services are registered in
`config.toml`, seeded by `ckg service discover`, which scans for OpenAPI specs, Kubernetes
`Service`/`Ingress` manifests, `docker-compose.yml` service names and ports, and `.env*` files:

```toml
[[service]]
name       = "billing-api"
repo       = "git@github.com:acme/billing-api.git"
paths      = ["services/billing"]          # omit for whole-repo
base_urls  = ["https://billing.internal", "http://localhost:8081"]
env_aliases = ["BILLING_API_URL", "API_BASE"]
openapi    = "openapi/billing.yaml"
```

`env_aliases` is what closes the loop on `base=env(API_BASE)` from §8.4. Without it, matching still works
on signature alone at lower confidence (§9.3 tier 3).

**OpenAPI specs are a first-class route source and are preferred over AST extraction when present** —
they are declarative, exact, and already maintained. AST extraction remains mandatory: it is the only
option for repos without specs, and it is always the only option for the *client* side.

### 9.2 The join

`CALLS_ENDPOINT` is computed, not hand-authored:

```sql
SELECT c.id, e.id, <score> AS confidence
FROM v_endpoint_calls c
JOIN v_endpoints e
  ON e.signature = c.signature AND e.method = c.method AND e.protocol = c.protocol
```

Materialized in `global.db` for the all-base case and refreshed on sync. In a worktree session it is
recomputed at query time for the signatures the overlay touches — a small set, joined against an indexed
column, so the cost is negligible next to re-parsing.

Routes across every registered repo number in the thousands, not millions. An indexed equality join is
the right tool; nothing here needs a graph engine.

### 9.3 Confidence

| Tier | Rule | Confidence |
|------|------|-----------|
| 1 | Both sides from OpenAPI, or an explicit `ckg:calls` annotation | 1.0 |
| 2 | Signature + method match, and `base_expr` resolves to exactly one registered service | 0.9 |
| 3 | Signature + method match, base unknown, exactly one service in the graph serves it | 0.7 |
| 4 | Signature + method match, N services serve it → fan out, capped at `max_fanout` (8) | 0.4 / N |
| 5 | Match only after relaxing extra client wildcards against route literals | 0.3 |
| — | No match | row lands in the unmatched bucket |

Specificity breaks ties: prefer the route with more literal segments and fewer wildcards.

### 9.4 The unmatched buckets are queryable

Both directions of "no match" are findings, not failures:

- **Calls with no endpoint** — a call to a service not registered (usually third-party, sometimes a
  missing repo), or a client outliving the route it calls. `ckg calls --unmatched`.
- **Endpoints with no caller** — candidate dead routes. `ckg endpoints --uncalled`.

`ckg doctor` reports URL reconstruction rate and match rate per repo. A framework the extractor handles
badly shows up immediately as a reconstruction cliff, which is the main quality signal during development.

### 9.5 Worked example

```
billing-api (Rust/axum), base layer
  services/billing/src/routes.rs:42
    Router::new().nest("/v1", invoices_routes())
    .route("/invoices/:id/lines", get(list_lines))
  → Endpoint { GET /v1/invoices/{}/lines, service=billing-api, handler=routes::list_lines }

web-dashboard (TypeScript), worktree "feat-pagination" overlay
  src/components/InvoiceView.tsx:118
    this.api.get(`/v1/invoices/${invoiceId}/lines?page=${page}`)
  → propagated through ApiClient.get (§8.5)
  → EndpointCall { GET /v1/invoices/{}/lines, base=env(API_BASE), caller=InvoiceView.load }

config.toml: API_BASE ∈ billing-api.env_aliases
  → CALLS_ENDPOINT, confidence 0.9 (tier 2)
```

Query, from inside the worktree:

```
$ ckg endpoint-callers billing_api::routes::list_lines
  GET /v1/invoices/{}/lines  (billing-api, services/billing/src/routes.rs:42)
  ← web-dashboard  src/components/InvoiceView.tsx:118  InvoiceView.load  [0.90, overlay]
  ← reporting-job  cmd/nightly/invoices.go:64          syncInvoices      [0.90, base]
```

---

## 10. Intra-repo name resolution

Unchanged in principle from the single-repo design, and still the foundation the HTTP layer stands on.
A tiered cascade, with the tier recorded as the edge's confidence:

| Tier | Rule | Confidence |
|------|------|-----------|
| 1 | Local: binds to a symbol in an enclosing scope in the same file | 1.0 |
| 2 | Import-directed: the file imports the name and the specifier resolves to an indexed file | 0.9 |
| 3 | Receiver-typed: `x.foo()` where `x`'s type is syntactically known and `Foo` has `foo` | 0.7 |
| 4 | Unique global: exactly one symbol with that name in the repo | 0.6 |
| 5 | Ambiguous global: N candidates, edges to all, capped at `max_fanout` | 0.4 / N |
| — | No candidate | stays in `unresolved_refs` |

Resolution is **within one repo**. Cross-repo linking happens only through endpoints (§9) — a Rust symbol
and a TypeScript symbol are never joined by name, which would be noise.

Module specifier resolution is deliberately shallow: relative joins, `tsconfig` `paths`, `package.json`
`exports`, Python package dirs, Rust `mod`/`crate` roots. We do not walk `node_modules` or
`site-packages`; external symbols stay unresolved by design.

**Deferred enrichment:** SCIP/LSIF output, where a project already produces it, can upgrade edges to
confidence 1.0. The schema accommodates it; no toolchain is ever required, which is what preserves G5.

---

## 11. Incremental sync

### 11.1 Change detection

`sync()` compares `(size, mtime_ns)` against `files`; on mismatch it hashes and compares `content_hash`
(a touched-but-identical file costs one hash, no parse). In a git repo it can instead diff `HEAD` plus
`git status --porcelain` for a much smaller candidate set, falling back to a full walk when the repo is
dirty in ways git does not report.

`--watch` uses `notify` with 50 ms debouncing per path; editors that write via rename-into-place are
handled by treating create-after-delete within the window as a modify.

### 11.2 Per-file update

For each changed file `F`, in one transaction against the appropriate layer:

1. Re-parse and re-extract → `FileFacts`.
2. `DELETE FROM {symbols,edges,endpoints,endpoint_calls,unresolved_refs} WHERE file_id = F`, then insert.
   (In an overlay, a deleted file writes a tombstone instead.)
3. Compute `Δnames` — the symmetric difference of names `F` defines, before vs. after.
4. Re-resolve: refs originating in `F`; every `unresolved_refs` row whose name ∈ `Δnames`; and edges into
   `F`'s symbols whose name ∈ `Δnames`.
5. Compute `Δsignatures` — the symmetric difference of endpoint and call signatures `F` contributes.
   Re-run the §9.2 join for those signatures only.

Steps 3 and 5 are what bound the work. Editing a function body yields `Δnames = ∅` and
`Δsignatures = ∅`: nothing outside `F` is touched. Changing a route path yields one signature pair and
re-joins only those, across all repos — which is cheap because the join is an indexed equality lookup.

### 11.3 Correctness invariants

Two property tests, over random edit sequences on fixture repos:

```
sync(apply_edits(repo))        ≡ index_from_scratch(apply_edits(repo))
read_at(worktree_overlay(W))   ≡ index_from_scratch(worktree_checkout(W))
```

The second is the one that matters most here: it asserts that the overlay-plus-fallback view is
indistinguishable from having indexed the worktree's actual files directly. Every layer-resolution bug
is otherwise a silent-wrong-answer bug, and silent wrong answers to an agent are worse than no index.

---

## 12. Performance

Measured on an 8-core laptop; a "repo" is ~100k LOC mixed Rust/TypeScript.

| Metric | Target |
|--------|--------|
| Cold index, one repo | < 10 s wall |
| `sync` with no changes | < 200 ms |
| Single-file edit → committed to overlay | < 50 ms p95 |
| Point query (defs, refs) | < 5 ms p95 |
| 2-hop caller traversal | < 20 ms p95 |
| Cross-repo endpoint match, 20 repos | < 50 ms p95 |
| Full endpoint re-match, 20 repos | < 2 s |
| DB size | < 15% of indexed source bytes |
| Peak RSS during cold index | < 500 MB |

Techniques: rayon over files for phase 1; one writer thread draining an `mpsc`; `PRAGMA journal_mode=WAL,
synchronous=NORMAL, mmap_size=256MB, busy_timeout=5000`; prepared statements reused across a batch; one
transaction per ~64 files cold, per-file on sync.

Criterion benches in `crates/ckg-index/benches/` run against vendored fixture repos at three sizes, plus
a synthetic multi-repo fixture for the matching benchmark, so regressions surface as numbers in CI.

---

## 13. API and CLI

```rust
let idx = Index::open(Scope::Worktree(path))?;   // or Scope::Repo, Scope::Global
idx.sync()?;

// intra-repo
let sym   = idx.search("list_lines")?[0].id;
let up    = idx.callers(sym, Depth(2))?;
let blast = idx.impact_of(&[path!("src/routes.rs")])?;

// cross-repo
let served = idx.endpoint_of(sym)?;                       // handler → Endpoint
let who    = idx.endpoint_callers(sym, MIN_CONF)?;        // handler → calls, all repos
let deps   = idx.service_graph(Depth(2))?;                // Service → Service
let orphan = idx.unmatched_calls(Scope::Repo(repo))?;

let pack = idx.context_pack(&[sym], Budget::tokens(4_000))?;
```

`context_pack` is the agent-facing primitive: given seeds and a token budget, expand the neighborhood
(definition → callees → callers → **the endpoint it serves or calls, and that endpoint's counterpart in
the other repo**), rank by confidence, hop distance, and kind, and emit ordered `(repo, path, line_range)`
slices that fit. Including the cross-repo hop is the point — that is context an agent cannot get by
grepping the repo it is in.

```
ckg repo add <path> | ckg repo rm <id> | ckg repo list
ckg service discover [--write] | ckg service list
ckg sync [--watch] [--worktree <path>]
ckg search <query> [--kind fn] [--repo <id>]
ckg refs <symbol> [--worktree <path>] [--min-conf F]
ckg callers <symbol> [--depth N]
ckg endpoints [--service S] [--uncalled]
ckg calls [--service S] [--unmatched]
ckg endpoint-callers <symbol|signature>
ckg service-graph [--depth N] [--format dot]
ckg impact <path>... | ckg context <symbol>... [--tokens N]
ckg doctor
```

Every command takes `--format {text,json}` and `--worktree <path>`. The JSON shape is generated from the
same serde types the eventual N-API surface returns (§15), so the two cannot drift.

---

## 14. Testing

| Layer | Approach |
|-------|----------|
| Extractors | Golden `insta` snapshots of `FileFacts` per language fixture; grammar upgrades become reviewable diffs |
| Route/call extraction | A fixture app per framework (12+), asserting the full endpoint set — the highest-churn surface |
| URL evaluation | Table-driven: expression → expected `UrlValue` → expected signature, including the partial cases |
| Matching | Synthetic multi-repo fixture with hand-annotated expected `CALLS_ENDPOINT` edges per confidence tier |
| Layers | Property test §11.3 invariant 2, plus explicit tombstone, dangling-edge, and base-drift cases |
| Incremental | Property test §11.3 invariant 1 |
| Perf | Criterion in CI with a regression threshold |
| Robustness | `cargo-fuzz` over mutated source — parse errors must never panic |

Fixture repos are vendored (small, license-clean), so tests are hermetic and offline.

---

## 15. Deferred: JavaScript wrapper for pi

Not in v1 (M7). Recorded so the core does not paint itself into a corner.

**Binding layer:** `crates/ckg-napi` using [napi-rs](https://napi.rs/) (N-API, so one binary spans Node
versions), with prebuilt per-platform binaries as optional dependencies — no node-gyp on the user's
machine. Indexing and queries run on napi's threadpool via `AsyncTask`, never the event loop; `--watch`
maps to a `ThreadsafeFunction`.

**pi integration**, in this order:

1. **MCP stdio server first** (`ckg-mcp`, a Rust binary — no JS at all). Tools: `ckg.search`,
   `ckg.callers`, `ckg.endpoint_callers`, `ckg.service_graph`, `ckg.context`. Works with pi's MCP
   configuration and every other MCP client, for the cost of one small crate.
2. **Native pi extension second** (`bindings/node` wrapping `ckg-napi`), registering tools in-process to
   avoid the subprocess hop and per-tool token overhead, and hooking file-write events to keep the
   worktree overlay synced as the agent edits.

> Open item: pi's extension API should be verified against its current docs before this phase — the
> outline above comes from package/ecosystem descriptions, not a read of the API reference. The
> MCP-first ordering makes step 2 optional if that API is in flux.

**What v1 must hold for this to stay additive:** stable serde JSON for all results; no `panic!` across
the boundary (typed error enum → JS `Error` subclass); `Index` is `Send + Sync` with no thread-local or
global state in `ckg-query`; no `println!` below `ckg-cli` — diagnostics go through `tracing`.

---

## 16. Risks and open questions

| Risk | Mitigation |
|------|-----------|
| **URL reconstruction rate too low** — the feature lives or dies here | `ckg doctor` tracks it per repo and framework from M3; wrapper propagation (§8.5); OpenAPI preferred where present; `ckg:calls` annotation escape hatch |
| **Signature collisions** — `GET /health` in every service | Confidence tiers fan out rather than guess; `base_expr` → service mapping is the disambiguator; specificity tie-break |
| Route extraction misses a framework's idioms | A fixture app per framework, asserting the full endpoint set; partial extraction is reported, not silent |
| Global DB corruption takes out every repo at once | Overlays attach read-only; schema+grammar fingerprint forces rebuild over migration; rebuild is cheap by design |
| Global DB spans work and personal code | Explicit `ckg repo add`; `--store` to partition; `ckg repo rm` purges |
| Grammar ABI churn | Pinned grammar versions; fingerprint in `meta`; snapshot tests catch drift |
| Monorepo scale (millions of LOC) | v1 targets repos to ~1M LOC; sharding by workspace member is a v2 question |

**Open questions**

1. **Service ↔ repo cardinality.** Designed as N services per repo, discovered from manifests, defaulting
   to one service = the whole repo. Confirm that matches your monorepo reality — if services are always
   1:1 with repos, `Service` collapses into `Repo` and §9.1 gets simpler.
2. **Is `config.toml` required or advisory?** Designed as advisory: `ckg service discover` seeds it, and
   matching degrades to tier 3 without it. The stricter alternative (refuse to match unregistered
   services) trades recall for precision.
3. Should `context_pack` ranking be pluggable? Leaning fixed and well-tested in v1; a `Ranker` trait once
   there is usage data.
4. gRPC/GraphQL/queues: the `protocol` discriminator reserves room. Which one is next, if any?
5. Embeddings: a `symbol_embeddings` table with `sqlite-vec` would enable hybrid retrieval. Out of scope,
   but the symbol table is the natural join key — worth not precluding.

---

## 17. Milestones

| Milestone | Contents | Exit criterion |
|-----------|----------|----------------|
| **M0 — Skeleton** | Workspace, `ckg-core` types, CI | `cargo test` green |
| **M1 — Parse & extract** | Walker, parser pool, Rust + TypeScript symbol extractors | `FileFacts` snapshots correct for fixtures |
| **M2 — Global store** | `global.db`, schema, `repos`, multi-repo cold index | 3 repos indexed; `ckg repo list` accurate |
| **M3 — HTTP surface** | `routes.scm`/`calls.scm`, URL evaluator, normalization | Reconstruction rate > 80% on fixture apps |
| **M4 — Cross-repo matching** | Services, config discovery, the §9.2 join, confidence tiers | `endpoint-callers` correct on the multi-repo fixture |
| **M5 — Worktree layers** | Overlay DBs, ATTACH, shadow views, tombstones, dangling edges | Property test §11.3 invariant 2 green |
| **M6 — Incremental & scale** | `sync`, watch, `Δnames`/`Δsignatures`, Python + Go | Single-file edit < 50 ms p95; invariant 1 green |
| **M7 — Agent surface** | `context_pack` with the cross-repo hop, then `ckg-mcp`, then `ckg-napi` + pi | pi answers a cross-repo endpoint question over MCP |

M3 and M4 are sequenced early and deliberately: they carry the design risk (§16, first two rows), and
they are what makes the project worth building rather than another symbol index. M5 depends on nothing
in M3/M4 and can run in parallel if there are two people.
