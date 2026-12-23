# SQLite `PRAGMA foreign_keys` inside a transaction

Per the [SQLite foreign key docs](https://www.sqlite.org/foreignkeys.html), `PRAGMA foreign_keys` cannot be enabled or disabled inside a multi-statement transaction; the statement silently has no effect.

For a table rebuild (create new, copy, drop old, rename): run `PRAGMA foreign_keys=OFF` before `BEGIN`, then run `PRAGMA foreign_key_check` before `COMMIT`.
