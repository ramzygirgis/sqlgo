# sqlgo

Write SQL, get type-safe Go.

sqlgo reads your schema and queries, checks each query against the schema, and generates plain `database/sql` code. No config file, no reflection, no ORM.

## Example

```sql
-- schema/001_users.sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name TEXT NOT NULL,
    bio TEXT,
    active BOOLEAN NOT NULL,
    created_at TIMESTAMP NOT NULL
);
```

```sql
-- internal/users/queries.sql

-- name: GetUser :one
SELECT * FROM users WHERE id = $1;

-- name: ListActiveUsers :many
SELECT id, name FROM users WHERE active = TRUE;

-- name: CreateUser :exec
INSERT INTO users VALUES ($1, $2, $3, $4, $5);

-- name: RenameUser :exec
UPDATE users SET name = $1 WHERE id = $2;

-- name: DeleteUser :exec
DELETE FROM users WHERE id = $1;
```

Running `sqlgo generate` produces:

```go
// internal/models/models.go
type User struct {
	ID        int32
	Name      string
	Bio       sql.NullString
	Active    bool
	CreatedAt time.Time
}

// internal/users/queries.sql.go
func GetUser(ctx context.Context, db models.DBTX, arg1 int32) (models.User, error)
func ListActiveUsers(ctx context.Context, db models.DBTX) ([]models.User, error)
func CreateUser(ctx context.Context, db models.DBTX, arg1 int32, arg2 string, arg3 sql.NullString, arg4 bool, arg5 time.Time) error
func RenameUser(ctx context.Context, db models.DBTX, arg1 string, arg2 int32) error
func DeleteUser(ctx context.Context, db models.DBTX, arg1 int32) error
```

`db` can be a `*sql.DB`, `*sql.Conn`, or `*sql.Tx`.

## Usage

```sh
go install github.com/ramzygirgis/sqlgo@latest
sqlgo generate    # from anywhere inside your module
```

## Conventions

- **`schema/`** holds your migrations, applied in filename order. `*.down.sql` files are ignored.
- **Query files** are `.sql` files in any package. `foo.sql` generates `foo.sql.go` beside it.
- **`internal/models`** is generated: one struct per table, plus the `DBTX` interface.
- Each query starts with `-- name: <Name> <:one | :many | :exec>`.
  - `:one` returns `(T, error)`, and errors on zero rows (`sql.ErrNoRows`) or more than one row.
  - `:many` returns `([]T, error)`.
  - `:exec` returns `error`, and is the only option for `INSERT`, `UPDATE`, and `DELETE`.

sqlgo only overwrites or deletes files it generated, and removes generated files whose `.sql` source is gone.

## Supported SQL

- `CREATE TABLE [IF NOT EXISTS]` with `NOT NULL`, `PRIMARY KEY`, `DEFAULT`
- `SELECT cols | * FROM t [WHERE ...]`
- `INSERT INTO t [(cols)] VALUES (...)`
- `UPDATE t SET col = ..., ... [WHERE ...]`
- `DELETE FROM t [WHERE ...]`
- `WHERE` with `=`, `<>`, `!=`, `<`, `>`, `<=`, `>=`, `AND`, `OR`, and parentheses
- Values: `$1`-style parameters, strings, numbers, `TRUE`, `FALSE`, `NULL`

| SQL | Go | Nullable |
|---|---|---|
| `TEXT` | `string` | `sql.NullString` |
| `INT` | `int32` | `sql.NullInt32` |
| `BOOLEAN` | `bool` | `sql.NullBool` |
| `TIMESTAMP` | `time.Time` | `sql.NullTime` |

Generated SQL uses Postgres-style `$n` placeholders.

## Not yet

- `ORDER BY`, `LIMIT`, `IS NULL`, `RETURNING`, joins
- Parameter names (currently `arg1`, `arg2`, ...)
- Type-checking whole `WHERE` expressions
- `ALTER TABLE` in migrations

## Development

```sh
go test ./...
```

```
SQL → lexing → parsing → catalog + analyzer → ir → codegen → Go
```
