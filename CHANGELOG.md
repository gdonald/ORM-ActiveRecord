# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project aims
to follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.9.5] - 2026-12-07

### Added

- `DISABLE_SQL_LOG` turns SQL logging off. Shells accept the underscore name,
  so `DISABLE_SQL_LOG=1 behave` works in bash and zsh. `DISABLE-SQL-LOG` is
  still read.
- `Log.set-sql-log(Bool)`, `Log.configure(:sql-log)`, and a `sql-log` key in a
  connection's `logging` config turn SQL logging on or off.
- An association with no `class:` or `class-name:` finds its class from its
  name. `belongs-to` and `has-one` camel-case the name (`line-item` uses
  `LineItem`). `has-many` and `has-and-belongs-to-many` singularize it first
  (`people` uses `Person`). A dash separates words, and an underscore is part
  of a word. The owner's package is searched before `GLOBAL`. The class is
  resolved once per model class, when its first instance is built. Using an
  association whose class is not loaded dies, naming the association and the
  classes it tried.
- A dependency on `Text::Inflector`, which supplies table names, foreign keys,
  and inferred association classes. `Text::Inflector.inflections: { ... }` adds
  an app's own `irregular`, `uncountable`, `plural`, `singular`, and `acronym`
  rules. The rules freeze at the first lookup, and adding a rule after that
  dies.
- Reflection reports the class of a `through` association declared without
  `class-name:`.
- `active-record generate model` adds the model to `provides` in the project's
  `META6.json`, when there is one, and prints `  provide <Class>`.
- A dependency on `JSON::Fast`, which writes `META6.json` with sorted keys.
- A `check` column option in `create-table` and `add-column`
  (`fname => { :string, check => "fname <> ''" }`) emits an inline `CHECK`
  constraint on PostgreSQL, MySQL, and SQLite. It gives SQLite a way to declare
  a CHECK, since SQLite cannot `add-check-constraint`.
- `db:schema:dump` writes a CHECK constraint that names one column back as a
  `check` option on that column. Adapters report these through
  `get-column-checks`.
- `Notifications.instrument` publishes `<event>.start` with the payload
  before the block runs, so a `sql.active_record.start` subscriber sees a
  statement before it executes.

### Changed

- SQL logging is off by default in the `test` environment and under a behave
  worker (`BEHAVE_WORKER_COUNT` set), so SQL lines no longer reach behave's
  `--parallel` event channel. `sql-log` turns it back on.
- Table names come from the inflector. `Category` maps to `categories` instead
  of `categorys`, `Person` to `people` instead of `persons`, and `LeadStatus`
  to `lead_statuses` instead of `lead_statuss`. A model whose table uses the
  old name needs `method table-name`.
- The foreign key a model owns rows through is its snake-cased class name plus
  `_id`. `LineItem` uses `line_item_id` instead of `lineitem_id`.
- A dashed `belongs-to` name stores its foreign key in an underscored column:
  `belongs-to: :line-item` uses `line_item_id`, not `line-item_id`.
- `active-record generate model` writes `self.belongs-to: :author;` with no
  `class-name:`, and turns an underscored reference field into a dashed
  association (`blog_post:references` becomes `belongs-to: :blog-post`).
- A `belongs-to` joined with `joins` uses its `foreign-key:` option.
- A `through` association reads and writes the join model's table, so a dashed
  join association such as `through => :cart-tags` uses `cart_tags`. A
  `has-one` through no longer guesses the table by appending `s`.
- A required `belongs-to` whose foreign key differs from its name (a dashed
  name or a `foreign-key:` option) reports `must exist` when the key is empty.
- `where({ assoc => $record })` uses the `belongs-to`'s foreign key column.
- A new record starts a NOT NULL column with no database default undefined
  instead of at `0`, `''`, or `False`. `save` returns `False` and adds a
  `blank` error to each such column left undefined, with or without
  validation, and sends no statement. `save-bang` raises `X::RecordInvalid`.
  Clearing such a column on a saved record is refused the same way.
- Calling a method a model does not define raises `X::Method::NotFound`,
  naming the method and the model, on the model class and on an instance.
  The class form died with a type object error, and the instance form printed
  `Unknown attribute or method` and died with `Died`.
- While a transactional test is open, `DB.current` returns the shared
  connection the test's transaction is on, even with a request's connection
  registry bound. A request a spec sends inside `with-rollback` now sees the
  rows the spec created, and the rows the request writes are rolled back with
  the rest. The request read and wrote on a pooled connection outside the
  transaction.
- A generated migration gets a version one second after the highest version in
  `db/migrate` when that version is at or past the current time. Migrations
  generated within one second shared a version.
- `migrate` runs every file whose version is not recorded in the `migrations`
  table. It ran only files with a version above the last one applied, so a file
  that shared a version or sorted below an applied one was skipped. Two files
  with one version throw `X::DuplicateMigrationVersion`, naming the version and
  both paths.
- `has-secure-password` hashes with OpenSSL's `PKCS5_PBKDF2_HMAC` instead of
  a PBKDF2 loop written in Raku. Digests keep the `pbkdf2-sha256$...` format,
  so stored passwords still verify.
- In the test environment, `has-secure-password` and `password-digest` default
  to one iteration. Other environments keep 100,000. An `:iterations` option
  overrides both.
- Generated models, migrations, and validators start with the first `use`
  statement instead of a blank line.

### Removed

- `Model.belongs-to-names`. `Model.belongs-to-foreign-keys` maps each
  `belongs-to` name to its foreign key column.

### Fixed

- Reading a foreign key that was set and then cleared to NULL no longer warns
  `Use of uninitialized value ... in numeric context`. The read still returns
  an undefined value.
- `numericality` with a `gt`, `gte`, `lt`, or `lte` threshold of `0` now
  validates. A threshold of `0` was skipped, so `numericality => { gte => 0 }`
  accepted `-5`.
- `numericality` compares the value as a number instead of truncating it to an
  integer, so `gte => 0` rejects `-0.5` on a decimal column.
- `uniqueness`, with or without a `scope`, now checks an update to a saved
  record. The check was skipped for any record with an id, so an update could
  set a value another row already had. The record's own row is left out of the
  lookup.
- A new record starts a nullable column undefined instead of at `0` or `''`,
  so an `INSERT` leaves the column out and the row stores NULL. An optional
  foreign key with a `references` constraint no longer fails to insert as `0`.
  Reading a nullable attribute before assigning it now returns an undefined
  value.
- A new record starts a column with a literal database default at that
  default instead of at `0` or `''`, so `DEFAULT 3` is no longer overwritten
  with `0` on insert. A column whose default is an expression, such as
  `CURRENT_TIMESTAMP`, starts undefined and the database fills it.
- `==` between two records compares an undefined attribute without warning
  `Use of uninitialized value`, and no longer dies on an undefined date or
  time attribute.
- `coerce-bool` reads the strings `'0'` and `'1'` as `False` and `True`. Its
  lookup sets held `IntStr` values that never matched a plain string, so
  `'0'` fell through to `'0'.so` and read as `True`.
- Reading an unset `*_id` attribute that has no `belongs-to` of that name
  returns the attribute instead of dying with `Unknown attribute or method`.
  An unset polymorphic `*_id` returns its stored value instead of `0`.
- Inside `after-create`, `after-update`, and `after-save` callbacks,
  `saved-change-to`, `is-saved-change-to`, `attribute-before-last-save`, and
  `previous-changes` describe the save that ran the callback. They described
  the save before it.
- `DB.connection-names` lists only the keys of an environment whose value is an
  object with an `adapter` key, plus `primary`. Other keys in the entry, such
  as MVC::Keayl's `log-level` or a hash like `"mail": { "host": "localhost" }`,
  no longer become connections, so `active-record db:migrate` no longer dies on
  them.

## [0.9.4] - 2026-09-03

### Added

- `order` on a `has-many`, taking a column string or a list of them. Ordering
  an association previously needed a `scope` block, and a scoped association is
  neither kept between reads nor countable without fetching its rows. An
  `order:` association keeps both.
- `stream-stmt($stmt, &block, :$hash)` hands each row to a block as the driver
  produces it, for result sets larger than memory. The connection stays locked
  and the statement open for the life of the iteration, so the block must not
  run another statement on the same connection.
- `encrypted-attrs` lists every encrypted column, alongside the existing
  `encrypted-deterministic-attrs`.

### Changed

- A `has-many` collection loads its rows on first read rather than when the
  accessor is called. `count` is a `SELECT COUNT(*)`, `is-empty` and `is-any`
  are `LIMIT 1`, and `find` and `exists` are keyed lookups, so none of them
  fetch the collection. A through, disable-joins, or scoped association has no
  single relation behind it and still fetches.
- A `has-many`, `has-one`, or `belongs-to` read through its accessor is kept on
  the record, so a second read costs no query. Reading again after another
  handle has written needs `reload`. An empty result, an association with a
  `scope`, and a `has-and-belongs-to-many` are never kept.
- `clear`, `delete`, and `replace` on a collection unlink the whole set in one
  statement rather than one per record. `clear` on an association that has not
  been read issues a single owner-keyed statement and does not fetch the rows,
  so records held elsewhere in memory do not have their foreign key zeroed.
  A `dependent: :destroy` association still runs per record, since each fires
  its own callbacks and cascade.
- `UPDATE` writes only the columns whose value changed, and a save with nothing
  changed issues no statement. Columns whose stored form is derived from the
  attribute (serialized, `store`, and encrypted columns) are always written.
- Preloading a `has-and-belongs-to-many` association reads the join rows for
  every owner in one statement and the records they name in a second, rather
  than one query per owner.
- `pluck` and `ids` return a reified `List`. They returned a `Seq`, which gave a
  different answer when read a second time.
- `verify-idle-after` defaults to 5 seconds rather than 0, so a connection used
  within that window is checked out without a `SELECT 1` probe. Set it to `0`
  to probe on every checkout. A dropped connection is still recovered for
  reads by the statement layer, which does not replay writes.
- A checkout that has to build a connection claims its pool slot under the lock
  and connects outside it, and a checkout that finds the pool exhausted waits
  to be handed the next connection returned rather than polling.
- Generated SQL emits its columns in a fixed order, so the prepared-statement
  and query caches no longer hold several entries for one query shape.
- A statement carrying a query-log comment is prepared and released rather than
  cached, since the comment varies per request.
- `wrap-collection` takes a loader closure rather than a list of records.
- A scope is registered through `Scopes.register`, which keeps one entry per
  owning class and name and indexes by name. Pushing onto `Scopes.scopes`
  directly no longer registers a scope.

### Fixed

- A validation whose `if` condition is false no longer runs. `acceptance`
  recorded a "must be accepted" error and `confirmation` recorded a
  "must be confirmed" error when their condition was false.
- Reading `pluck` or `ids` a second time returned a different result.
- Subscripting attributes with `«$key»` split the key on whitespace, so a key
  containing a space read the wrong attribute.

### Performance

- Loading rows is roughly 2x faster and a workload of mixed reads and writes
  4.3 to 4.7x faster, measured on PostgreSQL, MySQL, and SQLite.
- Column type classification is decided once per type rather than by up to four
  regex matches on every value read and written.
- Column metadata, attribute defaults, association foreign keys, table names,
  and declared validator options are each derived once instead of per row.

## [0.9.3] - 2026-08-08

### Fixed

- A model over a table with a numeric column (`decimal`, `float`, `money`, and
  the `NUMERIC` / `REAL` types SQLite reports for them) now initializes its
  attributes instead of dying on an unrecognized field type.

## [0.9.2] - 2026-07-21

### Added

- `select(*@cols)` narrows the `SELECT` list to the named columns. A model
  loaded through a narrowed relation carries attrs only for the columns it
  fetched, and saving it writes only those columns. Entries that are not
  columns of the model's table (expressions such as `COUNT(*) OVER ()`) don't
  narrow the load and pair with `pluck` and `distinct`.
- Per-connection cache of column metadata, so repeated introspection of the
  same table reuses the first lookup instead of re-querying the database.

### Changed

- Execution is serialized per connection, so statements and transactions issued
  concurrently against one connection no longer interleave.
- An update writes every attribute it was given, and only those. A blank string
  assigned to a non-text column already became the typed null on create; it now
  clears the column on update as well. Blanking a NOT NULL column raises rather
  than discarding the caller's edit.

### Fixed

- Dropped connections are detected and handled during execution instead of
  surfacing as raw driver errors.
- `save` clears a column whose attribute is set to an undefined value. The
  update builder passed over undefined attributes, so assigning `Nil` left the
  previous value in the row.
- Assigning `Nil` to a `belongs-to` association clears its foreign key (and a
  polymorphic association's type column) instead of writing the association name
  as a column.

## [0.9.1] - 2026-07-11

### Added

- Connection registry that names and stores adapters, with `DB.current` as the
  single resolver used across models, inheritance, and relations.
- Scope traits (`is scope`) for declaring named scopes with cleaner syntax.
- Foreign keys in schema dumps for PostgreSQL and MySQL.

### Changed

- Renamed the `ar` command-line tool to `active-record`.
- Fold wide integer types to a common form during schema introspection.

### Fixed

- Eager loading through `:through` associations.
- Foreign keys in migration dumps.
- Snake-case conversion of table names.
- `build-save` teardown.

## [0.9.0] - 2026-06-24

### Added

#### Async queries

- Run relations and aggregations on worker threads, returning a `Promise`:
  `load-async`, `count-async`, `sum-async`, `average-async`, `minimum-async`,
  `maximum-async`, `calculate-async`, `pluck-async`, `pick-async`, `ids-async`,
  and `find-by-sql-async`.

#### Query predicates

- `LIKE` matching in `where` with automatic wildcard escaping:
  `LikePredicate.contains`, `.starts-with`, and `.ends-with`.
- Database-agnostic JSON / JSONB querying: `JsonPredicate.extract(...).eq` /
  `.ne`, `JsonPredicate.contains`, and `JsonPredicate.has-key`.

#### Bulk writes

- Set-level relation operations: `update-all`, `delete-all`, `destroy-all`,
  `update-counters`, and `touch-all`.
- Class-level shortcuts: `Model.update-all`, `delete-all`, `destroy-all`,
  `destroy-by`, `delete-by`, and `update-counters`.
- Single-statement insert and upsert: `insert` / `insert-bang`,
  `insert-all` / `insert-all-bang`, and `upsert` / `upsert-all` with
  `unique-by` and `update-cols`.

#### Models

- Record copying: `dup` (a new record without an id) and `clone` (preserves id
  and the readonly flag).
- Scoped save and callback suppression: `Model.suppress` and
  `Model.is-suppressed`.
- Per-class strict loading: `Model.strict-loading-by-default` and
  `Model.is-strict-loading-by-default`.

#### Connection and concurrency

- Named advisory locks on PostgreSQL and MySQL (no-op on SQLite):
  `with-advisory-lock`, `get-advisory-lock`, `release-advisory-lock`, and
  `supports-advisory-locks`.
- Request-scoped role and shard switching: `Model.connected-to`,
  `connected-to-many`, `active-role`, `active-shard`, `active-connection`, and
  a `DatabaseSelector` that picks a role based on recent writes.

#### Parallel testing

- Per-worker database support: `worker-index`, `worker-count`,
  `per-worker-dbs-active`, and `apply-worker-suffix`.
- Schema helpers to manage worker databases: `create-test-databases`,
  `migrate-test-databases`, `drop-test-databases`, `reset-test-databases`, and
  `check-test-databases`.

## [0.1.0] - 2026-06-17

Initial release. The feature set below is what ships in 0.1.0.

### Adapters and connection

- PostgreSQL, MySQL, and SQLite adapters behind one interface.
- Connection configuration from `config/application.json` per environment, with
  `DATABASE_URL` override; named connections, pooling, and statement options.

### Models and persistence

- `create` / `save` / `update` / `destroy` and their `-bang` variants.
- Dirty tracking, state predicates (`is-persisted`, `is-new-record`), `reload`,
  `touch`, `increment` / `decrement`, `update-columns`, `update-all`.
- Attribute types, typed virtual attributes, custom types, and serialized
  columns (`serialize` / `store` with JSON and YAML coders).

### Querying

- Lazy relations: `where` / `not`, `order`, `limit`, `offset`, `select`,
  `distinct`, `group` / `having`, `joins`, `or`, CTEs, and raw SQL.
- Finders (`find`, `find-by`, `find-by-bang`, `first`, `last`, `exists`),
  aggregations (`count`, `sum`, `average`, `minimum`, `maximum`, `pluck`,
  `calculate`), and batching.

### Associations

- `belongs-to`, `has-many`, `has-one`, and `has-and-belongs-to-many`.
- `:through` associations, polymorphic associations, composite primary keys,
  counter caches, touch propagation, and dependent strategies.
- Eager loading with `preload`, `includes`, `eager-load`, and `references`,
  including nested loads.

### Validations and errors

- Presence, length, numericality, comparison, format, inclusion / exclusion,
  acceptance, confirmation, uniqueness, and `validates-associated`.
- `validates-with` and `validates-each` for custom rules; conditional and
  context-scoped validation; strict mode.
- An `errors` collection mirroring ActiveModel, with locale-driven messages and
  interpolation tokens.

### Higher-level features

- Single-table inheritance, enums, the Attributes API, normalization,
  encryption, secure tokens and passwords, nested attributes, soft deletes
  (`discard` / `undiscard`).

### Transactions

- Block-form transactions on `DB.shared` and on models, nested savepoints
  (`:requires-new`), isolation levels, `X::Rollback`, and after-commit /
  after-rollback callbacks.

### Migrations and schema

- A migration DSL (`create-table`, `add-column`, indexes, constraints,
  references, timestamps), reversible migrations, and schema introspection.

### Tooling (`active-record`)

- Migrations: `migrate`, `rollback`, `up` / `down`, and `db:*` tasks
  (`db:create`, `db:drop`, `db:reset`, `db:setup`, `db:seed`, `db:prepare`,
  `db:version`, `db:migrate:status`, `db:migrate:redo`,
  `db:abort_if_pending_migrations`, `db:test:prepare`).
- Schema dump / load: `db:schema:dump`, `db:schema:load`,
  `db:structure:dump`, `db:schema:cache:dump`.
- Generators: `generate model` / `migration` / `scope` / `validator`, and
  `destroy`.
- Runtime: `console`, `runner`, `dbconsole`, `notes`, `stats`.

### Logging and instrumentation

- Structured SQL logging (level, formatter, sink), timing and bound values,
  colorized output, and query-log tags.
- A pub/sub instrumentation layer for SQL, instantiation, and transaction
  events.

### Test helpers

- A transactional test wrapper, a YAML fixture loader (with interpolation and
  label-based deterministic ids and cross-file references), and a database
  cleaner with deletion / truncation / transaction strategies.

[Unreleased]: https://github.com/gdonald/ORM-ActiveRecord/compare/v0.9.1...HEAD
[0.9.1]: https://github.com/gdonald/ORM-ActiveRecord/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/gdonald/ORM-ActiveRecord/compare/v0.1.0...v0.9.0
[0.1.0]: https://github.com/gdonald/ORM-ActiveRecord/releases/tag/v0.1.0
