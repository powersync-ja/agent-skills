---
name: managed-tables
description: PowerSync Managed Tables (beta). Store a client-side table in SQLite columns instead of a JSON-backed view with the direct flag, for faster queries that read many rows. Covers SDK support, limitations, and on-device migrations
metadata:
  tags: managed-tables, managed-views, direct, performance, slow-queries, sqlite, powersync, javascript, dart, kotlin, swift, rust
---

# Managed Tables

> **Load this when** queries on a client-side table are measurably slow because they read many rows (filter, sort, aggregate, long lists), or when the user asks about the `direct` flag or about managed views vs. managed tables. For foreign keys, custom triggers, expression indexes, or a library that owns the schema, load `references/raw-tables.md` instead.

By default, each table in the client-side schema is a **managed view**. PowerSync stores synced rows as JSON in an internal table and creates a SQLite view that extracts the columns. Queries on the view decode the JSON of every row they read.

A **managed table** stores rows in a SQLite table with one column per schema column. You query and write to it with the same SQL as a managed view. PowerSync still creates and migrates the table and records local writes in the upload queue. Queries read values directly instead of decoding JSON, so they run faster. See [Managed Views vs. Managed Tables](https://docs.powersync.com/client-sdks/advanced/performance-optimization.md#managed-views-vs-managed-tables) for the full reference.

**Status:** Beta. See [feature status](https://docs.powersync.com/resources/feature-status.md).

## Table of Contents
- [SDK Availability](#sdk-availability)
- [Choosing a Table Type](#choosing-a-table-type)
- [Expected Gain](#expected-gain)
- [Enabling Managed Tables](#enabling-managed-tables)
- [Limitations](#limitations)
- [Migrations](#migrations)

## SDK Availability

| SDK | Min Version | Package |
|-----|-------------|--------|
| JavaScript (Web) | 2.6.0 | `@powersync/web` |
| JavaScript (React Native) | 2.4.0 | `@powersync/react-native` |
| JavaScript (Node) | 1.3.0 | `@powersync/node` |
| JavaScript (Capacitor) | 0.10.0 | `@powersync/capacitor` |
| Dart / Flutter | 2.6.0 | `package:powersync` |
| Kotlin | 1.16.0 | `com.powersync:core` |
| Swift | 1.17.0 | `PowerSync` |
| Rust | 0.2.0 | `powersync` |
| .NET | Not supported yet | `PowerSync.Common` |

Do not suggest managed tables for a .NET project. Keep the table as a managed view, add indexes on the filtered columns, or use raw tables (`references/raw-tables.md`), which .NET supports.

## Choosing a Table Type

Start with managed views. Change a table's type only when it hits a limit: its queries are too slow, or it needs SQLite features that the client-side schema cannot define. Choose the type per table, so one schema can mix all three.

| | Managed views (default) | Managed tables | Raw tables |
|-|-|-|-|
| Created and migrated by | PowerSync | PowerSync | You |
| Queries read | JSON, through a view | SQLite columns | SQLite columns |
| Schema changes | Near-instant | Dropping columns or switching between managed views and managed tables takes longer as the table grows | Migrations you write |

- If the table's queries are fast enough, keep it a managed view.
- If faster queries are the only reason to change, use a managed table.
- If the project needs foreign keys, custom triggers, expression indexes, generated columns, or a library that owns the schema (for example Room), use raw tables. Load `references/raw-tables.md`.

## Expected Gain

The gain depends on how many rows a query reads:

- **Most gain:** queries that filter, sort, or aggregate across many rows, such as `SELECT sum(hours) FROM time_entries`.
- **Some gain:** queries that return many rows, such as `SELECT * FROM tasks` on a large table.
- **Little gain:** queries that look up a few rows by `id` or through an index.

In PowerSync's simulated benchmarks on a table with 1 million rows, `SELECT *` was about 2x faster on a managed table, and filtering, sorting, or aggregating on a column without an index was about 6x faster. Results depend on the app's data and queries, so measure before and after. The database file can also be slightly smaller, because rows do not repeat the JSON column names.

Keep indexes on join keys and on columns that are often filtered, whichever table type is used.

## Enabling Managed Tables

Set the `direct` flag on the table definition. The name refers to queries reading the table directly, with no view in between.

**JavaScript:**
```ts
const schema = new Schema({
  users: new Table({ name: column.text }, { direct: true })
});
```

**Dart:**
```dart
const schema = Schema([
  Table.direct('users', [Column.text('name')])
]);
```

**Kotlin:**
```kotlin
val schema = Schema(
  Table("users", listOf(Column.text("name")), direct = true)
)
```

**Swift:**
```swift
let schema = Schema(
  Table(name: "users", columns: [.text("name")], direct: true)
)
```

**Rust:**
```rust
let mut schema = Schema::default();
schema
  .tables
  .push(Table::create("users", vec![Column::text("name")], |tbl| {
    tbl.direct = true
  }));
```

## Limitations

Check these before switching a table:

- **Column types:** Managed views convert each value to the column type in the schema. Managed tables store each value with the type it was synced or written with. A value synced as text into an `integer` column stays text, so filters and sorting on that column can return different results than on a managed view.
- **View names:** Managed tables are not views, so the `viewName` option cannot be set. If a table uses `viewName` to move data from a local-only table to a synced table, keep it a managed view.
- **High Performance Diffs:** In the JavaScript SDKs, High Performance Diffs do not support managed tables yet. Keep tables that are watched with High Performance Diffs as managed views.

## Migrations

PowerSync migrates managed tables, so no migration code is needed. Migrations run when the app opens the database with the new schema, before the database is ready for queries.

There is no API to report whether a managed-table migration is running or how far it has progressed, and no API to defer it. Account for the migration time in the app's database initialization flow, and test changes that rewrite rows before release, especially on large tables.

- **Switching to or from a managed table:** Change the `direct` flag. PowerSync copies the rows into the new format on the device without downloading them again. The copy takes longer as the table grows. In PowerSync's tests, a table with 1 million rows took a few seconds.
- **Adding a column:** PowerSync runs `ALTER TABLE ADD COLUMN`. SQLite does not rewrite existing rows, so this takes roughly constant time regardless of table size.
- **Dropping a column:** PowerSync runs `ALTER TABLE DROP COLUMN`, which rewrites every row. On tables with many millions of rows, avoid dropping columns unless the startup delay has been tested on representative devices and data. As a workaround, keep the unused column in the client-side schema. This avoids the rewrite at the cost of keeping the column's storage.
- **New columns are empty until the next sync:** If an app update adds a column that is already synced, a managed view shows its values right away, even offline. A managed table shows `NULL` in that column until the next completed sync, so offline devices see `NULL` until they reconnect. PowerSync then fills the column from synced data already on the device, without downloading it again.
