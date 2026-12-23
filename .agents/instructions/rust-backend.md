# BiblioGenius - Rust Backend Conventions

> **Edition**: Rust 2024 | **Framework**: Axum 0.7 | **ORM**: SeaORM 0.12
>
> Architecture enforcement rules are in `.agents/instructions/architecture.md`.
> This file covers Rust-specific conventions, patterns, and migration guidance.

---

## Architecture Layers

> **Current State**: Many handlers bypass services (technical debt). Migration in progress via Strangler Fig.

```
TARGET ARCHITECTURE (Clean Architecture)
=========================================

+-------------------------------------------------------------+
|  API Layer (src/api/)                                       |
|  - Axum handlers: extract -> validate -> delegate -> respond|
|  - NO business logic, NO direct DB access                   |
|  - Receives Arc<dyn Repository> via AppState                |
+-------------------------------------------------------------+
|  Domain Layer (src/domain/)                                 |
|  - Repository traits (abstractions only)                    |
|  - DomainError enum                                         |
|  - NO framework dependencies (no SeaORM, no Axum)           |
+-------------------------------------------------------------+
|  Infrastructure Layer (src/infrastructure/)                 |
|  - SeaORM implementations of repository traits              |
|  - External API clients                                     |
|  - Converts DomainError <-> DbErr                           |
+-------------------------------------------------------------+
|  Service Layer (src/services/)                              |
|  - Business logic, orchestration                            |
|  - Transaction management                                   |
|  - Uses repository traits (not concrete impls)              |
+-------------------------------------------------------------+
|  Data Layer (src/models/)                                   |
|  - DTOs for API responses (Book, Copy, Contact)             |
|  - SeaORM entities (internal)                               |
|  - Conversion: Entity <-> DTO                               |
+-------------------------------------------------------------+

DEPENDENCY FLOW (Clean Architecture Rule)
=========================================

  API -> Domain (traits) <- Infrastructure (impl)
         ^
      Services
         ^
      Domain (uses traits, not concrete types)
```

**Rules**:
1. API handlers delegate to services or repositories, never direct DB
2. Domain layer has ZERO external dependencies
3. All DB access goes through repository implementations
4. DTOs in `models/` are the API contract - do not change field names/types

---

## Error Handling

### Service Layer Errors

```rust
#[derive(Debug)]
pub enum ServiceError {
    Database(String),
    NotFound,
    InvalidState(String),
    Validation(String),
}

impl From<sea_orm::DbErr> for ServiceError {
    fn from(e: sea_orm::DbErr) -> Self {
        ServiceError::Database(e.to_string())
    }
}
```

### API Layer Errors

```rust
// Use tuple (StatusCode, Json) for error responses
async fn handler(...) -> Result<Json<T>, (StatusCode, Json<Value>)> {
    service::do_something(&db, id).await.map_err(|e| match e {
        ServiceError::NotFound => (
            StatusCode::NOT_FOUND,
            Json(json!({ "error": "Resource not found" }))
        ),
        ServiceError::Database(msg) => (
            StatusCode::INTERNAL_SERVER_ERROR,
            Json(json!({ "error": msg }))
        ),
        // ...
    })?;
    Ok(Json(result))
}
```

### External API Errors

```rust
// Simple String errors for external integrations
pub async fn fetch_metadata(isbn: &str) -> Result<Metadata, String> {
    let resp = client.get(&url).send().await
        .map_err(|e| format!("Request failed: {}", e))?;
    // ...
}
```

---

## Async & HTTP Clients

### Shared HTTP Client (preferred)

```rust
// Build once, reuse via Axum State
let http_client = reqwest::Client::builder()
    .user_agent("BiblioGenius/1.0")
    .timeout(Duration::from_secs(5))
    .build()?;

Router::new()
    .with_state(AppState { db, http_client })
```

### Timeout Standards

| Source Type                        | Timeout | Rationale              |
| ---------------------------------- | ------- | ---------------------- |
| Local DB                           | -       | No timeout needed      |
| Fast APIs (Inventaire, OpenLibrary)| 5s      | Typically < 1s response|
| SPARQL endpoints (BNF)             | 10s     | Complex queries        |
| Google Books                       | 5s      | Rate-limited           |

### Parallel Fetching

```rust
use futures::stream::{self, StreamExt};

// Process up to 5 concurrent requests
let results: Vec<_> = stream::iter(items)
    .map(|item| async { fetch_one(item).await })
    .buffer_unordered(5)
    .collect()
    .await;
```

### Pinning a Future

Pin with `tokio::pin!(future);` (a statement on an existing variable), never with `std::pin::pin!`. The flutter_rust_bridge generator reads every file under `src/` and fails on the standard library's macro ("unexpected token"), even in a comment, which blocks every regeneration of the FFI bindings. Nothing else reports it: the code compiles, tests and clippy pass. Before finishing, `grep -rn "pin::pin" src` must return nothing.

### Durations That Outlive a Sleep

`tokio::time::Instant` and `std::time::Instant` are monotonic clocks, and on macOS and Linux they stop while the machine sleeps. Fine for a pause or a timeout. Not for a memory meant to last hours (a cache TTL, "leave this host alone for an hour"): a laptop closed overnight stretches a one-hour memory to the next morning. Age those by the wall clock:

```rust
/// How long ago `at` was. A clock set back makes it 0: the memory is kept, never lost.
fn age(at: SystemTime) -> Duration {
    SystemTime::now().duration_since(at).unwrap_or_default()
}
```

A wall-clock timestamp also makes the expiry testable without sleeping, on every platform: date the entry in the past (`SystemTime::now() - Duration::from_secs(2 * 3600)`). `Instant::checked_sub` gives no such guarantee: on Windows it returns `None` before the machine's start.

Origin: the publisher site fetcher kept for the life of the app (bibliogenius PR #15, 2026-11-17): its one-hour refusals and one-day robots.txt cache were aged with `tokio::time::Instant`.

---

## FFI Streams (`StreamSink`)

A long FFI call that should report progress takes a `StreamSink<Event>` and returns `Result<(), String>`; the Dart side gets a `Stream<Event>`. Three things the generated code does not make obvious (flutter_rust_bridge 2.11):

- **Send the outcome as the stream's last event.** The generated Dart starts the Rust function `unawaited`: an `Err` it returns never reaches the stream's listener. Put the result and the error code in the event type (`cover: Option<...>`, `error: Option<String>`), send it last, and return `Ok(())`.
- **Share the sink in an `Arc` rather than cloning it.** `StreamSink<T>` derives `Clone`, so it is `Clone` only when `T` is; an event that carries bytes or a large struct should not be. `Arc::new(sink)` lets a progress callback and the final send use the same sink.
- **`add` failing means nobody listens any more.** When the Dart subscription is cancelled (the screen closed), the receive port closes and the next `sink.add` returns `Err`. Use it to stop work nobody waits for, rather than ignore it.

```rust
pub async fn long_job(sink: StreamSink<JobEvent>) -> Result<(), String> {
    let sink = Arc::new(sink);
    let steps = sink.clone();
    let report = move |step: Step| steps.add(JobEvent::step(step)).is_ok(); // false: the screen is gone
    let outcome = run_job(report).await; // stops at the first `false`
    let _ = sink.add(JobEvent::outcome(outcome)); // the last event, error included
    Ok(())
}
```

Origin: the publisher cover lookup's progress (bibliogenius PR #15, 2026-11-17), where a lookup the user left kept its turn on a slow host and made the next book's lookup time out.

---

## Database (SeaORM)

### Query Patterns

```rust
// Simple find
let book = book::Entity::find_by_id(id).one(db).await?;

// Filtered query with conditions
let books = book::Entity::find()
    .filter(book::Column::Title.contains(&query))
    .filter(book::Column::IsOwned.eq(true))
    .order_by_asc(book::Column::Title)
    .all(db)
    .await?;

// Always use .as_ref() before .and_then() to avoid moves
let year = entity.claims.publication_date
    .as_ref()
    .and_then(|v| v.first().cloned());
```

### Transactions

```rust
use sea_orm::TransactionTrait;

let txn = db.begin().await?;

// Multiple operations
book::Entity::insert(book_model).exec(&txn).await?;
copy::Entity::insert(copy_model).exec(&txn).await?;

txn.commit().await?;
```

---

## API Endpoints (Axum)

### Handler Signature

```rust
use axum::{extract::{State, Path, Query}, Json};

pub async fn get_book(
    State(db): State<DatabaseConnection>,
    Path(id): Path<i32>,
) -> Result<Json<Book>, (StatusCode, Json<Value>)> {
    // ...
}
```

### Response Consistency

```rust
// Success: Return data directly
Ok(Json(book))

// Success with message
Ok(Json(json!({ "id": new_id, "message": "Created" })))

// Error: Always use { "error": "..." } structure
Err((StatusCode::NOT_FOUND, Json(json!({ "error": "Book not found" }))))
```

---

## External API Integration

### URL Construction

```rust
// Always use helper for image URLs
fn get_entity_image_url(entity: &Entity) -> Option<String> {
    // Priority: entity.image.url > claims.image
    if let Some(img) = &entity.image {
        return Some(normalize_url(&img.url));
    }
    entity.claims.image.as_ref()
        .and_then(|v| v.first().cloned())
        .map(|hash| normalize_url(&hash))
}

fn normalize_url(url: &str) -> String {
    if url.starts_with("http") { url.to_string() }
    else if url.starts_with("/") { format!("https://example.io{}", url) }
    else { format!("https://example.io/img/{}", url) }
}
```

### Batch Fetching

```rust
// Chunk large URI lists to avoid URL length limits
const BATCH_SIZE: usize = 50;

for chunk in uris.chunks(BATCH_SIZE) {
    let joined = chunk.join("|");
    let url = format!("{}?uris={}", API_URL, joined);
    // ...
}
```

---

## Module System & Feature Flags

### Compile-time Features (Cargo.toml)

```toml
[features]
default = ["desktop", "mcp"]
desktop = []           # Desktop binary
mcp = []               # MCP server support
experimental = []      # Experimental features
```

### Runtime Module Toggles

Modules are enabled/disabled via `installation_profile.enabled_modules`:

```rust
// Check if module is enabled
let profile = get_installation_profile(&db).await?;
if profile.enabled_modules.contains("google_books") {
    // Include Google Books in search
}

// Disable specific fallbacks
if profile.enabled_modules.contains("disable_fallback:openlibrary") {
    // Skip OpenLibrary
}
```

### Adding a New Integration Module

1. Create `src/modules/integrations/new_source.rs`
2. Define response structs with `#[derive(Deserialize)]`
3. Implement `pub async fn search_new_source(query: &str) -> Result<Vec<T>, String>`
4. Add to `search_unified()` fallback chain in `api/integrations.rs`
5. Add module name to profile UI in Flutter

---

## Testing

### Unit Tests (in-module)

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_fetch_metadata() {
        let result = fetch_metadata("9782264024848").await;
        assert!(result.is_ok());
        assert_eq!(result.unwrap().title, "Martin Eden");
    }
}
```

### Integration Tests (tests/)

```rust
// tests/api_integration_test.rs
#[tokio::test]
async fn test_book_crud() {
    let db = setup_test_db().await;
    // Test full CRUD cycle
}
```

### Test Database

```rust
async fn setup_test_db() -> DatabaseConnection {
    let db = Database::connect("sqlite::memory:").await.unwrap();
    run_migrations(&db).await;
    db
}
```

### Tests that talk to a hub

The core sends nothing to the hub while its gate is closed (ADR-073,
`services/hub_gate.rs`). Integration tests in `tests/` start with the gate
closed: a test that plays a library registered on the hub opens it in its
setup, `rust_lib_app::services::hub_gate::set_open(true)`. Unit tests in
the crate start with the gate open and must never close it: the gate is
process-wide and they run in parallel. A new request to the hub is built
from `HubDirectoryService::hub_base_url_for_request()`;
`tests/hub_gate_single_exit_test.rs` fails otherwise.

### Seeding uuid-keyed rows

On the tables whose primary key is a uuid (books, copies, loans, tags, ... since ADR-044), `Entity::insert(model).exec(db).await?.last_insert_id` is the SQLite rowid (`"1"`), not the uuid. A test that then deletes or looks up that value touches no row, and its "row is gone" assertion holds trivially. Read the id back from the model that `ActiveModel::insert` returns:

```rust
let book = book::ActiveModel {
    title: Set("Martin Eden".to_string()),
    ..Default::default()
}
.insert(db)
.await?;
let book_id = book.id; // the uuid minted by before_save
```

Origin: the batch delete fix (bibliogenius PR #10, 2026-11-11). Two hub cover cleanup tests had been deleting book "1" and passing anyway.

---

## Post-Development Checks

**MANDATORY**: After completing any development work, run the following commands:

```bash
# 1. Format the files you touched
rustfmt src/path/to/touched.rs

# 2. Run linter (fix all warnings)
cargo clippy -- -D warnings

# 3. Run the tests that exercise the change, callers included
cargo test --lib -- <touched modules>
cargo test --test <integration file>   # only if one covers the change
```

`cargo test` without a filter is the exception: see principle 3 in `AGENTS.md`.

All three must pass before considering work complete. Clippy warnings should be fixed, not suppressed (unless there's a documented reason).

### Code behind a Cargo feature

The default features (`desktop`, `mcp`) do not include `account_sync`, which needs a cr-sqlite loader. Everything under `#[cfg(feature = "account_sync")]` is skipped by the three commands above: `src/api/frb/account_sync.rs`, and the tests of `services/cover_sync.rs` among others. A change there that passes the default run has not been compiled. Run the checks again with the feature when you touch that code:

```bash
cargo clippy --all-targets --features account_sync,crsqlite -- -D warnings
cargo test --features account_sync,crsqlite
```

The tests load `vendor/crsqlite/crsqlite.dylib`, which is not in git: see `vendor/crsqlite/README.md` to obtain it. A new worktree does not have it either, copy it there.

When a test you just wrote does not show up in the output, look for the feature gate before concluding it passed. Origin: bibliogenius PR #36 (2026-12-20), where a new `cover_sync` test was absent from a "8 passed" run and the wiring in `frb/account_sync.rs` had never been compiled.

### Formatting a few files

`cargo fmt` rewrites `src/frb_generated.rs`, which is generated and not kept rustfmt-clean, and it then shows up in the diff. Format only the files you touched (`rustfmt.toml` sets the edition):

```bash
rustfmt src/path/to/touched.rs
```

This is also the only way to format `src/api/frb/*.rs`, which `cargo fmt` does not see (see the FFI module layout in [Architecture](architecture.md)).

If you ran `cargo fmt` anyway, run `git diff` on each file you did not mean to change before restoring it. `git checkout <file>` discards every uncommitted change in that file, not only the formatting: never run it on a file that holds work in progress, yours or that of another session.

Origin: bibliogenius PR #36 (2026-12-20), where each `cargo fmt` had to be undone on code the PR did not change.

### Reading rows from cr-sqlite

`crsql_changes` is a virtual table that pushes down `db_version` and `site_id` only. A filter on `pk` or on `"table"` is applied after the scan, so asking it for a few hundred entities reads every row of the tables concerned, and one `pk = ?` query per entity costs the same scan each time (31 s for 175 entities of a 5,000-book library, against 0.5 s for the whole table). To read chosen entities, go through the real tables: `<table>__crsql_pks` (unique index on the key columns, `__crsql_key`) and `<table>__crsql_clock` (primary key `(key, col_name)`, `col_version`, `db_version`, `site_id` as an ordinal of `crsql_site_id`, `seq`; the `-1` row carries the causal length). That relies on the structure of cr-sqlite v0.16.3: keep a test that compares the result with `crsql_changes` on edited, deleted, re-created, received and composite-key rows, and break each column on purpose to see it fail (`full_rows_by_clock` in `src/services/crsqlite_engine.rs`).

### Measuring before optimising a query

Time the two or three candidate costs separately with a throwaway `#[ignore]` test on a synthetic library of realistic size (5,000 and 20,000 rows), in release mode, and print the time of the first, middle and last page. A cost that is flat across pages is a per-page constant (here, rereading a table); a cost that falls as the copy goes on is a reread of what is left (quadratic). Reasoning from the code had called the first one "constant" when it also grew with the library. Remove the probe before committing.

Origin: bibliogenius PR #36 (2026-12-20), local exchange of 5,000 books: 23.7 s down to 4.0 s by the change above; the second term (choosing the entities of a page) stays quadratic, 57 s at 20,000.

---

## Code Style

### Prefer Established Crates Over Custom Code

Before writing custom logic, check whether a well-established crate already solves the problem. Evaluate based on: download count (crates.io), maintenance activity, API fit, and dependency footprint. Only write custom code when no suitable crate exists, when the crate would be overkill for the need, or when it would introduce a heavy/unnecessary dependency tree.

### Single Responsibility & File Size

- **Files over 500 lines**: Extract reusable logic into dedicated modules in `src/utils/` or `src/services/`.
- **Handlers should delegate**: API handlers in `src/api/` must stay thin. Business logic, network utilities, and data transformations belong in separate modules.
- **One concern per module**: the P2P API lives in `src/api/peer/`, one file per concern (split in July 2026 from a single 11k-line `peer.rs`). Add new logic to the matching concern file, or a focused utility (e.g., `utils/peer_discovery.rs`); never regrow a monolith.
- **FFI API**: same one-file-per-concern layout in `src/api/frb/`, but the files are `include!`d by `api/frb.rs` instead of being submodules (the bindings codegen namespaces items by defining module; see the FFI module layout note in `architecture.md`). Shared imports stay in `frb.rs`; format the included files with `rustfmt src/api/frb/*.rs` (cargo fmt skips them).

### Naming

- Structs: `PascalCase` (e.g., `BookService`, `InventaireResponse`)
- Functions: `snake_case` (e.g., `fetch_metadata`, `get_entity_image_url`)
- Constants: `SCREAMING_SNAKE_CASE` (e.g., `USER_AGENT`, `BATCH_SIZE`)
- Modules: `snake_case` (e.g., `inventaire_client`, `book_service`)

### Imports

```rust
// Group imports: std, external crates, local modules
use std::collections::HashMap;

use axum::{extract::State, Json};
use sea_orm::DatabaseConnection;
use serde::{Deserialize, Serialize};

use crate::models::book;
use crate::services::book_service;
```

### Documentation

```rust
/// Fetch book metadata from Inventaire.io by ISBN.
///
/// Returns enriched metadata including authors, cover, and publication year.
/// Falls back to work-level data if edition-specific data is incomplete.
pub async fn fetch_inventaire_metadata(isbn: &str) -> Result<Metadata, String> {
```

---

## Security Checklist

> **For E2EE / crypto code: READ `bibliogenius-adr/SECURITY_GUIDELINES.md` FIRST.**
> It contains the binding security audit (14 findings) and the corrected crypto pipeline.
> Non-compliance with that file is a blocking issue.

- [ ] JWT tokens validated via middleware (currently per-endpoint)
- [ ] SSRF protection: `validate_url()` blocks localhost/loopback
- [ ] Input validation on all user-provided data
- [ ] SQL injection: Use SeaORM parameterized queries (never raw SQL with user input)
- [ ] Secrets: Never log tokens, passwords, or API keys
- [ ] Crypto secrets: `Zeroize` + `SecretBox` wrappers (see SECURITY_GUIDELINES.md A1)
- [ ] No secrets in logs, even in debug builds (see SECURITY_GUIDELINES.md A2)
- [ ] Crate audit: `cargo audit` clean before release (see SECURITY_GUIDELINES.md A4)
- [ ] Relay: read_token NEVER sent to hub or included in outbound payloads (S2)
- [ ] Relay: credential refresh via hub MUST verify x25519 key match before trusting (S3)
- [ ] Relay: connection_request payloads MUST include relay credentials for bidirectional comms
- [ ] Catalog: cover_url pushed to hub MUST be HTTP/HTTPS, never local file paths (S5)

---

## Known Technical Debt

> These patterns exist in the codebase but should be refactored:

1. **Direct DB in API handlers**: ~20 API modules bypass service layer
2. **HTTP client per-request**: Some integrations create new clients each call
3. **Inconsistent error responses**: Mix of string tuples and JSON objects
4. **Manual migrations**: `db.rs` has 800+ lines of raw SQL migrations
5. **Limited test coverage**: ~7 tests for 9,600+ lines of code

---

## Clean Architecture Migration

> **Status**: In Progress | **Strategy**: Strangler Fig Pattern

### Target Structure

```
src/
|-- domain/                    # Pure business logic (NO framework deps)
|   |-- mod.rs
|   |-- errors.rs              # DomainError enum
|   +-- repositories.rs        # Trait definitions only
|
|-- infrastructure/            # Framework implementations
|   |-- mod.rs
|   +-- repositories/
|       |-- mod.rs
|       |-- book_repository.rs      # impl BookRepository for SeaOrm
|       |-- contact_repository.rs
|       +-- ...
|
|-- api/                       # HTTP layer (thin handlers)
|-- models/                    # DTOs (unchanged - API contract)
|-- services/                  # Orchestration layer
+-- modules/                   # External integrations
```

### Migration Phases

| Phase | Description | Risk | Flutter Impact |
|-------|-------------|------|----------------|
| 1 | Create `domain/` traits | None | None |
| 2 | Create `infrastructure/` implementations | None | None |
| 3 | Migrate handlers one by one | Low | None if JSON unchanged |
| 4 | Remove dead code | None | None |

### API Stability Rules (CRITICAL)

These elements form the contract with Flutter and MUST remain unchanged:

**HTTP Routes** (defined in `api/mod.rs`):
- All paths: `/api/books`, `/api/copies`, `/api/contacts`, etc.
- All HTTP methods: GET, POST, PUT, DELETE, PATCH
- All query parameters: `status`, `title`, `author`, `tag`, `q`, `sort`, `page`, `limit`

**JSON Response Structures**:
```rust
// Book - field names and types are CONTRACT
{
  "id": i32,
  "title": String,
  "isbn": Option<String>,
  "summary": Option<String>,           // NOT "description"
  "publisher": Option<String>,
  "publication_year": Option<i32>,
  "cover_url": Option<String>,
  "reading_status": Option<String>,
  "shelf_position": Option<i32>,
  "user_rating": Option<i32>,
  "subjects": Option<Vec<String>>,     // Array, not JSON string
  "digital_formats": Option<Vec<String>>,
  "owned": bool,
  "price": Option<f64>,
  // ... other fields
}
```

**Error Response Format**:
```rust
// MUST always use this structure
{"error": "Human readable message"}

// Status codes: 200, 201, 400, 401, 404, 500
```

**FFI Contract** (`api/frb.rs` entry point + one file per concern in `src/api/frb/`, textually included via `include!`; see the FFI module layout note in `architecture.md`):
- All `Frb*` structs: `FrbBook`, `FrbTag`, `FrbContact`, etc.
- All `pub async fn` signatures
- Conversion traits: `From<Model> for FrbBook`, etc.

### Files: DO NOT MODIFY (Contract)

```
src/api/frb.rs           # FFI contract with Flutter (include! entry point)
src/api/frb/*.rs         # FFI contract, one file per concern (included by frb.rs)
src/api/mod.rs           # Route definitions (paths only)
src/models/book.rs       # Book DTO struct (field names/types)
src/models/copy.rs       # Copy DTO struct
src/models/contact.rs    # Contact DTO struct
src/models/loan.rs       # Loan DTO struct
```

### Files: SAFE TO REFACTOR (Implementation)

```
src/api/books.rs         # Handler logic -> delegate to repository
src/api/collections.rs   # Handler logic -> delegate to repository
src/api/contact.rs       # Handler logic -> delegate to repository
src/api/copy.rs          # Handler logic -> delegate to repository
src/services/*           # Can restructure freely
src/db.rs                # Internal, no API impact
```

### Files: REFACTOR WITH CAUTION (Complex)

```
src/api/peer/            # ~11k LOC over one file per concern, P2P critical - migrate last
src/api/integrations.rs  # 1,227 LOC, external APIs - test thoroughly
```

### Repository Trait Template

```rust
// domain/repositories.rs
use async_trait::async_trait;

#[async_trait]
pub trait BookRepository: Send + Sync {
    async fn find_all(&self, filter: BookFilter) -> Result<Vec<Book>, DomainError>;
    async fn find_by_id(&self, id: i32) -> Result<Option<Book>, DomainError>;
    async fn create(&self, book: Book) -> Result<Book, DomainError>;
    async fn update(&self, id: i32, book: Book) -> Result<Book, DomainError>;
    async fn delete(&self, id: i32) -> Result<(), DomainError>;
}

#[derive(Default)]
pub struct BookFilter {
    pub status: Option<String>,
    pub title: Option<String>,
    pub author: Option<String>,
    pub tag: Option<String>,
    pub query: Option<String>,
    pub sort: Option<String>,
    pub page: Option<u64>,
    pub limit: Option<u64>,
}
```

### Handler Migration Template

```rust
// BEFORE: Direct SeaORM in handler
pub async fn get_book(
    State(db): State<DatabaseConnection>,
    Path(id): Path<i32>,
) -> Result<Json<Book>, (StatusCode, Json<Value>)> {
    let model = BookEntity::find_by_id(id).one(&db).await
        .map_err(|e| (StatusCode::INTERNAL_SERVER_ERROR, Json(json!({"error": e.to_string()}))))?;
    // ... 50 lines of logic
}

// AFTER: Delegates to repository
pub async fn get_book(
    State(state): State<AppState>,
    Path(id): Path<i32>,
) -> Result<Json<Book>, (StatusCode, Json<Value>)> {
    state.book_repo
        .find_by_id(id)
        .await
        .map_err(map_domain_error)?
        .map(Json)
        .ok_or((StatusCode::NOT_FOUND, Json(json!({"error": "Book not found"}))))
}
```

### Regression Testing Protocol

Before migrating each handler:

```bash
# 1. Capture current behavior
curl -s http://localhost:3000/api/books | jq . > before.json
curl -s http://localhost:3000/api/books/1 | jq . >> before.json

# 2. Migrate handler

# 3. Compare output
curl -s http://localhost:3000/api/books | jq . > after.json
curl -s http://localhost:3000/api/books/1 | jq . >> after.json
diff before.json after.json  # Must be empty
```

### Checklist Per Handler Migration

- [ ] JSON response structure unchanged (field names, types, nesting)
- [ ] HTTP status codes unchanged (200, 404, 500)
- [ ] Query parameters work identically
- [ ] Error format unchanged: `{"error": "..."}`
- [ ] FFI calls return same data (if applicable)
- [ ] Flutter app tested manually for affected screens
