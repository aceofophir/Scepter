# Scepter

Async PostgreSQL, MariaDB and MySQL drivers written in OphirScript.

**Needs the patched Ophir shipped with it.** Stock Ophir 0.2.0 has no TCP sockets.
Build it with `./build.sh`. TLS and password hashing load OpenSSL 3 at run time.

```javascript
import { connect, createPool, blob, UniqueViolationError } from "./scepter/scepter"

const db = await connect("postgres://app:secret@127.0.0.1:5432/shop")
const res = await db.query("SELECT id, name FROM items WHERE price < $1", [100])
console.log(res.rows)

const pool = createPool("mariadb://app:secret@127.0.0.1/shop", { max: 10 })
await pool.transaction(async (tx) => {
  await tx.query("INSERT INTO orders (item) VALUES (?)", [3])
  await tx.query("UPDATE items SET stock = stock - 1 WHERE id = ?", [3])
})
await pool.close()
```

Placeholders are the database's own: `$1, $2` for PostgreSQL, `?` for MariaDB and MySQL.
Always pass values as parameters; never build them into the SQL text.

## Connecting

`connect(urlOrOptions, overrides)` gives one connection; `createPool(urlOrOptions, overrides)`
gives a pool. URL schemes: `postgres`, `postgresql`, `mysql`, `mariadb`. Percent-encode special
characters in the user and password.

| Option | Default | Meaning |
|---|---|---|
| `driver`, `host`, `port`, `user`, `password`, `database` | | Same as the URL parts |
| `path` | | Unix socket, instead of host and port |
| `sslmode` | `prefer`, or `verify-full` when `ca` is set | `disable`, `prefer`, `require`, `verify-ca`, `verify-full` |
| `ca`, `cert`, `key` | | PEM file paths |
| `connectTimeout` | 10000 | ms |
| `queryTimeout` | 0 (none) | ms; the connection is closed when it fires |
| `lockTimeout` | 30000 | ms to wait for a busy connection |
| `max`, `acquireTimeout` | 10, 10000 | Pool only |
| `allowCleartext` | false | Send a plain password without a verified certificate |
| `allowPublicKeyRetrieval` | false | MySQL `caching_sha2_password` without TLS |
| `applicationName` | `scepter` | PostgreSQL only |

**Security:** `prefer` and `require` encrypt but do not verify the server, so someone who can
intercept the network can impersonate it. Use `sslmode=verify-full` outside a trusted network.

Login methods: PostgreSQL SCRAM-SHA-256, MD5 and cleartext; MariaDB and MySQL
`mysql_native_password`, `caching_sha2_password` and `mysql_clear_password`. MariaDB's `ed25519`
is not supported.

## Running statements

- `query(sql, params, { rowMode: "array" })`: one statement.
- `exec(sql)`: a script of several statements, no parameters; returns the last result.
- `transaction(async (tx) => ..., { isolation, readOnly })`: commits when the function returns,
  rolls back when it throws. `tx.transaction(...)` makes a savepoint.
- `ping()`, `close()`, `escapeIdentifier(name)` (connections only).
- Pools also have `withConnection(fn)` and `stats()`.

Inside a transaction, use `tx`. Calling `db.query` there waits for the transaction to end and so
times out. On MariaDB and MySQL, `CREATE`, `ALTER` and `DROP` commit the transaction implicitly.

A result is `{ rows, fields, rowCount, insertId, command, warnings }`. `insertId` is for
MariaDB and MySQL; on PostgreSQL use `RETURNING`. A `CALL` returns its last result set.

## Types

| Database | OphirScript |
|---|---|
| integers | number; a string if too large to be exact |
| float | number (`NaN` and `Infinity` stay strings) |
| decimal / numeric | string, to keep precision |
| boolean | boolean (PostgreSQL); 0 or 1 (MariaDB, MySQL) |
| date and time | string |
| JSON | parsed on PostgreSQL and MySQL; a string on MariaDB |
| binary | string of bytes; use the `bytes` module |
| PostgreSQL common arrays | array |

To send binary data, wrap it: `blob(data)`. Objects are sent as JSON. On PostgreSQL an array is
sent as a database array, so pass `JSON.stringify(list)` for a JSON column.

## Errors

All are `ScepterError`, with a `code` (the SQLSTATE for server errors).

```
ConfigError           ConnectionError > AuthenticationError, TlsError, ProtocolError
TimeoutError          PoolError           TransactionError
QueryError > UniqueViolationError, ForeignKeyViolationError, NotNullViolationError,
             CheckViolationError, QuerySyntaxError, UndefinedObjectError, PermissionError,
             DeadlockError, SerializationError, LockTimeoutError
```

A `QueryError` leaves the connection usable, and carries `sql`, `errno`, `detail`, `hint`,
`table`, `column` and `constraint` where the server sends them. Parameter values are never put
in `sql`, though the server's own message may quote them. `retryable` is true for deadlocks,
serialization failures and lock timeouts.

## Limits

- **A timed-out statement may still finish on the server**, so a write can commit after you see
  `TimeoutError`. Check before retrying.
- Results are read fully into memory. No streaming, `COPY`, `LISTEN/NOTIFY` or cancellation.
- Host name lookup blocks the event loop.

## Tests

Set `PG_URL`, `MARIADB_URL` and `MYSQL_URL` (the header of `tests/test.oph` lists the rest) and
run `ophir tests/test.oph`. The tests create and drop tables named `t`, `child` and `fl`, so use
a scratch database with a UTF-8 character set.

Tested on Linux arm64 with PostgreSQL 16.16, MariaDB 10.11.14 and MySQL 8.0.46.
`examples/app.oph` shows Scepter inside a Phoenix app.
