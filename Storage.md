# Storage

Choose the storage with `database.type` in `config.yml`. A change takes effect after a restart.

| Type | When to use | Setup |
|---|---|---|
| `SQLITE` (default) | One server | None. Data goes to `plugins/BetterAuctions/database.db`. |
| `MYSQL` | Several servers sharing one auction house, or a very busy server | MySQL 8 or MariaDB. Fill in `host`, `port`, `database`, `username` and `password`. |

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

## MySQL notes

- MySQL 8 with `useSSL: 'false'` needs `allowPublicKeyRetrieval: 'true'`, which is in the default config. Or turn
  SSL on with `sslMode: REQUIRED`.
- If binary logging is on, `binlog_format` must be `ROW` (the MySQL 8 default) or `MIXED` (the MariaDB default).
  With `STATEMENT`, every write fails.
- Several servers can start at once against the same database.
