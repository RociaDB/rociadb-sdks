# RociaDB SDKs

The index of RociaDB's client SDKs: which ones exist, which version of each
speaks which server contract, what each one calls every capability, and where
they legitimately differ.

It is also the **public home of the gRPC contract**. The server repository is
private, so the `.proto` each server release defines is published here, under
[`proto/`](proto/), and every SDK copies it from here.

The SDKs themselves know nothing about each other. Each one states the server
contract it speaks and nothing more; everything comparative lives in this
repository and only here.

## The SDKs

| Language | Repository | Package | Version | Server contract | Runtime | Status |
| --- | --- | --- | --- | --- | --- | --- |
| Rust | [`rociadb-core-sdk-rust`](https://github.com/RociaDB/rociadb-core-sdk-rust) | [`rociadb-sdk`](https://crates.io/crates/rociadb-sdk) on crates.io | 2.1.0 | rocia-db 1.1.0 | Rust 1.85 or newer | released: [crates.io 2.1.0](https://crates.io/crates/rociadb-sdk/2.1.0), [GitHub release `v2.1.0`](https://github.com/RociaDB/rociadb-core-sdk-rust/releases/tag/v2.1.0) |
| TypeScript (Node.js) | [`rociadb-core-sdk-ts`](https://github.com/RociaDB/rociadb-core-sdk-ts) | [`@rocia/rociadb-sdk`](https://www.npmjs.com/package/@rocia/rociadb-sdk) on npm | 2.0.0 | rocia-db 1.0.0 | Node.js 22 or newer (tested on 22, 24, 26) | released: [npm 2.0.0](https://www.npmjs.com/package/@rocia/rociadb-sdk/v/2.0.0), [GitHub release `v2.0.0`](https://github.com/RociaDB/rociadb-core-sdk-ts/releases/tag/v2.0.0) |
| Python | [`rociadb-core-sdk-python`](https://github.com/RociaDB/rociadb-core-sdk-python) | [`rociadb-sdk`](https://pypi.org/project/rociadb-sdk/) on PyPI | 2.0.0 | rocia-db 1.0.0 | Python 3.11 to 3.15 | released: [PyPI 2.0.0](https://pypi.org/project/rociadb-sdk/2.0.0/), [GitHub release `v2.0.0`](https://github.com/RociaDB/rociadb-core-sdk-python/releases/tag/v2.0.0) |
| Go | [`rociadb-core-sdk-go`](https://github.com/RociaDB/rociadb-core-sdk-go) | `github.com/RociaDB/rociadb-core-sdk-go/v2` (Go module) | 2.0.1 | rocia-db 1.0.0 | Go 1.26 or newer | released: [GitHub release `v2.0.1`](https://github.com/RociaDB/rociadb-core-sdk-go/releases/tag/v2.0.1), tag `v2.0.1` |
| Java | [`rociadb-core-sdk-java`](https://github.com/RociaDB/rociadb-core-sdk-java) | `io.rociadb:rociadb-sdk` (Maven) | 2.0.0 | rocia-db 1.0.0 | Java 21 or newer (tested on 21, 25) | released: [GitHub release `v2.0.0`](https://github.com/RociaDB/rociadb-core-sdk-java/releases/tag/v2.0.0), tag `v2.0.0`; not yet published to Maven Central |

**All SDKs follow one version scheme** — read [`VERSIONING.md`](VERSIONING.md)
before releasing any of them:

- `MAJOR` and `MAJOR.MINOR` are the same in every SDK: `3.2` means exactly the
  same features in Rust, TypeScript and every other language. A feature is never
  released in only one SDK.
- `PATCH` is each SDK's own (`3.2.6` in Rust, `3.2.1` in TypeScript), and only
  ever carries fixes: no addition, no change in behaviour, no regression.

## API versions

Each `MAJOR.MINOR` is a feature set defined here. An SDK publishes `X.Y.0` only
once it implements all of it, and nothing more.

| Version | Server contract | Feature set |
| --- | --- | --- |
| 2.0 | rocia-db 1.0.0 | The 23 RPCs and every helper, setting and error cause in [Capabilities](#capabilities) not marked *2.1*, with the behaviour in [Behaviour every SDK shares](#behaviour-every-sdk-shares) not marked *2.1*. |
| 2.1 | rocia-db 1.1.0 | Everything in 2.0, plus the 4 RPCs, options, results, helpers and error causes marked *2.1* in [Capabilities](#capabilities) — 27 RPCs in all — with the behaviour in [Behaviour every SDK shares](#behaviour-every-sdk-shares). Additive: no 2.0 call changes, in any language. |

## Server contracts

| Contract | File | What it added |
| --- | --- | --- |
| rocia-db 1.0.0 | [`proto/v1.0.0/rocia.proto`](proto/v1.0.0/rocia.proto) | `GetEdge` (the 23rd RPC); `ids` on the three document listings; `created_at` / `updated_at` on `UploadRequest`; an `optional` page `limit` |
| rocia-db 1.1.0-rc.1 (release candidate) | [`proto/v1.1.0-rc.1/rocia.proto`](proto/v1.1.0-rc.1/rocia.proto) | `ShortestPath` (the 24th RPC, on `GraphService`): the fewest-hops path between two nodes, through optional ordered `via` waypoints, with a `label` filter, an `optional` `max_hops` and a `PathDirection` (`OUT`, `IN`, `ANY`) |
| rocia-db 1.1.0-rc.2 (release candidate) | [`proto/v1.1.0-rc.2/rocia.proto`](proto/v1.1.0-rc.2/rocia.proto) | `steps` on `ShortestPathRequest`: a `PathStep` (`label`, `direction`) per hop, so the path has exactly that many hops and hop `i` follows `steps[i]`; a blank label or an `UNSPECIFIED` direction falls back to any label or the request's direction; refused with `label` or `via` |
| rocia-db 1.1.0 | [`proto/v1.1.0/rocia.proto`](proto/v1.1.0/rocia.proto) | Over 1.1.0-rc.2: `DeleteNode` (on `GraphService`), which deletes a node and, in the same atomic write, every edge from or to it, and answers `Ok` for an absent node; `BatchGetDoc` and `BatchPutDoc` (on `DocumentService`): up to `limits.max_batch_docs` documents (100 by default) of one tenant, read on one state of the store (`documents` with their `version`, and `missing`, each in request order) or written all or nothing (8 MiB in all by default, one `if_version` / `if_absent` condition per document, a refusal naming `docs[i]`), which makes 27 RPCs; a `condition` oneof on `PutDocRequest` and `PutNodeRequest`: `if_version` (write only if the stored version is still this one, else `FAILED_PRECONDITION`, reason `version_mismatch`) or `if_absent` (create only, else `ALREADY_EXISTS`), and the opaque `version` that `GetDocResponse` and `GetNodeResponse` now return for it; `include_nodes` / `include_edges` on `NeighborsOutRequest` and `NeighborsInRequest`, which fill the new `optional` `node_json` / `edge_json` of `Neighbor`; a byte range on `DownloadRequest` (`offset`, `optional` `length`, `optional` `if_version`; past the end, `OUT_OF_RANGE`, reason `out_of_range`) and the file `version` that `StatResponse` now returns for it; `QUERY_OPERATOR_GT`, `_GTE`, `_LT` and `_LTE`: one number or string, matching values of that type only, served by a range index (`UNAVAILABLE`, reason `range_index_building`, while it is built). Its release candidates rc.3 to rc.5 were not published here: the final release came first |

Each file is a byte-for-byte copy of the server's `proto/rocia/v1/rocia.proto`
at that release tag. A published file is **never modified**: a new server
release gets a new directory. A release candidate's tag (`vX.Y.Z-rc.N`) gets
one too, `proto/vX.Y.Z-rc.N/`, so SDKs can build against its contract before
the server ships, unless the final release ships before any SDK needs it; the
final release is published under its own `proto/vX.Y.Z/`. An SDK targeting a contract copies that file and checks in CI
that its copy is still identical (see
[Adopting a contract in an SDK](#adopting-a-contract-in-an-sdk)).

An older server answers every call of a newer contract that it already has; it
simply leaves out the fields that were added (a 1.0.0 client talking to an
older server gets empty `ids`, and its upload dates are ignored). An RPC the
server does not have yet is refused with `UNIMPLEMENTED`: `ShortestPath`
against a server older than 1.1.0-rc.1; `DeleteNode`, `BatchGetDoc` and
`BatchPutDoc` against a server older than 1.1.0. A response field the server
does not have yet arrives empty: an empty `version` from `GetDoc`, `GetNode` or
`Stat` is how a client tells it is talking to a server older than 1.1.0. A value added to an existing enum is refused, not ignored: a server
older than 1.1.0 answers `INVALID_ARGUMENT` to the four comparison operators.

A request field the server does not have yet is **ignored without an error**,
and the call runs as if it were absent. Where that field narrows the answer,
the older server's answer is wider, not refused: a server older than
1.1.0-rc.2 ignores `ShortestPath`'s `steps` and answers as if there were none:
the shortest path over any label, of any length up to `max_hops`. A client
that relies on `steps` (to check a permission, say) must not run against such a
server.

The fields rocia-db 1.1.0 adds to existing requests behave the same way
against an older server, and two of them turn a refusal into a write:

- `if_version` and `if_absent` on `PutDoc` and `PutNode` are ignored, and the
  write is **unconditional**: a read-modify-write or a create-only write must
  not run against such a server.
- `offset`, `length` and `if_version` on `Download` are ignored, and the whole
  file is served from its first byte: check that `Stat` returns a non-empty
  `version` before relying on a range.
- `include_nodes` and `include_edges` are ignored, and every `Neighbor` comes
  without its `node_json` and `edge_json`.

## Capabilities

Every SDK at 2.0 covers the 23 RPCs of rocia-db 1.0.0, and every SDK at 2.1 the
27 of rocia-db 1.1.0: the rows and entries marked *2.1* are what 2.1 adds. The
names of the 2.0 calls mostly translate mechanically between languages
(snake_case in Rust and Python, camelCase in TypeScript and Java, exported
PascalCase in Go, where every call also takes a leading `ctx`). Many 2.1 entries
do not: what one language adds as a sibling method (`get_document_versioned`,
`neighbor_entries_out`, `download_file_range`, Java's `statFileVersioned`),
another adds as an overload or an optional argument of the 2.0 method, or as a
field of its result (see *A second form of one operation* in
[Where the languages differ](#where-the-languages-differ)). The table is here so
nobody has to guess.

### Documents

| RPC | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| `PutDoc` (+ optional `PutNode` binding) | `put_document(t, c, id, &value, DocumentWriteOptions)` | `putDocument(t, c, id, value, { requestId?, nodeBinding? })` | `put_document(t, c, id, value, DocumentWriteOptions(...))` | `PutDocument(ctx, t, c, id, value, DocumentWriteOptions{})` | `putDocument(t, c, id, value, DocumentWriteOptions)` |
| `GetDoc` | `get_document::<T>(t, c, id)` | `getDocument<T>(t, c, id)` | `get_document(t, c, id, decoder=...)` | `GetDocument(ctx, t, c, id, &out)` | `getDocument(t, c, id, Class<T>)` |
| `DeleteDoc` | `delete_document(t, c, id, WriteOptions)` | `deleteDocument(t, c, id, { requestId? })` | `delete_document(t, c, id, WriteOptions(...))` | `DeleteDocument(ctx, t, c, id, WriteOptions{})` | `deleteDocument(t, c, id, WriteOptions)` |
| `ListDoc` | `list_documents::<T>(t, c, limit, cursor)` | `listDocuments<T>(t, c, limit?, cursor?)` | `list_documents(t, c, limit, cursor)` | `ListDocuments(ctx, t, c, limit, cursor)` | `listDocuments(t, c, Class<T>, limit, cursor)` |
| `FindByField` | `search_documents::<T, V>(t, c, field, &value, limit, cursor)` | `searchDocuments<T>(t, c, field, value, limit?, cursor?)` | `search_documents(t, c, field, value, limit, cursor)` | `SearchDocuments(ctx, t, c, field, value, limit, cursor)` | `searchDocuments(t, c, field, value, Class<T>, limit, cursor)` |
| `QueryDoc` | `query_documents::<T>(t, c, &filters, &sort, limit, cursor)` | `queryDocuments<T>(t, c, filters, sort, limit?, cursor?)` | `query_documents(t, c, filters, sort, limit, cursor)` | `QueryDocuments(ctx, t, c, filters, sort, limit, cursor)` | `queryDocuments(t, c, filters, sort, Class<T>, limit, cursor)` |
| `ListCollections` | `list_collections(t, limit, cursor)` | `listCollections(t, limit?, cursor?)` | `list_collections(t, limit, cursor)` | `ListCollections(ctx, t, limit, cursor)` | `listCollections(t, limit, cursor)` |
| `BatchGetDoc` *2.1* | `batch_get_documents::<T>(t, &[DocumentRef]) -> DocumentBatch<T>`; `DocumentRef::new(c, id)`; `DocumentBatch { documents: Vec<BatchDocument<T>>, missing: Vec<DocumentRef> }`; `BatchDocument { collection, id, value, version: Option<String> }` | `batchGetDocuments<T>(t, Iterable<DocumentRef>): DocumentBatch<T>`; `DocumentRef { collection, id }`; `DocumentBatch<T> { documents: BatchDocument<T>[], missing: DocumentRef[] }`; `BatchDocument<T> { collection, id, value, version? }` | `batch_get_documents(t, [DocumentRef(c, id), ..], decoder=...) -> DocumentBatch`; `DocumentBatch(documents, missing)`; `BatchDocument(collection, id, value, version)` | `BatchGetDocuments(ctx, t, []DocumentRef{{Collection, ID}}) (*DocumentBatch, error)`; `DocumentBatch{Documents []BatchDocument, Missing []DocumentRef}`; `BatchDocument{Collection, ID, Value json.RawMessage, Version}`, `Decode(&out)` | `batchGetDocuments(t, List<DocumentRef>, Class<T>): DocumentBatch<T>`; `DocumentRef.of(c, id)`; `DocumentBatch` (`documents()`, `missing()`); `BatchDocument` (`collection()`, `id()`, `value()`, `version()`) |
| `BatchPutDoc` *2.1* | `batch_put_documents(t, Vec<DocumentInput>, WriteOptions)`; `DocumentInput::new(c, id, value).with_if_version(v)` / `.with_if_absent()` | `batchPutDocuments(t, Iterable<DocumentInput>, { requestId? })`; `DocumentInput { collection, id, value, ifVersion?, ifAbsent? }` | `batch_put_documents(t, [DocumentInput(c, id, value, if_version=.., if_absent=..), ..], WriteOptions(...))` | `BatchPutDocuments(ctx, t, []DocumentInput{{Collection, ID, Value, Condition}}, WriteOptions{})` | `batchPutDocuments(t, List<DocumentInput>, WriteOptions)`; `DocumentInput.of(c, id, value).withIfVersion(v)` / `.withIfAbsent()` |
| `PutDoc` condition *2.1* | `DocumentWriteOptions::new().with_if_version(v)` / `.with_if_absent()` (`condition: Option<WriteCondition>`, `WriteCondition::{IfVersion(String), IfAbsent}`) | `putDocument(t, c, id, value, { requestId?, nodeBinding?, ifVersion?, ifAbsent? })` | `put_document(t, c, id, value, DocumentWriteOptions(.., if_version=v))` / `if_absent=True` | `DocumentWriteOptions{Condition: rociadb.IfVersion(v)}` / `rociadb.IfAbsent()` | `DocumentWriteOptions.defaults().withIfVersion(v)` / `.withIfAbsent()` |
| `GetDoc` with its version *2.1* | `get_document_versioned::<T>(t, c, id) -> Versioned<T>` (`value`, `version: Option<String>`) | `getDocument<T>(t, c, id, { withVersion: true }): Versioned<T>` (`value`, `version?`) | `get_document(t, c, id, with_version=True, decoder=...) -> Versioned` (`value`, `version: Optional[str]`) | `GetDocumentVersioned(ctx, t, c, id, &out) (string, error)` | `getDocumentVersioned(t, c, id, Class<T>): Versioned<T>` (`value()`, `version(): Optional<String>`) |
| `QueryDoc` comparisons *2.1* | `DocumentQueryOperator::{Gt, Gte, Lt, Lte}` in the filters of `query_documents`, one number or string | `queryDocuments<T>(t, c, filters, sort, limit, cursor, { comparisons: [{ field, operator, value }] })`; `operator`: `"gt" \| "gte" \| "lt" \| "lte"` | `query_documents(t, c, filters, sort, limit, cursor, options=DocumentQueryOptions(comparisons=[DocumentQueryComparison(field, DocumentQueryComparisonOperator.GT, value)]))` | `QueryGt`, `QueryGte`, `QueryLt`, `QueryLte` (`QueryOperator`), one value in `QueryFilter.Values` | `DocumentQueryComparison.of(field, DocumentQueryComparisonOperator.GT, value)` among the filters of `queryDocuments(t, c, filters, sort, Class<T>, limit, cursor)` (`List<? extends DocumentFilter>`) |

### Graph

| RPC | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| `PutNode` | `put_node(t, g, id, &value, WriteOptions)`, `put_nodes(t, g, nodes)` | `putNode(t, g, id, value, { requestId? })`, `putNodes(t, g, nodes)` | `put_node(t, g, id, value, WriteOptions(...))`, `put_nodes(t, g, nodes)` | `PutNode(ctx, t, g, id, value, WriteOptions{})`, `PutNodes(ctx, t, g, nodes)` | `putNode(t, g, id, value, WriteOptions)`, `putNodes(t, g, List<NodeInput>)` |
| `GetNode` | `get_node::<T>(t, g, id)` | `getNode<T>(t, g, id)` | `get_node(t, g, id, decoder=...)` | `GetNode(ctx, t, g, id, &out)` | `getNode(t, g, id, Class<T>)` |
| `AddEdge` | `add_edge(t, g, EdgeInput)`, `add_edges(t, g, edges)` | `addEdge(t, g, edge)`, `addEdges(t, g, edges)` | `add_edge(t, g, EdgeInput(...))`, `add_edges(t, g, edges)` | `AddEdge(ctx, t, g, EdgeInput{})`, `AddEdges(ctx, t, g, edges)` | `addEdge(t, g, EdgeInput)`, `addEdges(t, g, List<EdgeInput>)` |
| `GetEdge` | `get_edge::<T>(t, g, id) -> Edge<T>` | `getEdge<T>(t, g, id): Edge<T>` | `get_edge(t, g, id) -> Edge` | `GetEdge(ctx, t, g, id) (*Edge, error)` | `getEdge(t, g, id, Class<T>): Edge<T>` |
| `DeleteEdge` | `delete_edge(t, g, id, WriteOptions)` | `deleteEdge(t, g, id, { requestId? })` | `delete_edge(t, g, id, WriteOptions(...))` | `DeleteEdge(ctx, t, g, id, WriteOptions{})` | `deleteEdge(t, g, id, WriteOptions)` |
| `NeighborsOut` | `neighbors_out(t, g, from, label, limit, cursor)` | `neighborsOut(t, g, from, label, limit?, cursor?)` | `neighbors_out(t, g, from_id, label, limit, cursor)` | `NeighborsOut(ctx, t, g, from, label, limit, cursor)` | `neighborsOut(t, g, from, label, limit, cursor)` |
| `NeighborsIn` | `neighbors_in(t, g, to, label, limit, cursor)` | `neighborsIn(t, g, to, label, limit?, cursor?)` | `neighbors_in(t, g, to_id, label, limit, cursor)` | `NeighborsIn(ctx, t, g, to, label, limit, cursor)` | `neighborsIn(t, g, to, label, limit, cursor)` |
| `ListGraphs` | `list_graphs(t, limit, cursor)` | `listGraphs(t, limit?, cursor?)` | `list_graphs(t, limit, cursor)` | `ListGraphs(ctx, t, limit, cursor)` | `listGraphs(t, limit, cursor)` |
| `ListNodes` | `list_nodes(t, g, limit, cursor)` | `listNodes(t, g, limit?, cursor?)` | `list_nodes(t, g, limit, cursor)` | `ListNodes(ctx, t, g, limit, cursor)` | `listNodes(t, g, limit, cursor)` |
| `ShortestPath` *2.1* | `shortest_path(t, g, from, to, ShortestPathOptions) -> Option<GraphPath>`; `ShortestPathOptions::new().with_via(ids).with_label(l).with_max_hops(n).with_direction(PathDirection::Out)`, or `.with_steps(["team", "member"])` instead of a label and waypoints; `PathStep::new().with_label(l).with_direction(d)`; `GraphPath { node_ids, edge_ids }` | `shortestPath(t, g, from, to, { via?, label?, maxHops?, direction?, steps? }): GraphPath \| undefined`; `direction`: `"out" \| "in" \| "any"`; `steps`: `(PathStep \| string)[]`, `PathStep { label?, direction? }`; `GraphPath { nodeIds, edgeIds }` | `shortest_path(t, g, from_id, to_id, ShortestPathOptions(via=.., label=.., max_hops=.., direction=PathDirection.OUT)) -> Optional[GraphPath]`, or `steps=["team", "member"]` instead of a label and waypoints; `PathStep(label, direction)`; `GraphPath(node_ids, edge_ids)` | `ShortestPath(ctx, t, g, from, to, ShortestPathOptions{Via, Label, MaxHops, Direction, Steps}) (*GraphPath, error)` (`nil` = no path); `MaxHops: new(uint32(n))`; `PathOut`, `PathIn`, `PathAny`; `PathStep{Label, Direction}`; `GraphPath{NodeIDs, EdgeIDs}` | `shortestPath(t, g, from, to, ShortestPathOptions): Optional<GraphPath>`; `ShortestPathOptions.defaults().withVia(ids).withLabel(l).withMaxHops(n).withDirection(PathDirection.OUT)`, or `.withSteps(List.of(PathStep.of("team"), ..))` instead of a label and waypoints; `PathStep.of(l).withDirection(d)`; `GraphPath` (`nodeIds()`, `edgeIds()`) |
| `DeleteNode` *2.1* | `delete_node(t, g, id, WriteOptions)` | `deleteNode(t, g, id, { requestId? })` | `delete_node(t, g, id, WriteOptions(...))` | `DeleteNode(ctx, t, g, id, WriteOptions{})` | `deleteNode(t, g, id, WriteOptions)` |
| `PutNode` condition *2.1* | `put_nodes(t, g, vec![NodeInput::new(id, value).with_if_version(v)])` / `.with_if_absent()`; `put_node` takes none | `putNodes(t, g, [{ nodeId, value, ifVersion?, ifAbsent? }])`; `putNode` takes none | `put_nodes(t, g, [NodeInput(id, value, if_version=v)])` / `if_absent=True`; `put_node` takes none | `PutNodes(ctx, t, g, []NodeInput{{NodeID, Value, Condition: rociadb.IfVersion(v)}})` / `rociadb.IfAbsent()`; `PutNode` takes none | `putNodes(t, g, List.of(NodeInput.of(id, value).withIfVersion(v)))` / `.withIfAbsent()`; `putNode` takes none |
| `GetNode` with its version *2.1* | `get_node_versioned::<T>(t, g, id) -> Versioned<T>` | `getNode<T>(t, g, id, { withVersion: true }): Versioned<T>` | `get_node(t, g, id, with_version=True, decoder=...) -> Versioned` | `GetNodeVersioned(ctx, t, g, id, &out) (string, error)` | `getNodeVersioned(t, g, id, Class<T>): Versioned<T>` |
| `NeighborsOut` / `NeighborsIn` with payloads *2.1* | `neighbor_entries_out(t, g, from, label, limit, cursor, NeighborOptions) -> Page<NeighborEntry>`, `neighbor_entries_in(t, g, to, ..)`; `NeighborOptions::new().with_include_nodes(true).with_include_edges(true)`; `NeighborEntry { node_id, edge_id, node_json, edge_json }`, `node::<T>()`, `edge::<T>()` | `neighborsOut(t, g, from, label, limit, cursor, { includeNodes?, includeEdges? }): Page<NeighborEntry>`, `neighborsIn(t, g, to, ..)`; `NeighborEntry { nodeId, edgeId, node?, edge? }` | `neighbors_out(t, g, from_id, label, limit, cursor, options=NeighborOptions(include_nodes=True, include_edges=True)) -> Page[NeighborEntry]`, `neighbors_in(t, g, to_id, ..)`; `NeighborEntry` (`node_json`, `edge_json`), `node(decoder=...)`, `edge(decoder=...)` | `NeighborEntriesOut(ctx, t, g, from, label, limit, cursor, NeighborOptions{IncludeNodes, IncludeEdges}) (*Page[NeighborEntry], error)`, `NeighborEntriesIn(ctx, t, g, to, ..)`; `NeighborEntry{NodeID, EdgeID, NodeValue, EdgeValue}`, `DecodeNode(&out)`, `DecodeEdge(&out)` | `neighborEntriesOut(t, g, from, label, limit, cursor, NeighborOptions): Page<NeighborEntry>`, `neighborEntriesIn(t, g, to, ..)`; `NeighborOptions.defaults().withIncludeNodes(true).withIncludeEdges(true)`; `NeighborEntry` (`nodeId()`, `edgeId()`, `nodeJson()`, `edgeJson()`, `node(Class<T>)`, `edge(Class<T>)`) |

Helpers built on them, in every SDK: `neighbor_nodes_out` / `neighborNodesOut`
and `neighbor_nodes_in` / `neighborNodesIn` (one page plus each neighbor's
payload), and `get_outgoing_neighbor_nodes` / `getOutgoingNeighborNodes` and
`get_incoming_neighbor_nodes` / `getIncomingNeighborNodes` (every page,
unbounded). Python uses the Rust spellings; Go uses `NeighborNodesOut`,
`NeighborNodesIn`, `GetOutgoingNeighborNodes` and `GetIncomingNeighborNodes`;
Java uses the TypeScript spellings, with the decoding `Class<T>` before
`limit` (`neighborNodesOut(t, g, node, label, Class<T>, limit, cursor)`,
`getOutgoingNeighborNodes(t, g, node, label, Class<T>)`).

### Files

| RPC | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| `Upload` — in-memory, assisted | `upload_file(t, b, f, bytes, FileUploadOptions)` | `uploadFile(t, b, f, bytes, options?)` | `upload_file(t, b, f, data, FileUploadOptions(...))` | `UploadFile(ctx, t, b, f, data, FileUploadOptions{})` | `uploadFile(t, b, f, byte[], FileUploadOptions)` |
| `Upload` — streaming, re-chunked and validated | `upload_file_chunked(t, b, f, chunks, FileStreamUploadOptions)` | `uploadFileChunked(t, b, f, chunks, options)` | `upload_file_chunked(t, b, f, chunks, FileStreamUploadOptions(...))` | `UploadFileChunked(ctx, t, b, f, src, FileStreamUploadOptions{})` | `uploadFileChunked(t, b, f, InputStream, FileStreamUploadOptions)` |
| `Upload` — raw, caller-built messages | `upload_file_stream(requests)` | `uploadFileStream(requests)` | `upload_file_stream(requests)` | `UploadFileStream(ctx, requests)` | `uploadFileStream(Iterator<UploadRequest>)` |
| `Download` | `download_file_stream`, `download_file`, `download_file_verified`, `download_file_verified_to` | `downloadFileStream`, `downloadFile`, `downloadFileVerified`, `downloadFileVerifiedTo` | `download_file_stream`, `download_file`, `download_file_verified`, `download_file_verified_to` | `DownloadFileStream`, `DownloadFile`, `DownloadFileVerified`, `DownloadFileVerifiedTo` | `downloadFileStream`, `downloadFile`, `downloadFileVerified`, `downloadFileVerifiedTo` |
| `Stat` | `stat_file(t, b, f) -> FileMetadata` | `statFile(t, b, f): FileMetadata` | `stat_file(t, b, f) -> FileMetadata` | `StatFile(ctx, t, b, f) (*FileMetadata, error)` | `statFile(t, b, f): FileMetadata` |
| `Delete` | `delete_file(t, b, f, WriteOptions)` | `deleteFile(t, b, f, { requestId? })` | `delete_file(t, b, f, WriteOptions(...))` | `DeleteFile(ctx, t, b, f, WriteOptions{})` | `deleteFile(t, b, f, WriteOptions)` |
| `ListBuckets` | `list_buckets(t, limit, cursor)` | `listBuckets(t, limit?, cursor?)` | `list_buckets(t, limit, cursor)` | `ListBuckets(ctx, t, limit, cursor)` | `listBuckets(t, limit, cursor)` |
| `ListFiles` | `list_files(t, b, limit, cursor)` | `listFiles(t, b, limit?, cursor?)` | `list_files(t, b, limit, cursor)` | `ListFiles(ctx, t, b, limit, cursor)` | `listFiles(t, b, limit, cursor)` |
| `Download` — part of a file *2.1* | `download_file_range(t, b, f, DownloadRange)`; `DownloadRange::new().with_offset(n).with_length(n).with_if_version(v)` | `downloadFileStream(t, b, f, { offset?, length?, ifVersion? })` (`offset`, `length`: `bigint`) | `download_file_stream(t, b, f, DownloadRange(offset=.., length=.., if_version=..))` | `DownloadFileRange(ctx, t, b, f, DownloadRange{Offset, Length, IfVersion}) (io.ReadCloser, error)` | `downloadFileRange(t, b, f, DownloadRange): DownloadStream`; `DownloadRange.defaults().withOffset(n).withLength(n).withIfVersion(v)` |
| `Stat` version *2.1* | `FileMetadata.version: Option<String>` | `FileMetadata.version?: string` | `FileMetadata.version: Optional[str]` | `FileMetadata.Version string` | `statFileVersioned(t, b, f): Versioned<FileMetadata>` |

### Tenants

| RPC | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| `ListTenants` | `list_tenants(limit, cursor)` | `listTenants(limit?, cursor?)` | `list_tenants(limit, cursor)` | `ListTenants(ctx, limit, cursor)` | `listTenants(limit, cursor)` |

### Client, authentication and resilience

| Capability | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| Build a client | `RociaDbBuilder::new()…build().await` | `new RociaDbBuilder()…build()` | `await RociaDbBuilder()…build()` | `rociadb.New(ctx, opts...)` | `new RociaDbBuilder()…build()` (a `CompletableFuture`) |
| Build on your own channel | `build_with_channel(Channel)` | `buildWithChannel(grpc.Channel)` | `build_with_channel(grpc.aio.Channel)` | `rociadb.NewWithConn(ctx, *grpc.ClientConn, opts...)` | `buildWithChannel(io.grpc.Channel)` |
| Settings | `host`, `auth_client_credentials`, `disable_auth`, `connect_timeout`, `request_timeout`, `tls_config`, `http2_keep_alive`, `max_decoding_message_size`, `max_file_bytes` | the same, in camelCase | the same names | `WithHost`, `WithClientCredentials`, `WithoutAuth`, `WithConnectTimeout`, `WithRequestTimeout`, `WithTLSConfig`, `WithKeepAlive`, `WithMaxDecodingMessageSize`, `WithMaxFileBytes` (plus `WithLogger(*slog.Logger)`, which only chooses where logs go) | the same, in camelCase: `host`, `authClientCredentials`, `disableAuth`, `connectTimeout`, `requestTimeout`, `tlsConfig`, `http2KeepAlive`, `maxDecodingMessageSize`, `maxFileBytes` |
| Refresh the token now / lazily | `refresh_auth_token()`, `invalidate_auth_token()` | `refreshAuthToken()`, `invalidateAuthToken()` | `refresh_auth_token()`, `invalidate_auth_token()` | `RefreshAuthToken(ctx)`, `InvalidateAuthToken()` | `refreshAuthToken()`, `invalidateAuthToken()` |
| Replay `ABORTED` with backoff | `retry(&RetryPolicy, op)` | `retry(policy, op)` | `retry(RetryPolicy(...), op)` | `rociadb.Retry(ctx, RetryPolicy{}, op)` | `retry(RetryPolicy, () -> op)` |
| Standalone token handling | `auth::fetch_token`, `auth::TokenManager` | `fetchToken`, `TokenManager` | `fetch_token`, `TokenManager` | `auth.FetchToken`, `auth.TokenManager` | `TokenManager.fetchToken`, `TokenManager` |
| Release the connection | drop the last client clone | `close()` | `await close()` / `async with` | `Close()` | `close()` (`AutoCloseable`) |
| Tell a refused condition, and a path of the wrong length *2.1* | `is_version_mismatch()`; `RociaDbError::PathLengthMismatch { expected, actual }` | `RociaDbError.isVersionMismatch(error)` (static); `kind: "pathLengthMismatch"` (`expectedHops`, `actualHops`) | `is_version_mismatch()`; `RociaDbPathLengthMismatchError` (`expected`, `actual`) | `rociadb.IsVersionMismatch(err)`; `KindPathLengthMismatch` (`ExpectedHops`, `ActualHops`) | `isVersionMismatch()`; `Kind.DECODE` with `isPathLengthMismatch()`, `expectedHops()`, `actualHops()` |

## Behaviour every SDK shares

These are properties of the SDKs, not of the server, and every SDK must keep
them:

- **One method per operation and per result shape**, optional parameters in an
  options value passed last, pagination as `limit` then `cursor`, `tenant_id`
  first. A second method for one operation is allowed only when it returns
  another shape (the four downloads, a read with its version, neighbors with
  their payloads) or carries options that a paginated or streaming method has no
  slot left to take (a ranged download); never for a plain setting, such as a
  request id or a node binding. Rust, Go and Java add such a form as a sibling
  method (Go never as a variadic option, which would change the 2.0 function
  type; Java never as an overload). TypeScript and Python take the same options
  on the 2.0 method instead: an overload declared before the unchanged 2.0
  signature in TypeScript, a keyword-only or optional last argument in Python.
  No 2.0 call changes: every 2.0 call compiles, links and runs as before. Each
  form a language adds for 2.1 is listed in
  [Where the languages differ](#where-the-languages-differ), including Java's
  `queryDocuments`, whose `filters` parameter widens from
  `List<DocumentQueryFilter>` to `List<? extends DocumentFilter>` (the same
  erasure).
- **Pagination**: an explicit page size of 20 when the caller gives none; a zero
  limit refused locally; an absent next cursor is the only end-of-list signal.
- **Idempotency keys** generated when the caller supplies none:
  `put_document:{collection}:<uuid>`, `delete_document:{collection}:<uuid>`,
  `put_node:<uuid>`, `add_edge:<uuid>`, `delete_edge:<uuid>`,
  `upload_file:<uuid>`, `delete_file:<uuid>`, and in 2.1 `delete_node:<uuid>`
  and `batch_put_documents:<uuid>`. A document write with a node
  binding reuses one key for both writes; a batch of documents takes one key,
  which covers its ordered list of documents; the raw upload generates none.
- **Authentication**: OAuth2 client credentials from `AUTH_TOKEN_URL`,
  `AUTH_CLIENT_ID` and `AUTH_CLIENT_SECRET` unless given explicitly; a background
  refresh at two thirds of the token's lifetime with jittered backoff on
  failure; every unary RPC refreshes and retries **once** on `UNAUTHENTICATED`,
  as do the in-memory upload and the call opening a download; every streaming
  call refreshes first when under five seconds of lifetime are left.
- **Uploads**: 1 MiB chunks, SHA-256 computed for in-memory uploads, a
  client-side `max_file_bytes` ceiling of 5 GiB by default, and an assisted
  streaming upload that never lets the server commit a stream the client
  refuses.
- **Downloads**: verified downloads check the size, then the SHA-256, against
  what `Stat` reported. They, and the whole-file download, never send a range
  or an `if_version`. *2.1*: a download of part of a file is opened like the
  2.0 stream (a pre-flight refresh, one replay on `UNAUTHENTICATED`, no request
  timeout); a zero length or an empty `if_version` is refused locally; an offset
  equal to the size is an empty stream, and past it the call fails with
  `OUT_OF_RANGE`, reason `out_of_range`. No checksum covers a range.
- **Write conditions** (*2.1*): at most one per write, `if_version` or
  `if_absent`, taken by a document write, by each node of a batch of nodes and
  by each document of a batch of documents. It never goes on the key-only write
  options of the deletes and of `put_node`: a single conditional node is a
  one-item batch of nodes. An empty version is refused locally. Nothing goes on
  the wire without a condition, and `if_absent` is sent only as true. A refused
  write writes nothing: `FAILED_PRECONDITION`, reason `version_mismatch`, or
  `ALREADY_EXISTS` for `if_absent`. With a node binding, the condition applies
  to the document only: the node write carries none and is sent only after the
  document is written. Retrying such a call takes a caller-supplied request id,
  and a replay of a write that landed is normally, not always, absorbed before
  its condition is judged. A batch of nodes is one `PutNode` per node and is not
  atomic: it stops at the first error it sees, a refused condition included,
  and the nodes already written stay written; where an SDK sends a batch
  concurrently (Rust: up to 10 in flight), nodes after the refused one may be
  written too. Replaying it takes the same per-node request ids. Only a batch of documents is all or nothing.
- **Versions** (*2.1*): opaque, compared for equality only. A document's or a
  node's version fingerprints its content; a file's is new on every committed
  upload. An empty wire version is reported as absent, which is how a caller
  tells it is talking to a server older than 1.1.0. Such a server ignores write
  conditions (the write is unconditional) and download ranges (the whole file
  is served), so check for a version before relying on either.
- **Shortest path** (*2.1*): the direction is always sent explicitly, never
  `UNSPECIFIED`, and a step without one is sent with the search's; an unknown
  direction is refused, locally or by the server, never served as `OUT`.
  `max_hops` is sent only when set. Refused locally, in this order: a zero
  `max_hops`; then, with steps, a non-blank label (blank meaning Unicode
  White_Space only, as the server's `trim`), any waypoint, or a `max_hops` below
  the number of steps. No path within the hop limit is an absent result, not an
  error. With steps, a returned path of another hop count is the
  path-length-mismatch error: a backstop against a server that dropped the
  steps, not a version check, and never raised without steps or without a path.
- **Neighbors with their payloads** (*2.1*): one call per page, read on one
  state of the store and not through the `GetNode` cache. A payload is absent
  when it was not asked for, when the server is older than 1.1.0, or (for a
  node) when the edge is an orphan. The 2.0 `neighbors_out` / `neighbors_in`
  keep sending both flags false and return the 2.0 `Neighbor`; the
  `neighbor_nodes_*` and `get_*_neighbor_nodes` helpers stay `NeighborsOut` /
  `NeighborsIn` plus the `GetNode` fan-out, and never ask for payloads.
- **Batches of documents** (*2.1*): an empty batch is refused locally; batch
  size, total bytes, duplicate refs and identifiers are the server's to refuse.
  A batch read returns the found documents and the missing refs, each in request
  order, and a missing document is not an error. A batch write is one RPC, all
  or nothing, with no node binding: one refused document refuses the batch with
  that document's own code and reason.
- **Client-side refusals added by 2.1**, the same in every SDK: an empty batch
  of documents, read or write; an empty `if_version` on a write or a download; a zero download
  length; and the shortest-path rules above. A language whose types let a caller
  express what the wire would silently coerce or cannot carry also refuses that
  for the arguments 2.1 adds (see the `uint64` and write-condition rows of
  [Where the languages differ](#where-the-languages-differ)). Everything else is
  left to the server.
- **Errors**: one closed set of causes — status, config, connection, auth,
  encode, decode, io, validation, checksum mismatch, size mismatch and, in
  *2.1*, path length mismatch (the hop counts expected and returned; in Java, a
  decode error told apart by its own predicate) — with predicates for
  unauthenticated, permission denied, not found, invalid argument, already
  exists and aborted and, in *2.1*, version mismatch: `FAILED_PRECONDITION`
  with reason `version_mismatch` only, never `tenant_purging`,
  `installation_purging` or `installation_purged`. `retry` never replays a
  version mismatch.
- **Logging** never includes a token, a client secret, a client id, a token URL,
  a payload or, in *2.1*, a version: what a call logs of a condition or a
  version pin is at most whether it has one, never the version itself.

## Where the languages differ

Deliberate differences, each the idiom of its language:

| Topic | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| Concurrency model | async (Tokio) | `Promise` | `asyncio` (`grpc.aio`) | blocking calls taking a `context.Context` | `CompletableFuture`, each call on a virtual thread; cancelling the future cancels the call |
| Optional parameters | `#[non_exhaustive]` structs, `new()` + `with_*` setters | plain option objects | frozen dataclasses | plain structs whose zero value means "defaults" (`WriteOptions{RequestID: ..}`) | immutable option classes, `defaults()` / `of(..)` plus `with*` methods returning a copy |
| Typed decoding of a payload | generic `T: DeserializeOwned`; *2.1*: `node::<T>()` / `edge::<T>()` on a neighbor entry, and a batch document that does not decode fails the whole call | generic `T` (unchecked); *2.1*: batches and neighbor pages are decoded with the call | `decoder=` callable (no reified generics); *2.1*: also on `node()` / `edge()` of a neighbor entry | decode into a pointer (`GetDocument(.., &out)`); pages carry `json.RawMessage` with `Decode` / `DecodeAll` (Go methods cannot be generic); *2.1*: batches and neighbor entries too (`BatchDocument.Decode`, `DecodeNode`, `DecodeEdge`), so a document that does not decode fails its own `Decode`, not `BatchGetDocuments` | a `Class<T>` argument (Jackson); `JsonNode.class` when the shape is unknown; *2.1*: `batchGetDocuments(.., Class<T>)`, `node(Class<T>)`, `edge(Class<T>)` |
| Pagination arguments | `Option<u32>`, `Option<&str>` | `limit?: number`, `cursor?: string` | `limit: Optional[int] = None`, `cursor: Optional[str] = None` | `limit *uint32` (`nil` = default, `rociadb.Limit(n)`), `cursor string` (`""` = first page) | `Integer limit` (`null` = default), `String cursor` (`null` = first page) |
| Durations | `Duration` | milliseconds | seconds (`float`) | `time.Duration` | `java.time.Duration` |
| `uint64` values | `u64`; *2.1*: `u32` for `max_hops` | `bigint`; *2.1*: `number` for `maxHops`, and a `maxHops` that is not an integer from 1 to 2^32−1, or an `offset` / `length` below 0 or above 2^64−1, is refused with `kind: "validation"` | `int`; *2.1*: a `max_hops`, `offset` or `length` that is negative, a `bool`, not an `int`, or past `uint32` / `uint64` is a `RociaDbValidationError` | `uint64`; *2.1*: `uint32` for `MaxHops`, and an optional one whose zero is refused is a pointer: `MaxHops: new(uint32(n))`, `Length: new(uint64(n))` | `long`, read as unsigned (`Long.toUnsignedString`); *2.1*: `int` for `maxHops`, zero or less refused |
| Edge endpoints | `from`, `to` (also on `shortest_path`) | `from`, `to` (also on `shortestPath`) | `from_id`, `to_id` (`from` is a keyword; also on `shortest_path`) | `From`, `To` (`from`, `to` arguments of `ShortestPath`) | `from`, `to` (`EdgeInput.builder()` names them; also on `shortestPath`) |
| Errors | `RociaDbError` enum, `match` on variants (`Status`, `Config`, …); *2.1*: adds `PathLengthMismatch` and `is_version_mismatch()` | one `RociaDbError` class, narrow on `kind` (`"status"`, `"config"`, …); *2.1*: adds `"pathLengthMismatch"` (the SDK documents its set of kinds as one that may grow in a minor release, so a `switch` keeps a `default`). The version-mismatch predicate is the static `RociaDbError.isVersionMismatch(error)`, because a new instance method would break callers' structural doubles of the class | `RociaDbError` base class, one subclass per cause (`RociaDbStatusError`, `RociaDbConfigError`, …); *2.1*: adds `RociaDbPathLengthMismatchError` and `is_version_mismatch()` | `*rociadb.Error` with a `Kind` (`KindStatus`, `KindConfig`, …), `errors.As`, `rociadb.Is*` predicates; *2.1*: adds `KindPathLengthMismatch` and `rociadb.IsVersionMismatch(err)` | one unchecked `RociaDbException`, narrow on `kind()` (`Kind.STATUS`, `Kind.CONFIG`, …); `RociaDbException.unwrap` strips the `CompletionException` of `join()`; *2.1*: adds `isVersionMismatch()` and `isPathLengthMismatch()` (a `DECODE` error) |
| Failure | `Result<T>` | rejected `Promise` | raised exception | returned `error` | future completed exceptionally |
| Releasing the client | drop the last clone (RAII) | `close()` | `await close()` or `async with` | `Close()` | `close()` or try-with-resources |
| File timestamps | `FileTimestamp::system_time()` (nanoseconds), `unix_nanos()` | `FileTimestamp.toDate()` (milliseconds), `unixNanos()` | `FileTimestamp.to_datetime()` (microseconds), `unix_nanos()` | `FileTimestamp.Time()` (nanoseconds), `UnixNanos()` | `FileTimestamp.toInstant()` (nanoseconds), `unixNanos()` (a `long`: years 1677 to 2262) |
| Upload dates | `with_timestamps(created, updated)` | `timestamps: { createdAt, updatedAt }` | `timestamps=FileTimestamps(created_at, updated_at)` | `Timestamps: &FileTimestamps{CreatedAt, UpdatedAt}` | `withTimestamps(createdAt, updatedAt)` |
| Streaming upload source | `Stream<Item = io::Result<Bytes>>` | `AsyncIterable<Uint8Array>` (a throwing iterator is the `Err`) | iterable or async iterable of `bytes` (a raising iterator is the error) | `io.Reader` (a read error is the failure) | `InputStream` (an `IOException` is the failure) |
| Download stream | `Streaming<DownloadResponse>` | `AsyncIterableIterator<Uint8Array>` | async generator of `bytes` | `io.ReadCloser` (`Close` cancels the stream) | `DownloadStream`, an `Iterator<byte[]>` that is `AutoCloseable` (`close` cancels the stream) |
| Verified download target | `&mut impl AsyncWrite` | Node.js `Writable` or WHATWG `WritableStream` | any object with a sync or async `write(bytes)` | `io.Writer` | `OutputStream` |
| TLS settings | `ClientTlsConfig` | `grpc.ChannelCredentials` | `grpc.ChannelCredentials` | `*tls.Config` | `io.grpc.ChannelCredentials` |
| `max_decoding_message_size` with your own channel | applies | refused with a `config` error: grpc-js only reads the limit from the channel, so set `grpc.max_receive_message_length` on it | refused with `RociaDbConfigError`, for the same reason in grpc | applies (sent as a per-call option) | applies (sent as a per-call option) |
| Secrets in memory | `SecretString`, zeroized on drop | plain strings | plain strings (never in a `repr`) | plain strings in unexported fields; every type holding one formats redacted | plain strings in private fields; every type holding one formats redacted |
| Generated protobuf types | not exposed (the four that appear in signatures are re-exported); *2.1*: three, `CollectionInfo`, `DownloadResponse` and `UploadRequest`, since `Neighbor` becomes the SDK's own struct, frozen at its 2.0 fields, derives and encoding | not exposed — generate raw types from [`proto/`](proto/) here | not exposed (`rociadb_sdk._pb` is private) | internal (`internal/pb`); the three that appear in signatures are aliased: `CollectionInfo`, `Neighbor`, `UploadRequest` | generated into `rocia.v1` (the `.proto` has no `java_package`); `CollectionInfo` and `Neighbor` are SDK records, and only `rocia.v1.Rocia.UploadRequest` appears in a signature |
| Default values as constants | private | exported (`DEFAULT_PAGE_SIZE`, `UPLOAD_CHUNK_BYTES`, `DEFAULT_MAX_FILE_BYTES`, `DEFAULT_CONNECT_TIMEOUT_MS`, `DEFAULT_TOKEN_REQUEST_TIMEOUT_MS`) — the same values, read-only, no capability | exported likewise (`DEFAULT_PAGE_SIZE`, `UPLOAD_CHUNK_BYTES`, `DEFAULT_MAX_FILE_BYTES`, `DEFAULT_CONNECT_TIMEOUT`, `DEFAULT_TOKEN_REQUEST_TIMEOUT`) | private | private |
| A second form of one operation *2.1* | Sibling methods: `get_document_versioned`, `get_node_versioned`, `neighbor_entries_out` / `neighbor_entries_in` (another shape; the neighbor entries take `NeighborOptions` after `cursor`); `download_file_range` (options a streaming method has no slot for) | Overloads of the 2.0 method, declared before its unchanged signature, taking an options object last: `getDocument(t, c, id, { withVersion: true })`, `getNode(..)`, `neighborsOut(t, g, from, label, limit, cursor, { includeNodes, includeEdges })`, `downloadFileStream(t, b, f, { offset, length, ifVersion })`, `queryDocuments(t, c, filters, sort, limit, cursor, { comparisons })`. `Parameters<>` / `ReturnType<>` see the 2.0 form only | The 2.0 method takes a keyword-only flag or options: `get_document(.., with_version=True)`, `get_node(.., with_version=True)`, `neighbors_out(.., limit, cursor, options=NeighborOptions(..))`, `query_documents(.., limit, cursor, options=DocumentQueryOptions(..))`; and an optional last argument: `download_file_stream(t, b, f, DownloadRange(..))` | Sibling methods, never a variadic option: `GetDocumentVersioned`, `GetNodeVersioned`, `NeighborEntriesOut` / `NeighborEntriesIn` (options after `cursor`), `DownloadFileRange` | Sibling methods, never an overload: `getDocumentVersioned`, `getNodeVersioned`, `statFileVersioned`, `neighborEntriesOut` / `neighborEntriesIn` (options after `cursor`), `downloadFileRange` |
| A read with its version *2.1* | `Versioned<T> { value, version: Option<String> }` | `Versioned<T> { value, version? }`, for the literal `{ withVersion: true }` only | `Versioned(value, version)`; `with_version=flag` with a runtime `bool` returns either shape | The version as a second result, `(string, error)`, with the value decoded into `&out` (Go methods cannot be generic) | `Versioned<T>` (`value()`, `version(): Optional<String>`) |
| File version *2.1* | `FileMetadata.version: Option<String>`, compared by `==` | `FileMetadata.version?: string`, an own key only when reported | `FileMetadata.version: Optional[str]`, keyword-only and ignored by `==` and `hash` | `FileMetadata.Version string`, `""` when not reported | `statFileVersioned(t, b, f): Versioned<FileMetadata>`; `FileMetadata` keeps its five record components, since a sixth would break its constructor and every record pattern |
| Write conditions *2.1* | `WriteCondition::{IfVersion(String), IfAbsent}` in a `condition` field, set by `with_if_version` / `with_if_absent`; the last call wins | Two fields, `ifVersion?: string` and `ifAbsent?: boolean`; `ifVersion` together with `ifAbsent: true` is refused with `kind: "validation"`, and `ifAbsent: false` is no condition | Two fields, `if_version=` and `if_absent=`; `if_version=` together with `if_absent=True` is a `RociaDbValidationError` | An opaque comparable `WriteCondition` in a `Condition` field: `rociadb.IfVersion(v)` or `rociadb.IfAbsent()`; the zero value is no condition, and `IfVersion("")` is refused, not taken for none | `withIfVersion(v)` / `withIfAbsent()`, read back with `ifVersion()` / `ifAbsent()`; the last call wins; no condition type |
| Comparison operators *2.1* | Four more `DocumentQueryOperator` variants (`Gt`, `Gte`, `Lt`, `Lte`) in the one filter list; the enum is `#[non_exhaustive]` | A separate `comparisons` list in a trailing options object (`DocumentQueryComparison { field, operator, value }`), ANDed with `filters`. `DocumentQueryOperator` is unchanged: widening it would break callers' `Record<>` maps and exhaustive switches | A separate `comparisons` list in `options=DocumentQueryOptions(..)` (`DocumentQueryComparison`, `DocumentQueryComparisonOperator.GT`). `DocumentQueryOperator` is unchanged: a new member would break a typed caller's exhaustive match under mypy | Four more `QueryOperator` constants (`QueryGt` … `QueryLte`) in `QueryFilter` | `DocumentQueryComparison` values in the same filter list: the `filters` parameter of `queryDocuments` widens from `List<DocumentQueryFilter>` to `List<? extends DocumentFilter>` (the same erasure, and `RociaDbClient` is final). `DocumentQueryOperator` is unchanged: a new constant would break an exhaustive `switch` |
| Neighbor payloads *2.1* | Raw `node_json` / `edge_json: Option<Vec<u8>>`, decoded on demand by `node::<T>()` / `edge::<T>()` | Decoded with the page into `node?` / `edge?` (`unknown`, typed by a cast to `Page<NeighborEntry<N, E>>`); an undecodable payload fails the page with `kind: "decode"` | Raw `node_json` / `edge_json: Optional[bytes]`, decoded on demand by `node(decoder=...)` / `edge(decoder=...)`; `NeighborEntry` subclasses `Neighbor` | Raw `NodeValue` / `EdgeValue json.RawMessage` (`nil` when absent), decoded by `DecodeNode(&out)` / `DecodeEdge(&out)`, which return `(bool, error)` | `nodeJson()` / `edgeJson(): Optional<byte[]>` (copies), decoded by `node(Class<T>)` / `edge(Class<T>)`; a JSON `null` payload reads as empty |
| No result, or a value the server did not report *2.1* | `None` (`Option<GraphPath>`, `version: Option<String>`) | An absent property; `shortestPath` resolves to `undefined` | `None` | `nil` (a `*GraphPath` with a `nil` error, a payload) or `""` (a version) | `Optional.empty()` (`Optional<GraphPath>`, `version()`, `nodeJson()`) |
| Path steps from a label *2.1* | `From<&str>`, `From<String>`, `From<&String>`: `with_steps(["team", "member"])` | A string stands for a step: `steps: ["team", { label: "has", direction: "in" }]` | A `str` stands for a step: `steps=["team", PathStep("has", PathDirection.IN)]`; a bare `str` given as `steps` or `via` is refused | No conversion: `Steps: []rociadb.PathStep{{Label: "team"}, {Label: "has", Direction: rociadb.PathIn}}` | `PathStep.of("team")` |
| Path direction *2.1* | `PathDirection::{Out, In, Any}` | `"out" \| "in" \| "any"`; any other string is refused with `kind: "validation"` | `PathDirection.OUT` / `IN` / `ANY` (a `StrEnum`; a plain string is coerced, and an unknown one is a `RociaDbValidationError`) | `PathOut`, `PathIn`, `PathAny`; the zero value is the default (`OUT` for the search, the search's direction for a step) and is sent explicitly; any other value is sent as a direction the contract does not define, never truncated or mapped into a defined one, and the server refuses it with `INVALID_ARGUMENT` | `PathDirection.OUT` / `IN` / `ANY` |
| A path of the wrong length (steps an older server dropped) *2.1* | `RociaDbError::PathLengthMismatch { expected, actual }` | `kind: "pathLengthMismatch"`, `expectedHops`, `actualHops` | `RociaDbPathLengthMismatchError`, `expected`, `actual` | `KindPathLengthMismatch`, `ExpectedHops`, `ActualHops` | `Kind.DECODE` (the set of kinds is closed) with `isPathLengthMismatch()`, `expectedHops()`, `actualHops()` |
| A response over the receive limit (a neighbor page with payloads, a large batch read) *2.1* | `OUT_OF_RANGE` (tonic) | `RESOURCE_EXHAUSTED`, no `reason` (grpc-js) | `RESOURCE_EXHAUSTED`, `reason` `None` (grpcio) | `RESOURCE_EXHAUSTED`, empty `Reason()` (grpc-go) | `RESOURCE_EXHAUSTED`, no `reason()` (grpc-java) |
| New result types *2.1* | `#[non_exhaustive]` structs, built by the SDK only | Plain interfaces | Frozen dataclasses | Plain structs | Final classes with record-style accessors, value equality and a public `of(..)` factory; not records, so a later contract can extend them |
| The 2.0 `Neighbor` type *2.1* | Unchanged (`node_id`, `edge_id`): now a struct the SDK owns instead of the generated message | Unchanged (`nodeId`, `edgeId`) | Unchanged (`node_id`, `edge_id`) | The alias of the generated message gains `NodeJson` / `EdgeJson`, always `nil` from `NeighborsOut` / `NeighborsIn` | The record is unchanged |

## Adopting a contract in an SDK

1. Copy `proto/vX.Y.Z/rocia.proto` into the SDK, at whatever path its build
   expects, **without changing a byte** (not even the comments).
2. Write the contract version, `X.Y.Z` and nothing else, in a `proto/CONTRACT`
   file next to it.
3. Run a CI step that fails when the copy drifts:

   ```bash
   contract="$(cat proto/CONTRACT)"
   curl -fsSL "https://raw.githubusercontent.com/RociaDB/rociadb-sdks/main/proto/v${contract}/rocia.proto" -o /tmp/rocia.proto
   cmp /tmp/rocia.proto path/to/the/sdk/copy.proto
   ```

   It needs no secret, so it works on pull requests from forks.
4. Update the SDK's row in [The SDKs](#the-sdks) and, for a new capability, the
   tables above.

## Publishing a new server contract

Until it is automated from the server's own CI:

1. Copy the server's `proto/rocia/v1/rocia.proto` at its release tag
   `vX.Y.Z` to `proto/vX.Y.Z/rocia.proto` here.
2. Add a row to [Server contracts](#server-contracts) saying what it added.
3. Open a pull request. CI refuses any change to a contract already published.

## License

Apache-2.0. See [`LICENSE`](LICENSE).
