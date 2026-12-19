# Storage

Choose the storage with `database.type` in `config.yml`. A change takes effect after a restart.

| Type | When to use | Setup |
|---|---|---|
| `SQLITE` (default) | One server | None. Data goes to `plugins/BetterAuctions/database.db`. |
| `MYSQL` | Several servers sharing one auction house, or a very busy server | MySQL 8 or newer. Fill in `host`, `port`, `database`, `username` and `password`. |
| `MARIADB` | The same, on a MariaDB server | Same settings as `MYSQL`, through MariaDB's own driver. |
| `POSTGRESQL` | The same, on a PostgreSQL 15+ server | Same settings as `MYSQL`; `port: 3306` (the default) means 5432. |

## Both are equally safe

Bids, Buy Now, cancellations and settlement each run in one database transaction, so money and items move
together or not at all. Two bids on the same auction are never processed at the same time. On SQLite a completed
sale survives a power cut. See [How It Works](How-It-Works.md#how-money-and-items-stay-safe).

There is no flat-file (YAML or JSON) storage. Flat files can't save a bid, its held money and the outbid refund as
one change, which is what keeps money from being lost. SQLite gives the same zero-setup experience with real
transactions.

## Switching type

Switching doesn't move data. The new database starts empty, and nothing is lost in the old one: switch back to see
it again. There is no built-in converter.

## Backups

- **SQLite:** stop the server and copy `database.db` together with `database.db-wal`, if it exists. While the
  server runs, use `sqlite3 database.db ".backup copy.db"` instead of copying the file.
- **MySQL:** use your usual MySQL backups, for example `mysqldump`.

## MySQL and MariaDB notes

- `MYSQL` and `MARIADB` use the same tables. A MariaDB server set up as `MYSQL` (before 1.7.0 that was the only way)
  can switch to `MARIADB` and keeps all its data; only the driver changes.
- `MARIADB` ignores the MySQL-only `properties` (`serverTimezone`, `characterEncoding`, `useUnicode`). `useSSL`
  works on both; with `MARIADB` you can also use `sslMode: verify-full`. Note: MariaDB's driver does not accept
  `sslMode: PREFERRED`.

- MySQL 8 with `useSSL: 'false'` needs `allowPublicKeyRetrieval: 'true'`, which is in the default config. Or turn
  SSL on with `sslMode: REQUIRED`.
- If binary logging is on, `binlog_format` must be `ROW` (the MySQL 8 default) or `MIXED` (the MariaDB default).
  With `STATEMENT`, every write fails.
- Several servers can start at once against the same database.

## PostgreSQL notes

- Set `type: POSTGRESQL` and fill in `host`, `database`, `username` and `password`. Leaving `port: 3306` (the default
  file's value) connects to PostgreSQL's port 5432; any other port is used as written.
- The MySQL options under `properties` (`useSSL`, `allowPublicKeyRetrieval`, `serverTimezone`, ...) are left out.
  If they asked for encryption (`useSSL: 'true'` or `sslMode: REQUIRED`/`VERIFY_CA`/`VERIFY_IDENTITY`), the matching
  `sslmode` is used. Add PostgreSQL options directly, for example `sslmode: verify-full`.
- Database updates on start are all-or-nothing on PostgreSQL, and servers sharing one database take turns applying
  them.
- Backups: use `pg_dump` as usual.
- Searching ignores upper/lower case on every database, but on PostgreSQL accents count: `epee` does not find
  `épée`, which MySQL and MariaDB would match.
