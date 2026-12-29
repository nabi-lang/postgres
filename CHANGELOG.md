# Changelog

All notable changes to this package. Versions follow semver, independent of the Nabi toolchain.

## 0.1.0 (2026-12-30)

First release.

- Protocol 3 in pure Nabi, over TLS 1.3 with the certificate checked, or
  plaintext when asked for. SCRAM-SHA-256, with channel binding.
- `Connection`: `execute`, `execute_batch`, `query`, `query_row`,
  `query_opt`, `query_value`, `query_as`, `prepare`, and `stream` for
  large results; every statement prepared once and kept
  (`Config.statement_cache`).
- `Value`, `Param`, `ToSql` / `FromSql` for integers, floats, `bool`,
  `str`, `List<u8>`, `Numeric`, dates and times, `Interval`, `Uuid`,
  `json::Value`, arrays and `T | none`; `#[derive(Sql)]` reads rows into
  structs.
- `Transaction` (`begin`, `savepoint`) rolls back unless committed.
- `Pool` with limits, timeouts and a clean connection for each user.
- `copy_in`, `copy_out`; `listen`, `notify`, `notification`;
  `cancel_token`, `query_timeout`, `connect_timeout`.
- `PostgresError` with SQLSTATE, `ErrorKind`, constraint, and the
  `line:col` of the failing token.
- Needs Nabi 0.2.17 or later.
- TLS needs PostgreSQL 18 or later: older servers share no key exchange
  with Nabi's TLS.
