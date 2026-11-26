# Changelog

All notable changes to RefDex are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- **The Neo4j connection in Settings.** The Neo4j settings have their own section, **Extensions › RefDex › Neo4j**: server address, username and, new, `refdex.neo4j.password`. That setting keeps the password as plain text in your user settings, never a workspace's. When it is empty, RefDex uses the password in secret storage, as before. The RefDex panel has a **Neo4j Settings** button, and it updates as soon as a setting changes. A Neo4j address that isn't a Bolt address is flagged in the Settings editor.

## [0.3.0] - 2026-11-15

### Added

- **Load into Neo4j.** **RefDex: Load into Neo4j…**, also a button in the RefDex panel, loads the index into Neo4j as a graph: files and symbols, with their declarations, calls, base types, type references and imports. Each workspace folder becomes a repository of an app named after the workspace, so the folders of a multi-root workspace can be queried together, and loading a folder again replaces only its part. Loading runs in the background with progress and can be cancelled. By default RefDex connects to Neo4j on this computer (`neo4j://localhost:7687`, user `neo4j`, password `refdex-local`), which the Docker Compose setup in the README starts. **RefDex: Connect to Neo4j…** switches to your own server or Neo4j Aura. The password is kept in VS Code's secret storage, never in settings. **RefDex: Neo4j Starter Queries…** offers 13 ready-to-run queries for people new to Cypher, written with real names from the code; each load also stores them in Neo4j as `(:StarterQuery)` nodes. New settings: `refdex.neo4j.uri`, `refdex.neo4j.username`, `refdex.neo4j.database`, `refdex.neo4j.app` and `refdex.neo4j.includeExternal`.

- **`get_context`: a small overview of the code a task touches** (RefDex v2, first step). Given the task in words, the AI gets the code of the methods it names and the signatures of what they call and what calls them, packed into a token budget (default 1,500, at most 3,000; larger requests are reduced, not refused). Code close to the task gets more detail; code further out gets a signature or just its name. It can also start from names the AI passes, or from the symbols changed in git. Mirrored source trees (such as Guava's `android/` copy) are shown once. The plan is in `docs/refdex-v2-plan.md`.
- **Blast radius for AI assistants.** `find_references` now shows two levels of callers by default (`depth` 1–5): callers of the callers, including calls through the interfaces and base methods a method implements, and the tests that reach it. Two levels found every answer the index can reach on Guava; deeper only made answers bigger. In the Guava benchmark, questions about callers and tests cost 12% less with RefDex, and finding the tests that reach a method through helpers 20–31% less. When calls the index couldn't link may lead to the method (for example a call on a value whose type is a generic parameter), the answer says the blast radius may be incomplete and shows one.

### Changed

- **How RefDex guides AI assistants.** The instructions now point to `find_references` first, for "who calls", "which tests" and "what breaks" questions; `get_context` is described as a small overview for unfamiliar code rather than the first call. In the benchmark, agents told to use RefDex called `get_context` with 8,000–12,000-token budgets, and those answers stayed in every later request: flow questions cost 17–25% more. Its budget is now capped at 3,000 tokens.
- **Fewer round trips for AI assistants.** Each tool call makes the assistant re-send the whole conversation, so answers now include what it would ask for next: `get_symbol_source` reads several symbols in one call (`qualified_names`), `search_symbols` includes the code of a single exact match, and `find_references` includes the code of the first callers (whole when short, otherwise around the call).
- **Calls through declared types are linked** in Java and C#: `source.copyTo(sink)` on a typed parameter or local variable (also `var x = new Foo()`), `this.store.save()` on a field, `segmentFor(h).put(…)` on a method's return value, and chains of them. On Guava this links 24% more calls, and `find_references` finds callers it used to miss. C# null-conditional calls (`x?.Save()`) are now found at all. The index is rebuilt once after updating.
- **Smaller answers.** File outlines of very large files show names only, or only their types, instead of every signature, and `find_references` lists at most 15 lines that only match by name, then counts the rest per file.
- **Tool definitions** take about 1,300 tokens per AI request, instructions included (about 250 of them for `get_context`). In Claude Code, which loads MCP tool definitions only when first used, that costs one extra step per session instead.

### Fixed

- Calls through an interface (`store.save()` where both `Store` and `DiskStore` declare `save`) are now linked to the interface method, so `find_references` finds them.
- In Java, `import static a.Util.x` no longer makes every member of `Util` visible, which could link calls to the wrong method.
- The index is rebuilt once after this update, automatically (it now records each symbol's size, for `get_context`'s budget). The "no index" message also explains what to do in JetBrains IDEs.

## [0.1.3] - 2026-09-25

### Added

- **Tools only where they pay off.** RefDex's tool definitions are sent with every AI request, about 1,200 tokens. On a small codebase, reading files costs less than that. RefDex now offers its tools only once the indexed code reaches about 100,000 tokens (roughly 400 KB of source).
  - Below that, Copilot doesn't start RefDex, Claude Code sees no RefDex tools, and RefDex doesn't offer to connect Claude Code.
  - Tools switch on by themselves once the codebase grows past the threshold, even while an assistant is running.
- New settings to control this: `refdex.aiTools` (`auto`, `always` or `never`) and `refdex.aiToolsMinTokens`.
- The status bar report and the RefDex panel show whether AI tools are on, and why.
- The log shows, for each AI client that connects, whether it got the tools.

### Fixed

- After a settings change, the status bar no longer shows "not indexed" for a moment while RefDex restarts.

### Changed

- The index records each file's size, so an existing index is rebuilt once after updating.

## [0.1.2] - 2026-09-25

### Changed

- New icons for the activity bar and status bar: a database with `</>` and a lightning bolt, matching the extension icon.
- The Marketplace page now explains what RefDex is, how it saves tokens, and how it handles large codebases. It also lists every tool, command and setting.

## [0.1.1] - 2026-09-25

The first full release.

### Added

- **Code index.** Every class, interface, enum, function, method, property and field in TypeScript, Python, Java and C# goes into a local SQLite database, with signatures, doc comments and line ranges.
  - Imports are resolved: TypeScript path aliases, barrel re-exports and monorepo packages; Python packages and `src/` layouts; Java packages; C# namespaces and `global using`.
  - C# partial classes spread over several files count as one type.
- **Call graph.** Calls, subclasses, interface implementations and type references are linked to the declarations they mean.
- **Stays up to date by itself.** Files are re-indexed as you save, create or delete them. Only what changed is parsed again, and indexing runs in the background.
- **Tools for AI assistants, over MCP:**
  - `search_symbols`: find code by name.
  - `get_file_outline`: a file's imports and signatures, without the bodies.
  - `get_symbol_source`: one symbol's code, read from disk. With `with_callees`, it also lists the signatures of what it calls.
  - `find_references`: every use of a symbol, with the method it's used in.
  - `get_repo_map`: the most-used code, ranked by PageRank and trimmed to a token budget.
- **AI client setup.** RefDex registers itself with GitHub Copilot agent mode when Copilot Chat is installed. **RefDex: Connect Claude Code…** adds it to Claude Code, either for you alone or in `.mcp.json`.
- **Multi-root workspaces.** **RefDex: Select Workspace Folder…** picks the folder RefDex indexes and serves. Each folder keeps its own index.
- **Status bar report.** Symbols per language, resolved imports, linked uses, connected AI clients, and their tool calls with an estimate of the tokens returned.
- **RefDex panel** with the current configuration and the common actions.
- **Log.** **RefDex: Show Log** lists every AI tool call with its arguments, timing and size, and every query to the index.
- **Database access.** **Search Symbols**, **Open Database…**, **Browse Database** and **Export Table to CSV…**.
- **Settings:** `refdex.include`, `refdex.exclude`, `refdex.languages` and `refdex.watch`.

[Unreleased]: #unreleased
[0.3.0]: #030---2026-11-15
[0.1.3]: #013---2026-09-25
[0.1.2]: #012---2026-09-25
[0.1.1]: #011---2026-09-25
