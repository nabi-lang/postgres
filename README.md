<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# postgres

[![CI](https://github.com/nabi-lang/postgres/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/postgres/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/postgres?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/postgres) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

A PostgreSQL client for Nabi, written in Nabi down to the wire protocol:
nothing to install, no `libpq`. A `Connection` runs SQL with its
parameters bound, never spliced into the text; rows read as typed values,
or as your structs with `#[derive(Sql)]`; a `Transaction` rolls back
unless it is committed; a `Pool` shares connections between the tasks of
a service. Prepared statements, COPY, LISTEN/NOTIFY, cancellation and
timeouts are there too.

The API is that of the [`sqlite`](https://packages.nabi-lang.org/packages/sqlite)
package, awaited.

> [!WARNING]
> TLS and SCRAM run on Nabi's own cryptography, which is experimental and
> has not been audited. Do not rely on it yet for data that matters over a
> network you do not trust.

## Add it

```sh
nabi add postgres
```

Needs Nabi 0.2.17 or later, and a server that stores its passwords with
`scram-sha-256`, the default since PostgreSQL 14. It is tested with
PostgreSQL 14 and 18.

> [!IMPORTANT]
> TLS needs PostgreSQL 18 or later for now. Older servers exchange keys on
> NIST curves such as P-256 only, and Nabi's TLS on X25519 only, so they
> have none in common, and no setting of the server changes that. Without
> TLS (`sslmode=disable`, for a server on the same machine or a network you
> trust) PostgreSQL 14 and later work.

## Usage

```nabi norun
#[derive(postgres::Sql)]
struct Note { id: i64; title: str; body: str | none; }

async fn main() throws {
    let db = try await postgres::Connection::connect("postgres://app@localhost/notes?sslmode=disable");
    try await db.execute_batch("CREATE TABLE notes(id bigint GENERATED ALWAYS AS IDENTITY, title text NOT NULL, body text)");

    let tx = try await db.begin();
    try await db.execute("INSERT INTO notes(title, body) VALUES ($1, $2)", ["groceries", "eggs, flour"]);
    try await db.execute("INSERT INTO notes(title, body) VALUES ($1, $2)", ["ideas", none]);
    try await tx.commit();

    for n in try await db.query_as::<Note>("SELECT * FROM notes WHERE body IS NOT NULL") {
        println(f"{n.id}: {n.title}");               // 1: groceries
    }
    let r = try await db.query_row("SELECT count(*) AS n FROM notes");
    assert(try r.get::<i64>("n") == 2);
}
```

A service takes connections from a pool, which any task may use:

```nabi norun
async fn rename(pool: postgres::Pool, id: i64, title: str) throws -> bool {
    try await pool.execute("UPDATE notes SET title = $1 WHERE id = $2", [title, id]) == 1
}
```

Parameters are a list: literals fit as they are (`[1, 2.5, "a", true,
none, [0u8, 1u8]]`), and so do `Date`, `DateTime`, `SystemTime`, `Uuid`,
`Numeric` and `json::Value`; other integer types go through `as i64`, a
list for `= ANY($1)` through `.to_sql()`. A parameter that cannot be meant
for its place is an error before anything is sent, and a value that does
not fit says what to write instead:

```text
parameter $1 is timestamp, but the statement takes timestamptz there; a `DateTime` has no time zone; pass a `SystemTime`
column `body` (2): expected str, found null; read it as `str | none`
```

| SQL                                                     | reads as                                                              |
| ------------------------------------------------------- | --------------------------------------------------------------------- |
| `smallint`, `integer`, `bigint`, `oid`                  | any integer type it fits                                              |
| `real`, `double precision`                              | `f64`, `f32`                                                          |
| `numeric`                                               | `postgres::Numeric`, or an integer type when it is whole; never `f64` |
| `boolean`                                               | `bool`                                                                |
| `text`, `varchar`, enums, ranges, network addresses, .. | `str`                                                                 |
| `bytea`                                                 | `List<u8>`                                                            |
| `date`, `time`, `timestamp`                             | `std::time::Date`, `Time`, `DateTime`                                 |
| `timestamptz`                                           | `std::time::SystemTime`                                               |
| `interval`                                              | `postgres::Interval`                                                  |
| `uuid`                                                  | `uuid::Uuid`                                                          |
| `json`, `jsonb`                                         | `json::Value`, or `str` for the exact text                            |
| arrays                                                  | `List<T>`, `List<T \| none>`, `List<List<T>>`                         |
| anything that may be NULL                               | `T \| none`                                                           |

## Security

- The connection is encrypted with TLS 1.3 and the server's certificate
  and name are checked, unless the URL says `sslmode=disable`
  (`Tls::Plaintext`). There is no mode that encrypts without checking, and
  none that falls back; `sslmode=require` means `verify-full` here.
  `sslrootcert=ca.pem` trusts an authority of your own.
- Logins use SCRAM-SHA-256, bound to the TLS certificate when the server
  offers that, and the server must prove that it knows the password. MD5
  is refused. The password itself is sent only with
  `allow_password_in_clear`, and only over TLS.
- No call builds SQL from values. `listen` puts its channel's name in
  quotes, since `LISTEN` takes no parameters.
- Error text and `Debug` output hold neither the password, the SQL, the
  parameters nor the server's detail; `PostgresError::sql()` and
  `detail()` give the last two. The server's own message can quote a value
  it could not read.
- Messages, rows and arrays are checked against their stated sizes and
  `Config.max_message` (64 MiB); a server that breaks the protocol gets
  its connection closed.
- `SET` and `LISTEN` on a pooled connection are undone before the next
  use. What a function changes for the session is not seen
  (`set_config(.., false)`, advisory locks): use `SET LOCAL` and
  `pg_advisory_xact_lock`.

## Limits

- One statement at a time on a connection; a call given up half way
  (a cancelled task) costs the connection. `query_timeout` does not: it
  cancels the statement on the server.
- TCP only, no Unix sockets. No Kerberos, client certificates or
  replication.
- An array's lower bounds are not kept.
- It runs on wasm32-wasip2 too.

## Docs

https://docs.nabi-lang.org/packages/postgres/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
