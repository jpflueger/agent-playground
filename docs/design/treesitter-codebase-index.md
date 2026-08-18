# Design: Tree-sitter Codebase Index in a Local Knowledge Graph

**Status:** Draft / proposed
**Author:** j12r@pm.me
**Date:** 2026-08-18
**Working name:** `ckg` (code knowledge graph)

---

## 1. Summary

`ckg` is a Rust workspace that parses a source tree with [tree-sitter](https://tree-sitter.github.io/),
extracts symbols and the relationships between them, and stores the result as a **property graph in a
single local file**. It exposes a Rust library API and a CLI for structural queries — "who calls this",
"what breaks if I change this file", "give me the smallest coherent slice of code around these symbols".

The primary consumer is a coding agent that needs precise, cheap, structural context instead of grep
output or a vector-store guess. A JavaScript wrapper for the [pi coding agent](https://www.npmjs.com/package/@mariozechner/pi-coding-agent)
is an explicitly **deferred** second phase (§11) — the Rust core is designed with an FFI-friendly
boundary so that phase is additive, not a rewrite.

Everything runs locally. No network calls, no external services, no build system invocation.

---

## 2. Goals and non-goals

### Goals

| # | Goal |
|---|------|
| G1 | Index a 100k-LOC polyglot repo from cold in seconds, not minutes |
| G2 | Incremental re-index of a single edited file in well under a frame budget (~50 ms) |
| G3 | Answer structural queries (defs, refs, callers, callees, impact) without re-parsing |
| G4 | Work on code that does not compile, is mid-edit, or has missing dependencies |
| G5 | Single-file, embedded, zero-daemon storage that can be deleted and rebuilt at any time |
| G6 | Clean library boundary suitable for FFI (N-API) and for an MCP server |
| G7 | Add a new language by adding a grammar + a `.scm` query file, not by writing Rust |

### Non-goals (v1)

- **Not a type checker.** Name resolution is heuristic and confidence-scored (§7). We accept imprecision
  in exchange for working on broken code with no toolchain.
- **Not a semantic/vector search engine.** Embeddings are complementary, not part of v1 (§13).
- **Not a language server.** No hover, completion, or diagnostics; no LSP protocol surface.
- **Not multi-repo or hosted.** One index per repository root, on one machine.
- **No cross-language edges.** A TS file calling a Rust binary is not an edge in v1.

### Success criteria

An agent asking "what is affected by changing `parse_manifest`?" gets a ranked, span-accurate answer
in one query, and the answer stays correct after the user edits three files.

---

## 3. Architecture overview

```mermaid
flowchart LR
    A[Repo walk<br/>ignore rules] --> B[Language detect]
    B --> C[tree-sitter parse<br/>rayon parallel]
    C --> D[Query-based extract<br/>tags.scm per lang]
    D --> E[Per-file fact batch<br/>symbols, imports, refs]
    E --> F[Resolver<br/>name -> symbol id]
    F --> G[(GraphStore<br/>SQLite file)]
    G --> H[Query layer<br/>traversal, context packing]
    H --> I[CLI]
    H --> J[Rust lib API]
    H -.deferred.-> K[N-API / MCP]
```

The pipeline is deliberately split into an **embarrassingly parallel phase** (walk → parse → extract,
no cross-file dependencies) and a **global phase** (resolve → write). This split is what makes both
cold indexing fast and incremental updates cheap, because phase 1 for one file is independent of every
other file.

### Crate layout

```
crates/
  ckg-core/      # ids, spans, symbol kinds, errors, config types. No I/O.
  ckg-lang/      # grammar registry, embedded .scm queries, per-language extractors
  ckg-store/     # GraphStore trait + SQLite backend + migrations
  ckg-index/     # walker, parser pool, extraction, resolver, sync engine
  ckg-query/     # traversal, ranking, context packing
  ckg-cli/       # `ckg` binary (clap)
  ckg-napi/      # DEFERRED (§11): napi-rs bindings
  ckg-mcp/       # DEFERRED (§11): stdio MCP server
bindings/node/   # DEFERRED (§11): npm package wrapping ckg-napi
```

Dependency direction is strictly downward: `core <- lang <- index -> store`, `query -> store`,
`cli -> {index, query}`. Nothing below `ckg-index` knows about the filesystem walker; nothing below
`ckg-store` knows about SQL.

---

## 4. Ingestion pipeline

### 4.1 Discovery

`ignore::WalkBuilder` (the crate behind ripgrep) gives us `.gitignore`, `.ignore`, and global git
excludes for free, plus parallel traversal. On top of it:

- A `.ckgignore` file, same syntax, for index-specific exclusions (fixtures, vendored code).
- Hard skips: files > `max_file_bytes` (default 2 MiB), files that fail a UTF-8 check, files whose
  first 1 KiB has a zero byte (binary), and files with > 5000 chars on one line (minified bundles —
  tree-sitter handles them but the resulting nodes are worthless).
- Symlinks are not followed by default; when enabled, a visited-inode set breaks cycles.

### 4.2 Language detection

Extension map first (`.rs` → rust, `.tsx` → tsx), then shebang sniffing for extensionless executables,
then give up and record the file as `lang = unknown` with no symbols. Files are still tracked as nodes
even when unparsed, so path-level queries and impact analysis stay complete.

### 4.3 Parsing

One `tree_sitter::Parser` per rayon worker thread, held in a thread-local pool and reused — parser
construction is not free and grammars are `Send` but parsers are not shared. Old trees are retained
per file in the sync engine's LRU so that incremental edits use `Parser::parse(src, Some(&old_tree))`.

Parse failures are not fatal. Tree-sitter produces a tree with `ERROR` nodes for broken input; we
extract whatever matched and set `parse_status = partial`, which is surfaced in query results so a
consumer knows the file's facts are incomplete.

### 4.4 Extraction

Extraction is driven by tree-sitter **queries** (`.scm` files) compiled at startup and embedded in the
binary via `include_str!`. We follow the community `tags.scm` capture convention so upstream grammar
queries can be adopted with light editing:

```scheme
; crates/ckg-lang/queries/rust/tags.scm  (excerpt)

(function_item
  name: (identifier) @name) @definition.function

(struct_item
  name: (type_identifier) @name) @definition.struct

(impl_item
  trait: (type_identifier) @name.trait
  type: (type_identifier) @name.type) @definition.impl

(call_expression
  function: [(identifier) @name
             (field_expression field: (field_identifier) @name)]) @reference.call

(use_declaration) @import
```

A small per-language Rust `Extractor` interprets the captures: it builds the fully-qualified name
(walking enclosing `mod`/`class`/`impl` captures), computes visibility, grabs the signature text span,
and attaches the preceding doc comment. This is the only per-language Rust code, and it is typically
under 200 lines. **Adding a language that follows the common conventions requires only a `.scm` file
plus a registry entry** (G7).

Output of extraction is a `FileFacts` value — pure data, no ids resolved yet:

```rust
pub struct FileFacts {
    pub path: RepoPath,
    pub lang: Lang,
    pub content_hash: Blake3Hash,
    pub symbols: Vec<RawSymbol>,   // kind, name, fqn, span, sig, doc, parent index
    pub imports: Vec<RawImport>,   // raw specifier, alias, span
    pub refs:    Vec<RawRef>,      // kind (call/type/read), name, span, enclosing symbol index
}
```

### 4.5 Storage of source text

**We do not store file contents in the graph.** Symbols carry `(start_byte, end_byte, start_line,
end_line)` and the file's content hash. Snippet retrieval reads from disk and verifies the hash;
a mismatch marks the file stale and triggers a sync rather than returning wrong text. This keeps the
database small (§9) and makes "index says X, disk says Y" impossible to serve silently.

---

## 5. Graph schema

### 5.1 Node types

| Node | Key attributes |
|------|----------------|
| `File` | path, lang, content_hash, size, mtime, parse_status |
| `Symbol` | kind, name, fqn, signature, visibility, span, doc, file_id, parent_id |
| `Import` | raw specifier, alias, resolved_file_id?, span |

`Symbol.kind` ∈ { `function`, `method`, `class`, `struct`, `enum`, `interface`, `trait`, `impl`,
`type_alias`, `constant`, `variable`, `field`, `module`, `macro` }. The kind set is shared across
languages and deliberately coarse; language-specific nuance lives in `Symbol.attrs` (a small JSON blob)
rather than in new kinds, so queries stay language-agnostic.

### 5.2 Edge types

| Edge | From → To | Notes |
|------|-----------|-------|
| `CONTAINS` | File → Symbol, Symbol → Symbol | Lexical nesting; the spine of the graph |
| `IMPORTS` | File → File | Only when the specifier resolves to an indexed file |
| `CALLS` | Symbol → Symbol | Carries call-site span + confidence |
| `REFERENCES` | Symbol → Symbol | Type mentions, field reads, non-call uses |
| `EXTENDS` | Symbol → Symbol | Class inheritance |
| `IMPLEMENTS` | Symbol → Symbol | Rust impl-of-trait, TS `implements`, Go structural (deferred) |
| `DEFINED_IN` | Symbol → File | Denormalized inverse of `CONTAINS` for query speed |

Every edge carries `confidence: f32` (§7) and, where meaningful, the span of the syntax that produced
it, so a consumer can jump to the exact call site.

### 5.3 Identity

IDs are content-addressed, not auto-incremented:

```
symbol_id = blake3(repo_relative_path || 0x00 || kind || 0x00 || fqn || 0x00 || ordinal)[0..8] as i64
```

`ordinal` disambiguates overloads/duplicates within a file. The consequence that matters: **editing a
function body does not change its id**, so inbound edges from other files survive a re-index of that
file untouched. Renaming or moving a symbol does change the id — that is correct, it is a different
symbol, and the delete/insert falls out naturally.

### 5.4 SQL schema (SQLite backend)

```sql
CREATE TABLE files (
  id            INTEGER PRIMARY KEY,
  path          TEXT NOT NULL UNIQUE,
  lang          TEXT NOT NULL,
  content_hash  BLOB NOT NULL,
  size          INTEGER NOT NULL,
  mtime_ns      INTEGER NOT NULL,
  parse_status  INTEGER NOT NULL,          -- 0 ok, 1 partial, 2 skipped
  indexed_at    INTEGER NOT NULL
);

CREATE TABLE symbols (
  id         INTEGER PRIMARY KEY,          -- content-addressed
  file_id    INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  parent_id  INTEGER,                      -- nesting, NULL at file scope
  kind       INTEGER NOT NULL,
  name       TEXT NOT NULL,
  fqn        TEXT NOT NULL,
  signature  TEXT,
  visibility INTEGER NOT NULL,
  doc        TEXT,
  attrs      TEXT,                         -- JSON, language-specific extras
  start_byte INTEGER NOT NULL, end_byte INTEGER NOT NULL,
  start_line INTEGER NOT NULL, end_line INTEGER NOT NULL
);
CREATE INDEX symbols_by_file ON symbols(file_id);
CREATE INDEX symbols_by_name ON symbols(name);
CREATE INDEX symbols_by_fqn  ON symbols(fqn);

CREATE TABLE edges (
  src        INTEGER NOT NULL,
  dst        INTEGER NOT NULL,
  kind       INTEGER NOT NULL,
  file_id    INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  start_byte INTEGER, end_byte INTEGER, start_line INTEGER,
  confidence REAL NOT NULL DEFAULT 1.0,
  PRIMARY KEY (src, dst, kind, file_id, start_byte)
) WITHOUT ROWID;
CREATE INDEX edges_out ON edges(src, kind);
CREATE INDEX edges_in  ON edges(dst, kind);      -- reverse traversal, the common agent query

-- References that did not resolve to a symbol yet (or ever).
CREATE TABLE unresolved_refs (
  file_id    INTEGER NOT NULL REFERENCES files(id) ON DELETE CASCADE,
  from_sym   INTEGER,
  name       TEXT NOT NULL,
  ref_kind   INTEGER NOT NULL,
  start_byte INTEGER NOT NULL, end_byte INTEGER NOT NULL, start_line INTEGER NOT NULL
);
CREATE INDEX unresolved_by_name ON unresolved_refs(name);

CREATE VIRTUAL TABLE symbols_fts USING fts5(
  name, fqn, doc, content='symbols', content_rowid='id', tokenize='trigram'
);
```

`edges` uses the `file_id` of the *edge-producing* file, not of either endpoint. That is what makes
per-file invalidation a single `DELETE FROM edges WHERE file_id = ?` — an edge is owned by the file
whose source text asserts it.

`unresolved_refs` is retained, not discarded. It is both the retry queue for the resolver and the honest
answer to "we saw this name and could not place it", which an agent can still use.

---

## 6. Storage choice

**Decision: SQLite via `rusqlite` (bundled), with a `GraphStore` trait so the backend is swappable.**

| Option | Pros | Cons | Verdict |
|--------|------|------|---------|
| **SQLite (chosen)** | One file; ubiquitous; WAL for concurrent readers; FTS5 for free; recursive CTEs handle traversal; trivially inspectable with any SQL tool; excellent Rust support | Graph traversal is hand-written SQL, not a graph language; deep traversals cost more than a native graph engine | ✅ |
| CozoDB (embedded Datalog) | Real recursive Datalog, elegant for transitive queries, embedded | Younger, smaller ecosystem, another query language for contributors to learn, less predictable perf profile | Revisit if traversal SQL becomes the bottleneck |
| Oxigraph / RDF triples | Standard model, SPARQL | Impedance mismatch — our data is a property graph with spans, and triple-per-attribute inflates row count badly | ✗ |
| `sled` / `redb` (raw KV) | Fastest writes, full control | We would be writing indices, transactions, and a query planner ourselves | ✗ |
| Neo4j / any server | Best graph queries | Violates "local, embedded, no daemon" (G5) | ✗ |

Our traversals are shallow and highly selective (1–3 hops from a handful of seeds), which is precisely
where SQL with a good reverse index is fine and where a graph engine's advantage is smallest. The
`GraphStore` trait keeps the escape hatch open:

```rust
pub trait GraphStore: Send + Sync {
    fn apply(&self, batch: WriteBatch) -> Result<()>;          // atomic, per-file
    fn file_by_path(&self, p: &RepoPath) -> Result<Option<FileRow>>;
    fn symbols_in(&self, f: FileId) -> Result<Vec<Symbol>>;
    fn neighbors(&self, of: SymbolId, kinds: EdgeKindSet, dir: Direction) -> Result<Vec<Edge>>;
    fn resolve_name(&self, name: &str, hint: ScopeHint) -> Result<Vec<SymbolId>>;
    fn search(&self, q: &str, limit: usize) -> Result<Vec<Symbol>>;
}
```

Location: `<repo>/.ckg/index.db` by default, with `--store-dir` to relocate (e.g. into
`$XDG_CACHE_HOME/ckg/<repo-hash>/`) for people who dislike files in their tree. `.ckg/` is added to
`.git/info/exclude` on init rather than to the user's `.gitignore`.

Schema versioning: a `meta` table holds `schema_version` and `grammar_fingerprint` (hash of all
grammar ABI versions + `.scm` contents). Either changing forces a full rebuild — cheap enough (G1)
that migration code is not worth writing.

---

## 7. Name resolution

This is the hard part and the main source of imprecision. The strategy is a tiered cascade, and every
resolved edge records which tier produced it as a confidence score.

| Tier | Rule | Confidence |
|------|------|-----------|
| 1 | Local: the name binds to a symbol in an enclosing scope in the same file | 1.0 |
| 2 | Import-directed: the file imports the name, and the specifier resolves to an indexed file that defines it | 0.9 |
| 3 | Receiver-typed: `x.foo()` where `x`'s declared type is known syntactically (`let x: Foo`, `x = Foo()`) and `Foo` has a `foo` member | 0.7 |
| 4 | Unique global: exactly one symbol with that name in the whole repo | 0.6 |
| 5 | Ambiguous global: N candidates; emit edges to all of them | 0.4 / N, capped at `max_fanout` (default 8) |
| — | No candidate | row stays in `unresolved_refs` |

Module specifier resolution is per-language and deliberately shallow: relative path joins plus
`tsconfig` `paths`, `package.json` `exports`, Python package directories, Rust `mod`/`crate` roots.
We do **not** walk `node_modules` or `site-packages` in v1 — external symbols are unresolved by design,
which keeps the index about *this* codebase.

Consumers filter on confidence. The default for `callers`/`impact` is `>= 0.6`; an agent can widen to
`>= 0.4` to trade precision for recall and see the ambiguity flagged in the result.

**Deferred enrichment path:** if a project already has SCIP/LSIF output or a running language server,
those give exact resolution. The schema accommodates this — an enrichment pass can upgrade edges to
confidence 1.0 and clear `unresolved_refs` rows — but no toolchain is *required*, which is what keeps
G4 (works on broken code) true.

---

## 8. Incremental indexing

### 8.1 Change detection

`sync()` walks the tree and compares `(size, mtime_ns)` against `files`; on mismatch it hashes the
content and compares `content_hash` (a touched-but-identical file costs one hash, no parse). In a git
repo it can instead diff `HEAD` + `git status --porcelain` for a much smaller candidate set, falling
back to the full walk when the repo is dirty in ways git does not report (untracked-and-ignored churn).

A `--watch` mode uses `notify` with 50 ms debouncing and coalescing per path; editors that write via
rename-into-place are handled by treating create-after-delete within the debounce window as a modify.

### 8.2 Update algorithm

For each changed file `F`:

1. Re-parse (with the retained old tree when the edit is in-process, otherwise fresh).
2. Re-extract → `FileFacts`.
3. In one transaction: `DELETE FROM symbols WHERE file_id = F`, `DELETE FROM edges WHERE file_id = F`,
   `DELETE FROM unresolved_refs WHERE file_id = F`, then insert the new facts.
4. Compute `Δnames = (names_defined_before ⊕ names_defined_after)` — the symmetric difference of
   exported names.
5. Re-resolve: refs originating in `F`, plus every row in `unresolved_refs` whose `name ∈ Δnames`,
   plus edges *into* symbols of `F` whose name is in `Δnames` (those may now be wrong; re-resolve from
   the owning file's retained ref rows).

Step 4 is the key to bounded work. Editing a function body yields `Δnames = ∅`, so nothing outside `F`
is touched at all. Renaming a public function yields a `Δnames` of size 2 and re-resolves only the
references that mention those names, found via `unresolved_by_name` / `symbols_by_name`.

Deleted files: cascade delete on `files` removes symbols and file-owned edges; inbound edges from other
files are removed by the same `edges.file_id` ownership rule only when those files are re-resolved, so
deletion also pushes the deleted file's exported names through step 5.

### 8.3 Correctness invariant

A property test asserts, over random edit sequences on fixture repos:

```
sync(apply_edits(repo)) ≡ index_from_scratch(apply_edits(repo))
```

comparing the full node and edge sets. This is the single most valuable test in the project — every
incremental-indexing bug is a silent-wrong-answer bug otherwise.

---

## 9. Performance targets

Measured on an 8-core laptop against a mixed Rust/TypeScript repo of ~100k LOC:

| Metric | Target |
|--------|--------|
| Cold index, 100k LOC | < 10 s wall |
| `sync` with no changes | < 200 ms |
| Single-file edit → committed | < 50 ms p95 |
| Point query (defs, refs of a symbol) | < 5 ms p95 |
| 2-hop caller traversal | < 20 ms p95 |
| DB size | < 15% of indexed source bytes |
| Peak RSS during cold index | < 500 MB |

Techniques: rayon over files for phase 1; one writer thread draining an `mpsc` of per-file batches;
`PRAGMA journal_mode=WAL, synchronous=NORMAL, mmap_size=256MB`; prepared statements reused across a
batch; a single transaction per ~64 files during cold index and per-file during sync.

Criterion benchmarks live in `crates/ckg-index/benches/` and run against vendored fixture repos of
three sizes so regressions show up in CI as numbers, not vibes.

---

## 10. Public API and CLI

### 10.1 Rust library

```rust
let mut index = Index::open(&repo_root, IndexOptions::default())?;
let stats = index.sync()?;                                  // cold or incremental, same call

let hits  = index.search("parse_manifest")?;                // FTS, ranked
let sym   = hits[0].id;

let defs  = index.definition_of(sym)?;
let refs  = index.references_to(sym, MIN_CONFIDENCE)?;      // Vec<Occurrence> with spans
let up    = index.callers(sym, Depth(2))?;                  // Subgraph
let down  = index.callees(sym, Depth(2))?;
let blast = index.impact_of(&[path!("src/manifest.rs")])?;  // symbols reachable from changed file

let pack  = index.context_pack(&[sym], Budget::tokens(4_000))?;
```

`context_pack` is the agent-facing primitive: given seed symbols and a token budget, it expands the
neighborhood (definition → direct callees → direct callers → sibling symbols in the same file),
ranks by edge confidence, hop distance, and symbol kind, then emits ordered `(path, line_range,
snippet)` slices that fit the budget. The ranking function is a single pure, unit-tested function so
its behavior can be tuned without touching traversal.

### 10.2 CLI

```
ckg init [--store-dir DIR]        # create .ckg/, write git exclude
ckg index [--jobs N]              # cold build
ckg sync [--watch]                # incremental
ckg search <query> [--kind fn]    # FTS over names/fqn/docs
ckg refs <symbol> [--min-conf F]
ckg callers <symbol> [--depth N]
ckg impact <path>...
ckg context <symbol>... [--tokens N]
ckg stats | ckg doctor            # counts, unresolved rate, grammar versions
```

Every command takes `--format {text,json}`. The JSON shape is the same as the eventual N-API return
shape (§11) so the two surfaces cannot drift; it is generated from the same serde types.

`ckg doctor` reporting the **unresolved-reference rate per language** is the main quality signal during
development — a language whose extractor is subtly wrong shows up as a resolution cliff.

---

## 11. Deferred: JavaScript wrapper for pi

Not in v1. Recorded here so the core does not paint itself into a corner.

### 11.1 Binding layer

`crates/ckg-napi` using [napi-rs](https://napi.rs/) (N-API, so one binary per platform works across
Node versions). Prebuilt binaries per `(os, arch, libc)` published as optional peer packages
(`@ckg/core-linux-x64-gnu`, `@ckg/core-darwin-arm64`, …) with the wrapper package selecting at load
time — no node-gyp on the user's machine.

Indexing and queries run on napi's threadpool via `AsyncTask`, never on the event loop; `--watch` maps
to a `ThreadsafeFunction` callback. The JS surface is deliberately thin:

```ts
const index = await Ckg.open(repoRoot);
await index.sync();
const pack = await index.contextPack([symbolId], { tokens: 4000 });
```

### 11.2 pi integration

pi is a TypeScript agent distributed on npm, extensible via **pi packages** (extensions, skills,
prompts shared over npm or git) and with first-class **MCP server** support. That gives two viable
surfaces, and the order matters:

1. **MCP stdio server first** (`ckg-mcp`, a Rust binary — no JS needed at all). Tools: `ckg.search`,
   `ckg.refs`, `ckg.callers`, `ckg.impact`, `ckg.context`. This works with pi's MCP configuration and
   with every other MCP client, for the cost of one small crate. Best value per unit of work.
2. **Native pi extension second** (`bindings/node`, wrapping `ckg-napi`). A pi extension can register
   tools in-process, avoiding a subprocess hop and the per-tool token overhead of a large MCP tool list,
   and can hook file-write events to keep the index synced as the agent edits.

> Open item: pi's extension API surface should be verified against its current docs before this phase
> starts — the outline above is from package/ecosystem descriptions, not from a read of the API
> reference. The MCP-first ordering deliberately makes phase 2 optional if that API is in flux.

### 11.3 What v1 must get right for this to be additive

- All query results are serde types with a stable JSON representation (§10.2).
- No `panic!` across the API boundary — everything is `Result` with a typed error enum that maps to a
  JS `Error` subclass.
- `Index` is `Send + Sync`; no thread-local or global state in `ckg-query`.
- No `println!`/`eprintln!` below `ckg-cli`; diagnostics go through `tracing`.

---

## 12. Testing strategy

| Layer | Approach |
|-------|----------|
| Extractors | Golden tests: a fixture file per language, snapshot the extracted `FileFacts` with `insta`. Grammar upgrades show up as reviewable snapshot diffs |
| Resolution | Fixture mini-repos with hand-annotated expected edges, asserted per confidence tier |
| Incremental | Property test of §8.3 (`proptest` over edit sequences), the highest-value test in the suite |
| Store | Round-trip and cascade-delete tests against an in-memory SQLite |
| Perf | Criterion benches in CI with a regression threshold |
| Robustness | Fuzz the extractors with `cargo-fuzz` over mutated source — parse errors must never panic |

Fixture repos are vendored (small, license-clean) rather than fetched, so tests are hermetic and offline.

---

## 13. Risks and open questions

| Risk | Mitigation |
|------|-----------|
| Resolution precision too low to be useful | `ckg doctor` tracks unresolved rate per language from day one; confidence scores let consumers choose their own precision/recall point; SCIP enrichment path is designed in (§7) |
| Grammar ABI churn across tree-sitter releases | Pin grammar crate versions; `grammar_fingerprint` forces rebuild on change; snapshot tests catch behavior drift |
| Per-language extractor sprawl | Query-file-first design (G7); a language is not accepted into the repo without a fixture + snapshot |
| Generated/vendored code drowning the graph | `.ckgignore` plus heuristics (minified detection, `generated by` header sniffing) |
| SQLite traversal too slow for deep queries | `GraphStore` trait keeps CozoDB viable; benches would show it before it bites |
| Monorepo scale (millions of LOC) | v1 targets single repos up to ~1M LOC; sharding by workspace member is a v2 question |

**Open questions**

1. Should `context_pack`'s ranking be a fixed heuristic or pluggable? (Leaning: fixed and well-tested
   in v1; a `Ranker` trait once we have real usage data.)
2. Do we track test→subject edges heuristically (`test_foo` → `foo`, same-name files)? Valuable for
   agents, but noisy. Proposed: yes, as a distinct `TESTS` edge kind at confidence 0.5, opt-in.
3. Embeddings: a `symbol_embeddings` table with `sqlite-vec` would enable hybrid structural+semantic
   retrieval. Out of scope for v1, but the symbol table is the natural join key — worth not precluding.
4. Should the index be shareable (committed or cached in CI)? Content-addressed ids make a merge
   theoretically possible; deferred until someone asks.

---

## 14. Milestones

| Milestone | Contents | Exit criterion |
|-----------|----------|----------------|
| **M0 — Skeleton** | Workspace, `ckg-core` types, CI (fmt/clippy/test) | `cargo test` green on empty crates |
| **M1 — Parse & extract** | Walker, parser pool, Rust + TypeScript extractors, `FileFacts` snapshots | `ckg index --dry-run` prints correct symbols for fixtures |
| **M2 — Store** | SQLite backend, schema, `GraphStore`, cold index end-to-end | 100k LOC indexed in < 10 s; `ckg stats` accurate |
| **M3 — Resolve & query** | Resolver tiers, traversal, FTS, `refs`/`callers`/`impact` CLI | Unresolved rate < 20% on fixture repos |
| **M4 — Incremental** | `sync`, watch mode, property test §8.3 | Single-file edit < 50 ms p95; equivalence test green |
| **M5 — Agent surface** | `context_pack`, JSON output, Python + Go languages | Context pack beats grep baseline on a hand-scored task set |
| **M6 — Deferred (§11)** | `ckg-mcp`, then `ckg-napi` + npm package + pi extension | pi can query the index over MCP |

M0–M5 are the committed scope of this design. M6 is intentionally sequenced after real usage of the
Rust core, so the binding surface is shaped by evidence rather than guesswork.
