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

Each file is a byte-for-byte copy of the server's `proto/rocia/v1/rocia.proto`
at that release tag. A published file is **never modified**: a new server
release gets a new directory. An SDK targeting a contract copies that file and
checks in CI that its copy is still identical (see
[Adopting a contract in an SDK](#adopting-a-contract-in-an-sdk)).

An older server answers every call of a newer contract; it simply leaves out
what was added (a 1.0.0 client talking to an older server gets empty `ids`, and
its upload dates are ignored).

## Capabilities

Every SDK at 2.x covers all 23 RPCs. Names translate mechanically between
languages (snake_case in Rust and Python, camelCase in TypeScript); the table is
here so nobody has to guess.

### Documents

| RPC | Rust | TypeScript | Python |
| --- | --- | --- | --- |
| `PutDoc` (+ optional `PutNode` binding) | `put_document(t, c, id, &value, DocumentWriteOptions)` | `putDocument(t, c, id, value, { requestId?, nodeBinding? })` | `put_document(t, c, id, value, DocumentWriteOptions(...))` |
| `GetDoc` | `get_document::<T>(t, c, id)` | `getDocument<T>(t, c, id)` | `get_document(t, c, id, decoder=...)` |
| `DeleteDoc` | `delete_document(t, c, id, WriteOptions)` | `deleteDocument(t, c, id, { requestId? })` | `delete_document(t, c, id, WriteOptions(...))` |
| `ListDoc` | `list_documents::<T>(t, c, limit, cursor)` | `listDocuments<T>(t, c, limit?, cursor?)` | `list_documents(t, c, limit, cursor)` |
| `FindByField` | `search_documents::<T, V>(t, c, field, &value, limit, cursor)` | `searchDocuments<T>(t, c, field, value, limit?, cursor?)` | `search_documents(t, c, field, value, limit, cursor)` |
| `QueryDoc` | `query_documents::<T>(t, c, &filters, &sort, limit, cursor)` | `queryDocuments<T>(t, c, filters, sort, limit?, cursor?)` | `query_documents(t, c, filters, sort, limit, cursor)` |
| `ListCollections` | `list_collections(t, limit, cursor)` | `listCollections(t, limit?, cursor?)` | `list_collections(t, limit, cursor)` |

### Graph

| RPC | Rust | TypeScript | Python |
| --- | --- | --- | --- |
| `PutNode` | `put_node(t, g, id, &value, WriteOptions)`, `put_nodes(t, g, nodes)` | `putNode(t, g, id, value, { requestId? })`, `putNodes(t, g, nodes)` | `put_node(t, g, id, value, WriteOptions(...))`, `put_nodes(t, g, nodes)` |
| `GetNode` | `get_node::<T>(t, g, id)` | `getNode<T>(t, g, id)` | `get_node(t, g, id, decoder=...)` |
| `AddEdge` | `add_edge(t, g, EdgeInput)`, `add_edges(t, g, edges)` | `addEdge(t, g, edge)`, `addEdges(t, g, edges)` | `add_edge(t, g, EdgeInput(...))`, `add_edges(t, g, edges)` |
| `GetEdge` | `get_edge::<T>(t, g, id) -> Edge<T>` | `getEdge<T>(t, g, id): Edge<T>` | `get_edge(t, g, id) -> Edge` |
| `DeleteEdge` | `delete_edge(t, g, id, WriteOptions)` | `deleteEdge(t, g, id, { requestId? })` | `delete_edge(t, g, id, WriteOptions(...))` |
| `NeighborsOut` | `neighbors_out(t, g, from, label, limit, cursor)` | `neighborsOut(t, g, from, label, limit?, cursor?)` | `neighbors_out(t, g, from_id, label, limit, cursor)` |
| `NeighborsIn` | `neighbors_in(t, g, to, label, limit, cursor)` | `neighborsIn(t, g, to, label, limit?, cursor?)` | `neighbors_in(t, g, to_id, label, limit, cursor)` |
| `ListGraphs` | `list_graphs(t, limit, cursor)` | `listGraphs(t, limit?, cursor?)` | `list_graphs(t, limit, cursor)` |
| `ListNodes` | `list_nodes(t, g, limit, cursor)` | `listNodes(t, g, limit?, cursor?)` | `list_nodes(t, g, limit, cursor)` |

Helpers built on them, in every SDK: `neighbor_nodes_out` / `neighborNodesOut`
and `neighbor_nodes_in` / `neighborNodesIn` (one page plus each neighbor's
payload), and `get_outgoing_neighbor_nodes` / `getOutgoingNeighborNodes` and
`get_incoming_neighbor_nodes` / `getIncomingNeighborNodes` (every page,
unbounded). Python uses the Rust spellings.

### Files

| RPC | Rust | TypeScript | Python |
| --- | --- | --- | --- |
| `Upload` — in-memory, assisted | `upload_file(t, b, f, bytes, FileUploadOptions)` | `uploadFile(t, b, f, bytes, options?)` | `upload_file(t, b, f, data, FileUploadOptions(...))` |
| `Upload` — streaming, re-chunked and validated | `upload_file_chunked(t, b, f, chunks, FileStreamUploadOptions)` | `uploadFileChunked(t, b, f, chunks, options)` | `upload_file_chunked(t, b, f, chunks, FileStreamUploadOptions(...))` |
| `Upload` — raw, caller-built messages | `upload_file_stream(requests)` | `uploadFileStream(requests)` | `upload_file_stream(requests)` |
| `Download` | `download_file_stream`, `download_file`, `download_file_verified`, `download_file_verified_to` | `downloadFileStream`, `downloadFile`, `downloadFileVerified`, `downloadFileVerifiedTo` | `download_file_stream`, `download_file`, `download_file_verified`, `download_file_verified_to` |
| `Stat` | `stat_file(t, b, f) -> FileMetadata` | `statFile(t, b, f): FileMetadata` | `stat_file(t, b, f) -> FileMetadata` |
| `Delete` | `delete_file(t, b, f, WriteOptions)` | `deleteFile(t, b, f, { requestId? })` | `delete_file(t, b, f, WriteOptions(...))` |
| `ListBuckets` | `list_buckets(t, limit, cursor)` | `listBuckets(t, limit?, cursor?)` | `list_buckets(t, limit, cursor)` |
| `ListFiles` | `list_files(t, b, limit, cursor)` | `listFiles(t, b, limit?, cursor?)` | `list_files(t, b, limit, cursor)` |

### Tenants

| RPC | Rust | TypeScript | Python |
| --- | --- | --- | --- |
| `ListTenants` | `list_tenants(limit, cursor)` | `listTenants(limit?, cursor?)` | `list_tenants(limit, cursor)` |

### Client, authentication and resilience

| Capability | Rust | TypeScript | Python |
| --- | --- | --- | --- |
| Build a client | `RociaDbBuilder::new()…build().await` | `new RociaDbBuilder()…build()` | `await RociaDbBuilder()…build()` |
| Build on your own channel | `build_with_channel(Channel)` | `buildWithChannel(grpc.Channel)` | `build_with_channel(grpc.aio.Channel)` |
| Settings | `host`, `auth_client_credentials`, `disable_auth`, `connect_timeout`, `request_timeout`, `tls_config`, `http2_keep_alive`, `max_decoding_message_size`, `max_file_bytes` | the same, in camelCase | the same names |
| Refresh the token now / lazily | `refresh_auth_token()`, `invalidate_auth_token()` | `refreshAuthToken()`, `invalidateAuthToken()` | `refresh_auth_token()`, `invalidate_auth_token()` |
| Replay `ABORTED` with backoff | `retry(&RetryPolicy, op)` | `retry(policy, op)` | `retry(RetryPolicy(...), op)` |
| Standalone token handling | `auth::fetch_token`, `auth::TokenManager` | `fetchToken`, `TokenManager` | `fetch_token`, `TokenManager` |
| Release the connection | drop the last client clone | `close()` | `await close()` / `async with` |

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

| Topic | Rust | TypeScript | Python |
| --- | --- | --- | --- |
| Concurrency model | async (Tokio) | `Promise` | `asyncio` (`grpc.aio`) |
| Optional parameters | `#[non_exhaustive]` structs, `new()` + `with_*` setters | plain option objects | frozen dataclasses |
| Typed decoding of a payload | generic `T: DeserializeOwned` | generic `T` (unchecked) | `decoder=` callable (no reified generics) |
| Pagination arguments | `Option<u32>`, `Option<&str>` | `limit?: number`, `cursor?: string` | `limit: Optional[int] = None`, `cursor: Optional[str] = None` |
| Durations | `Duration` | milliseconds | seconds (`float`) |
| `uint64` values | `u64` | `bigint` | `int` |
| Edge endpoints | `from`, `to` | `from`, `to` | `from_id`, `to_id` (`from` is a keyword) |
| Errors | `RociaDbError` enum, `match` on variants (`Status`, `Config`, …) | one `RociaDbError` class, narrow on `kind` (`"status"`, `"config"`, …) | `RociaDbError` base class, one subclass per cause (`RociaDbStatusError`, `RociaDbConfigError`, …) |
| Failure | `Result<T>` | rejected `Promise` | raised exception |
| Releasing the client | drop the last clone (RAII) | `close()` | `await close()` or `async with` |
| File timestamps | `FileTimestamp::system_time()` (nanoseconds), `unix_nanos()` | `FileTimestamp.toDate()` (milliseconds), `unixNanos()` | `FileTimestamp.to_datetime()` (microseconds), `unix_nanos()` |
| Upload dates | `with_timestamps(created, updated)` | `timestamps: { createdAt, updatedAt }` | `timestamps=FileTimestamps(created_at, updated_at)` |
| Streaming upload source | `Stream<Item = io::Result<Bytes>>` | `AsyncIterable<Uint8Array>` (a throwing iterator is the `Err`) | iterable or async iterable of `bytes` (a raising iterator is the error) |
| Download stream | `Streaming<DownloadResponse>` | `AsyncIterableIterator<Uint8Array>` | async generator of `bytes` |
| Verified download target | `&mut impl AsyncWrite` | Node.js `Writable` or WHATWG `WritableStream` | any object with a sync or async `write(bytes)` |
| TLS settings | `ClientTlsConfig` | `grpc.ChannelCredentials` | `grpc.ChannelCredentials` |
| `max_decoding_message_size` with your own channel | applies | refused with a `config` error: grpc-js only reads the limit from the channel, so set `grpc.max_receive_message_length` on it | refused with `RociaDbConfigError`, for the same reason in grpc |
| Secrets in memory | `SecretString`, zeroized on drop | plain strings | plain strings (never in a `repr`) |
| Generated protobuf types | not exposed (the four that appear in signatures are re-exported) | not exposed — generate raw types from [`proto/`](proto/) here | not exposed (`rociadb_sdk._pb` is private) |
| Default values as constants | private | exported (`DEFAULT_PAGE_SIZE`, `UPLOAD_CHUNK_BYTES`, `DEFAULT_MAX_FILE_BYTES`, `DEFAULT_CONNECT_TIMEOUT_MS`, `DEFAULT_TOKEN_REQUEST_TIMEOUT_MS`) — the same values, read-only, no capability | exported likewise (`DEFAULT_PAGE_SIZE`, `UPLOAD_CHUNK_BYTES`, `DEFAULT_MAX_FILE_BYTES`, `DEFAULT_CONNECT_TIMEOUT`, `DEFAULT_TOKEN_REQUEST_TIMEOUT`) |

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
