# pg_plan_advice vs pg_hint_plan: Architecture, Features, and Project History

A deep comparison of two approaches to influencing the PostgreSQL planner, based on
direct reading of both source trees:

- `pg_plan_advice` — `/Users/suzuki/postgres/contrib/pg_plan_advice` (in-tree contrib module, PG19-era dev branch)
- `pg_hint_plan` — `/Users/suzuki/pg_hint_plan` (v1.9, external extension)

---

## 1. Executive summary

| Dimension | pg_hint_plan | pg_plan_advice |
|---|---|---|
| Nature | External, third-party extension (NTT-origin) | In-tree `contrib` module (co-developed with new core hooks) |
| Author / status | NTT and community; mature, broad version support | Robert Haas (EDB); committed for PostgreSQL 19 |
| Direction | Consume only (you write hints) | Bidirectional: **generate** advice from a plan **and** enforce it |
| Primary goal | Force a specific plan | **Plan stability** + experimentation, "round-trip safe" |
| Input channel | SQL block comment `/*+ ... */` or hint table | GUC `pg_plan_advice.advice`, EXPLAIN option, advisor hook API |
| Enforcement | Copied core code + global `enable_*` GUC toggling | New per-`RelOptInfo` `pgs_mask` + purpose-built planner hooks |
| Estimate control | Yes (`Rows`, `Set`) | No (deliberate non-goal) |
| Generate from existing plan | No | Yes (core feature) |
| Runs on released PostgreSQL | Yes (broad matrix) | No — requires the new core hooks/`pgs_mask` (PG19+) |

The single biggest conceptual difference: **pg_hint_plan is a comment-driven hint *enforcer*;
pg_plan_advice is a hook-native *advice* system that can both produce and apply plan
descriptions, built on a redesigned core "planner strategy mask."**

---

## 2. Origin and code layout

### pg_hint_plan
- Must run on *released, unmodified* PostgreSQL, so much of its design works around the
  absence of suitable core hooks.
- Bulk of logic in one large file `pg_hint_plan.c` (~135 KB), plus two files of code
  **copied from the core planner**:
  - `core.c` (~48 KB) — copies of `standard_join_search`, `join_search_one_level`,
    `make_rels_by_clause_joins`, `join_is_legal`, `try_partitionwise_join`, etc.
  - `make_join_rel.c` (~19 KB) — copies of `make_join_rel`, `populate_joinrel_with_paths`.
  - Kept in sync with core via `update_copied_funcs.pl`.
- Hint comment scanning via a flex scanner (`query_scan.l`).

### pg_plan_advice
- Contains **no copied core code**. Instead it relies on brand-new core hooks plus a new
  core field on `RelOptInfo`.
- Cleanly modularized:
  - `pgpa_scanner.l` / `pgpa_parser.y` — flex/bison grammar for the advice language
  - `pgpa_ast.c` / `pgpa_ast.h` — advice AST
  - `pgpa_identifier.c` — round-trip-safe relation identifiers
  - `pgpa_walker.c` — plan tree walker that **generates** advice
  - `pgpa_planner.c` — enforcement engine (hooks)
  - `pgpa_trove.c` — organized lookup structure for parsed advice
  - `pgpa_output.c` — EXPLAIN integration

---

## 3. Philosophy / data-flow direction

- **pg_hint_plan** is one-directional: you hand-write hints (or store them in a hint table),
  it parses and forces the plan. It cannot look at a good plan and emit the hints to reproduce it.
- **pg_plan_advice** is bidirectional and explicitly **"round-trip safe"**: it can generate an
  advice string from an existing plan (`pgpa_plan_walker`) and enforce that advice on future
  planning cycles, with a guarantee that regenerated advice reproduces the same decisions
  (absent intervening DDL).
- pg_plan_advice adds a formal **"no inference from absence"** rule: removing any piece of advice
  can only *increase* planner freedom. Hence symmetric positive/negative tags
  (`SEMIJOIN_UNIQUE`/`SEMIJOIN_NON_UNIQUE`, `GATHER`/`NO_GATHER`, `PARTITIONWISE(...)`).

---

## 4. Planner integration / enforcement mechanism (the deepest difference)

### pg_hint_plan — hooks + copied code + global GUC toggling
Installs stock hooks available in released PostgreSQL (from `_PG_init`):
- `post_parse_analyze_hook` — capture query string, parse hint comment
- `planner_hook` — top-level entry; push/pop a `HintState`
- `join_search_hook` — drive `Leading`/join method/order via its **copied** join-search chain
- `set_rel_pathlist_hook` — enforce scan-method hints
- `build_simple_rel_hook`, `fmgr_hook`/`needs_fmgr_hook` (PL/pgSQL), `ExecutorEnd_hook`

Enforcement primitive: an **`enforce_mask` of `enable_*` flags** (`ENABLE_SEQSCAN = 0x01`, …).
It manipulates the global `enable_*` GUCs (`set_scan_config_options` / `set_join_config_options`)
around path generation and keeps the surviving paths. Because the planner's static functions
aren't reachable from stock hooks, it **copies** them and patches behavior via macros — brittle
across major releases.

### pg_plan_advice — purpose-built core hooks + per-rel strategy mask
Installs a *new* set of hooks (`pgpa_planner_install_hooks`):
- `planner_setup_hook` / `planner_shutdown_hook` — bracket each planning cycle
- `build_simple_rel_hook` — scan advice (baserel mask)
- `joinrel_setup_hook` — partitionwise decisions
- `join_path_setup_hook` — join order / method / semijoin-uniqueness

Core PostgreSQL was extended (verified in `src/include/nodes/pathnodes.h`) with a
**planner strategy mask**: a new `pgs_mask` field on every `RelOptInfo`, seeded from
`PlannerGlobal.default_pgs_mask` (itself derived from the `enable_*` GUCs). Extensions adjust
per-relation masks via hooks. Relevant bits include:

```
PGS_SEQSCAN, PGS_INDEXSCAN, PGS_INDEXONLYSCAN, PGS_BITMAPSCAN, PGS_TIDSCAN,
PGS_FOREIGNJOIN, PGS_MERGEJOIN_PLAIN, PGS_MERGEJOIN_MATERIALIZE,
PGS_NESTLOOP_PLAIN, PGS_NESTLOOP_MATERIALIZE, PGS_NESTLOOP_MEMOIZE, PGS_HASHJOIN,
PGS_APPEND, PGS_MERGE_APPEND, PGS_GATHER, PGS_GATHER_MERGE,
PGS_CONSIDER_INDEXONLY, PGS_CONSIDER_PARTITIONWISE, PGS_CONSIDER_NONPARTIAL
```

pg_plan_advice just sets bits in `rel->pgs_mask` / `joinrel->pgs_mask` and the core planner
honors them natively (a `trace_mask` GUC logs changes).

**Net effect:** pg_hint_plan bends a global, all-or-nothing mechanism per-rel by re-running path
generation and toggling globals, and carries a duplicated-core-code maintenance burden;
pg_plan_advice sets a clean per-rel bitmask that core was redesigned to consult, but requires a
PostgreSQL version that ships these hooks and `pgs_mask`.

---

## 5. Targeting / relation identification

- **pg_hint_plan** targets by **alias name** and *errors on ambiguity* ("Relation name is
  ambiguous"). Special cases: `ANY_subquery` for certain sub-SELECTs, `*VALUES*` for VALUES scans,
  views require aliasing inner tables, hints target only the parent of an inheritance/partition tree.
  Object-name comparison is case-sensitive against internal names.
- **pg_plan_advice** uses a formal, fully-disambiguating identifier grammar
  (`pgpa_identifier.h`):

  ```
  alias_name#occurrence_number/partition_schema.partition_name@plan_name
  ```

  Optional components are added only when needed. This handles the three ways an alias can repeat
  — multiple subqueries (`@plan_name`), multiple occurrences in one subquery (`#occurrence`),
  and partition children (`/schema.partition`) — plus any combination. This is what makes
  round-trip generation unambiguous, which pg_hint_plan structurally cannot guarantee.

---

## 6. Grammar / input

- **pg_hint_plan**: scans the first `/*+ ... */` block comment (additional hint comments are an
  error); fixed keyword dispatch table (`parsers[]`); also supports a **hint table**
  (`hint_plan.hints`) keyed by normalized query (useful for ECPG / `EXECUTE` where comments are stripped).
- **pg_plan_advice**: a real bison/flex grammar producing an AST of `pgpa_advice_item`
  (tag + targets). Supports ordered lists `( ... )`, **unordered lists `{ ... }`** (for
  foreign/custom/partitionwise joins where sides are undefined), and nesting. Advice comes from a
  GUC, an EXPLAIN option, or a programmatic **advisor hook** — never from SQL comments, no hint table.

---

## 7. Feature coverage

| Capability | pg_hint_plan | pg_plan_advice |
|---|---|---|
| Scan method (seq/index/IOS/bitmap/tid) | Yes, incl. **regexp index match** (`IndexScanRegexp`) + index lists | Yes (`SEQ_SCAN`, `INDEX_SCAN`+index, `INDEX_ONLY_SCAN`, `BITMAP_HEAP_SCAN`, `TID_SCAN`) |
| Negative scan hints | Yes (`NoSeqScan`, …) | Yes (via mask) + `DO_NOT_SCAN()` |
| Disable a specific index | Yes (`DisableIndex`, precedence over all) | Index-targeted advice / mask; no dedicated tag |
| Join method | `NestLoop`/`HashJoin`/`MergeJoin` (+No-variants) | Finer: `NESTED_LOOP_PLAIN`/`_MATERIALIZE`/`_MEMOIZE`, `MERGE_JOIN_PLAIN`/`_MATERIALIZE`, `HASH_JOIN`, `FOREIGN_JOIN` |
| Join order | `Leading` (nesting parens for direction) | `JOIN_ORDER` (outer-deep; parens for shape; **braces for unordered**) |
| Memoize | `Memoize`/`NoMemoize` | `NESTED_LOOP_MEMOIZE` |
| Semijoin uniqueness | No explicit control | `SEMIJOIN_UNIQUE` / `SEMIJOIN_NON_UNIQUE` |
| Partitionwise join | Indirect (copied `try_partitionwise_join`) | First-class `PARTITIONWISE(...)` (positive + negative) |
| Parallelism / Gather | `Parallel(table workers soft\|hard)` | `GATHER`, `GATHER_MERGE`, `NO_GATHER` |
| **Row-count correction** | **Yes (`Rows`: abs/+/-/\*)** | **No** (estimate control is a documented non-goal) |
| **Set arbitrary GUC at plan time** | **Yes (`Set`)** | **No** |
| Aggregation strategy | No | No (named as future work) |
| **Generate directives from a plan** | **No** | **Yes** (core feature) |

Asymmetries worth noting: pg_hint_plan can manipulate **estimates** (`Rows`) and **GUCs** (`Set`);
pg_plan_advice deliberately controls *outcomes only*. Conversely pg_plan_advice has finer
join-method granularity, explicit semijoin-uniqueness control, and the round-trip generation
capability pg_hint_plan lacks.

---

## 8. Feedback, observability, extensibility

- **pg_hint_plan**: debug logging (`pg_hint_plan.debug_print`) categorizes each hint as
  *used / not used / duplication / error*. Non-executable enforced plans fall back to an
  executable plan (documented limitations: FULL OUTER JOIN nestloop, indexes lacking qual columns,
  tid scans without ctid quals).
- **pg_plan_advice**: structured per-item **feedback flags** (`pg_plan_advice.h`):
  `PGPA_FB_MATCH_PARTIAL`, `PGPA_FB_MATCH_FULL`, `PGPA_FB_INAPPLICABLE`, `PGPA_FB_CONFLICTING`
  (e.g. `JOIN_ORDER(a b)` vs `HASH_JOIN(a)`), `PGPA_FB_FAILED`. Surfaced via
  `EXPLAIN (PLAN_ADVICE)` ("Generated Plan Advice" / "Supplied Plan Advice") and optional
  `feedback_warnings`. Tunables: `always_explain_supplied_advice`, `always_store_advice_details`,
  `trace_mask`.
- **Extensibility**: pg_plan_advice exposes a programmatic API
  (`pg_plan_advice_add_advisor`, `pg_plan_advice_request_advice_generation`) so other modules can
  supply advice per query or trigger generation — designed for higher-level plan-management tools.
  pg_hint_plan has no comparable plugin API.

---

## 9. Maintenance & portability trade-off

- **pg_hint_plan**: runs on real released PostgreSQL now, broad version matrix, rich estimate/GUC
  control, battle-tested — at the cost of copying/re-syncing core planner internals each release and
  bending global GUCs per-rel.
- **pg_plan_advice**: clean separation, no copied code, per-rel `pgs_mask` enforcement,
  unambiguous targeting, unique generate↔enforce round-trip — but tied to unreleased core changes,
  no estimate/GUC control, with acknowledged gaps (eager/sorted aggregation, GEQO interaction
  flagged "needs investigation").

---

## 10. Who develops pg_plan_advice (community / commitfest)

- **Author, committer, driving developer: Robert Haas** (EDB, `robertmhaas@gmail.com`).
- Commitfest entry **#6184 "pg_plan_advice"** — Author: Robert Haas (rhaas); Committer: rhaas.
- Created 2025-10-30; thread started on pgsql-hackers the same day
  (flat thread `CA+TgmoZ-Jh1T6QyWoCODMVQdhTUPYkaZjWztzP1En4=ZHoKPzw@mail.gmail.com`).
- Progressed through commitfests **PG19-3 → PG19-Final → PG20-1**; marked **Committed** 2026-04-14
  (targeting PostgreSQL 19). Patch series v1→v26.
- Split into core enabling pieces + the contrib module — exactly the architecture above
  (new `build_simple_rel_hook` replacing `get_relation_info_hook`, `join_path_setup_hook`, the
  `pgs_*` strategy mask, elided-node / range-table-flattening tracking).

### Active reviewers / contributors on the thread
Lukas Fittl (very active; patches incl. `pg_stash_advice`/dump-to-disk, shared-memory changes,
partition-path scan targeting), Tom Lane (planner-internals review), Jacob Champion (testing,
crash fixes), Jakub Wartak (TPC-style testing, warnings), David G. Johnston (docs/SGML),
Alexandra Wang, Richard Guo, Matheus Alcantara, Zsolt Parragi, Andrei Lepikhov,
Alexander Lakhin (crash reports), Tender Wang, plus comments from Andres Freund, Peter Geoghegan,
Nathan Bossart, Melanie Plageman, Michael Paquier, Amit Langote, John Naylor, Dian Fay,
Corey Huinker, and others.

### Companion modules
The thread shows sibling contrib experiments layered on the advisor-hook API:
**`pg_collect_advice`** and **`pg_stash_advice`** (the latter persisting stashed advice to disk) —
the plan-stability / automatic plan-management tools the hook API was designed to enable.

---

## 11. Why this matters: PostgreSQL's stance on hints

PostgreSQL has a long-standing **community policy against Oracle/MySQL-style query hints** — it was
never a formal "rejection of pg_hint_plan." pg_hint_plan was built as an *external* extension
precisely because comment-style hints would not be accepted into core.

Documented on the wiki page **`OptimizerHintsDiscussion`** and historically on the TODO list under
**"Features We Do Not Want."** Canonical wording:

> "We are not interested in implementing hints in the exact ways they are commonly implemented on
> other databases. Proposals based on 'because they've got them' will not be welcomed."

Listed objections (paraphrased):
1. Maintainability — hints baked into SQL must be hunted down and edited everywhere.
2. Upgrade interference — a helpful hint can become harmful after a later planner/stats change.
3. Discourages root-cause analysis (fix statistics, not symptoms).
4. Scales poorly — tuned on small data, wrong as tables grow.
5. The optimizer is usually right (bad stats / missing indexes are the real cause).
6. Impedes planner improvement — forced plans mean fewer reported planner bugs.

Preferred alternatives: `enable_*` GUCs, `*_collapse_limit`, cost constants, extended statistics
(`CREATE STATISTICS`), `pg_stat_statements`, and optimizer barriers.

### How pg_plan_advice fits the policy
This is why pg_plan_advice was accepted into core while comment-style hints remain unwanted. It is
deliberately framed as **"advice," not "hints,"** and its non-goals map onto the objections:
- Non-goal to force plans the optimizer rejects for non-cost reasons (addresses #5 / "force a bad plan").
- Primary goal is **plan stability** with regenerate-from-known-good-plan (addresses #2 upgrade breakage).
- **GUC/EXPLAIN/hook-driven, not SQL comments** (addresses #1 maintainability and #3 root-cause).
- **Omits estimate manipulation** (`Rows`/`Set` equivalents) — stays on the "control outcomes,
  don't lie to the planner" side of the line.

In short: same underlying need (influencing plans), but framed to satisfy the long-standing
objections rather than ignore them — which is why it landed in core when hints never could.

---

## Appendix: key source references

- `pg_plan_advice/README` — goals, non-goals, advice language, relation identifiers
- `pg_plan_advice/pg_plan_advice.h` — feedback flags, advisor hook API, GUCs
- `pg_plan_advice/pgpa_planner.{c,h}` — hook installation, `pgs_mask` enforcement
- `pg_plan_advice/pgpa_walker.h` — query-feature model for advice generation
- `pg_plan_advice/pgpa_trove.h` — organized advice lookup
- `postgres/src/include/nodes/pathnodes.h` — `pgs_mask` and `PGS_*` strategy bits (core)
- `pg_hint_plan/pg_hint_plan.c` — hooks, `enforce_mask`, hint parsers
- `pg_hint_plan/core.c`, `make_join_rel.c` — copied core planner functions
- `pg_hint_plan/docs/*` — hint list, details, functional limitations
- Commitfest #6184 and pgsql-hackers thread "pg_plan_advice"
- PostgreSQL wiki: `OptimizerHintsDiscussion`
