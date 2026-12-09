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
| Rust | [`rociadb-core-sdk-rust`](https://github.com/RociaDB/rociadb-core-sdk-rust) | [`rociadb-sdk`](https://crates.io/crates/rociadb-sdk) on crates.io | 2.0.0 | rocia-db 1.0.0 | Rust 1.85 or newer | released: [crates.io 2.0.0](https://crates.io/crates/rociadb-sdk/2.0.0), tag `v2.0.0`; `main` holds an unreleased 2.0.1 (CI and docs only) |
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
| 2.0 | rocia-db 1.0.0 | The 23 RPCs and every helper, setting and error cause in [Capabilities](#capabilities), with the behaviour in [Behaviour every SDK shares](#behaviour-every-sdk-shares). |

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
does not have yet arrives empty: an empty `version` from `GetDoc`, `GetNode`,
`BatchGetDoc` or `Stat` is how a client tells it is talking to a server older
than 1.1.0. A value added to an existing enum is refused, not ignored: a server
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

Every SDK at 2.x covers all 23 RPCs. Names translate mechanically between
languages (snake_case in Rust and Python, camelCase in TypeScript and Java,
exported PascalCase in Go, where every call also takes a leading `ctx`); the
table is here so nobody has to guess.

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

## Behaviour every SDK shares

These are properties of the SDKs, not of the server, and every SDK must keep
them:

- **One method per operation**, optional parameters in an options value passed
  last, pagination as `limit` then `cursor`, `tenant_id` first.
- **Pagination**: an explicit page size of 20 when the caller gives none; a zero
  limit refused locally; an absent next cursor is the only end-of-list signal.
- **Idempotency keys** generated when the caller supplies none:
  `put_document:{collection}:<uuid>`, `delete_document:{collection}:<uuid>`,
  `put_node:<uuid>`, `add_edge:<uuid>`, `delete_edge:<uuid>`,
  `upload_file:<uuid>`, `delete_file:<uuid>`. A document write with a node
  binding reuses one key for both writes; the raw upload generates none.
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
- **Verified downloads** check the size, then the SHA-256, against what `Stat`
  reported.
- **Errors**: one closed set of causes — status, config, connection, auth,
  encode, decode, io, validation, checksum mismatch, size mismatch — with
  predicates for unauthenticated, permission denied, not found, invalid
  argument, already exists and aborted.
- **Logging** never includes a token, a client secret, a client id, a token URL
  or a payload.

## Where the languages differ

Deliberate differences, each the idiom of its language:

| Topic | Rust | TypeScript | Python | Go | Java |
| --- | --- | --- | --- | --- | --- |
| Concurrency model | async (Tokio) | `Promise` | `asyncio` (`grpc.aio`) | blocking calls taking a `context.Context` | `CompletableFuture`, each call on a virtual thread; cancelling the future cancels the call |
| Optional parameters | `#[non_exhaustive]` structs, `new()` + `with_*` setters | plain option objects | frozen dataclasses | plain structs whose zero value means "defaults" (`WriteOptions{RequestID: ..}`) | immutable option classes, `defaults()` / `of(..)` plus `with*` methods returning a copy |
| Typed decoding of a payload | generic `T: DeserializeOwned` | generic `T` (unchecked) | `decoder=` callable (no reified generics) | decode into a pointer (`GetDocument(.., &out)`); pages carry `json.RawMessage` with `Decode` / `DecodeAll` (Go methods cannot be generic) | a `Class<T>` argument (Jackson); `JsonNode.class` when the shape is unknown |
| Pagination arguments | `Option<u32>`, `Option<&str>` | `limit?: number`, `cursor?: string` | `limit: Optional[int] = None`, `cursor: Optional[str] = None` | `limit *uint32` (`nil` = default, `rociadb.Limit(n)`), `cursor string` (`""` = first page) | `Integer limit` (`null` = default), `String cursor` (`null` = first page) |
| Durations | `Duration` | milliseconds | seconds (`float`) | `time.Duration` | `java.time.Duration` |
| `uint64` values | `u64` | `bigint` | `int` | `uint64` | `long`, read as unsigned (`Long.toUnsignedString`) |
| Edge endpoints | `from`, `to` | `from`, `to` | `from_id`, `to_id` (`from` is a keyword) | `From`, `To` | `from`, `to` (`EdgeInput.builder()` names them) |
| Errors | `RociaDbError` enum, `match` on variants (`Status`, `Config`, …) | one `RociaDbError` class, narrow on `kind` (`"status"`, `"config"`, …) | `RociaDbError` base class, one subclass per cause (`RociaDbStatusError`, `RociaDbConfigError`, …) | `*rociadb.Error` with a `Kind` (`KindStatus`, `KindConfig`, …), `errors.As`, `rociadb.Is*` predicates | one unchecked `RociaDbException`, narrow on `kind()` (`Kind.STATUS`, `Kind.CONFIG`, …); `RociaDbException.unwrap` strips the `CompletionException` of `join()` |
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
| Generated protobuf types | not exposed (the four that appear in signatures are re-exported) | not exposed — generate raw types from [`proto/`](proto/) here | not exposed (`rociadb_sdk._pb` is private) | internal (`internal/pb`); the three that appear in signatures are aliased: `CollectionInfo`, `Neighbor`, `UploadRequest` | generated into `rocia.v1` (the `.proto` has no `java_package`); `CollectionInfo` and `Neighbor` are SDK records, and only `rocia.v1.Rocia.UploadRequest` appears in a signature |
| Default values as constants | private | exported (`DEFAULT_PAGE_SIZE`, `UPLOAD_CHUNK_BYTES`, `DEFAULT_MAX_FILE_BYTES`, `DEFAULT_CONNECT_TIMEOUT_MS`, `DEFAULT_TOKEN_REQUEST_TIMEOUT_MS`) — the same values, read-only, no capability | exported likewise (`DEFAULT_PAGE_SIZE`, `UPLOAD_CHUNK_BYTES`, `DEFAULT_MAX_FILE_BYTES`, `DEFAULT_CONNECT_TIMEOUT`, `DEFAULT_TOKEN_REQUEST_TIMEOUT`) | private | private |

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
