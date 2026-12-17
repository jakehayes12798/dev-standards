---
name: sql-standards
description: SQL Server standards for writing or reviewing T-SQL, table designs and stored procedures. Use when creating or changing tables, columns, data types, timestamps, queries, views or procedures, or when reviewing SQL for correctness and performance.
---

# SQL Server standards

Apply these rules when writing or reviewing T-SQL. Each rule gives the reason, so you can judge an edge case instead of following the rule blindly. When a rule has to be broken, say why in a `-- why:` comment.

## Precedence

These are the owner's current standards, and they are updated more often than most project documents. Where they disagree with a project's own written standards (an `AGENTS.md`, `CLAUDE.md`, `docs/standards` folder, `CONTRIBUTING` file or similar), follow these. Where these are silent, follow the project.

Three limits:

1. An explicit instruction from the user in the conversation beats everything, including this file.
2. A rule that the project's tooling enforces (an analyzer, linter, formatter, required file layout or CI check) is followed even when it disagrees with this file, because breaking it fails the build. Say so, so the tooling or this file can be changed.
3. Never pick a side silently. When you follow these over a project's written standard, or defer to enforced tooling over these, say so in one line and name both rules, so the owner can update whichever is out of date.

## Names

- Tables are singular PascalCase (`Customer`, not `Customers`). Columns are PascalCase.
- Use letters and digits only in table, view and column names, and in the name part of other objects: no spaces, hyphens, underscores or special characters, so a name never needs square brackets. A name that must be bracketed is one every query and every mapping has to remember to bracket. The conventional prefixes and separators are the exception: `usp_` on procedures and `PK_`, `UX_`, `DF_`, `IX_` patterns on constraints and indexes.
- Rename a name received from outside (a vendor file column, say) in the first table you own.

## Data types

- **Store a value in its real type.** A number is `INT`, `BIGINT` or `DECIMAL(p,s)`, never text. A date is `DATE` or `DATETIME2(n)`, never text. A value that arrives as text is converted when loaded, and a load that cannot convert a value fails instead of storing the text.
- **Amounts are `DECIMAL(p,s)`**, never `MONEY`, `SMALLMONEY`, `FLOAT` or `REAL`. Decimal is exact and the others round in ways that surprise people.
- **Choose the date type by meaning.** A calendar day (order date, birth date) is `DATE`: 3 bytes, no invented time. `DATETIME2` there stores a made-up midnight in 6 to 8 bytes. A moment (a load, a log entry, a change) is `DATETIME2(n)` with `n` set for the precision needed: `(0)` whole seconds, `(3)` milliseconds. Do not default to `(7)`. Never use `DATETIME` or `SMALLDATETIME`.
- **Choose the text type by where the value comes from.** `VARCHAR(n)` for identifiers and codes issued by a plain-ASCII system (SKUs, item numbers, order numbers, status codes). `NVARCHAR(n)` for text a person writes or reads (names, descriptions, addresses, notes). `CHAR(n)` only when the value is always exactly `n` characters. Never `CHAR` for a value whose length varies, because it pads with trailing spaces and that leads to `TRIM` everywhere.
- **Match the type of what you join or compare to.** Joining `NVARCHAR` to `VARCHAR` converts the `VARCHAR` side for every row and can stop an index being used.
- Always state a length, precision and scale. A `VARCHAR` with no length is length 1 in a variable and 30 in a `CAST`, which truncates silently. Size from the longest real value plus room to grow. Reserve `(MAX)` for values that can genuinely exceed 4,000 characters or 8,000 bytes.
- Columns are `NOT NULL` unless the domain genuinely needs an optional value. Do not create a column that is always `NULL`.

## Keys

- The default primary key is a generated `{TableName}Id` column. A natural key is acceptable only for a short, stable key on a reference list or a reloaded snapshot that nothing references through a composite foreign key. Then name the constraint for the table (`PK_{TableName}`) and key on the business values, for example `(StoreCode, Sku)`.

## Load and audit timestamps

The database sets these, never the writing program.

- **Created or loaded:** a `NOT NULL` column with a `DEFAULT`, for example `LoadedDate DATETIME2(0) NOT NULL` with `DEFAULT SYSUTCDATETIME()`. The writer leaves the column out of its insert or bulk copy.
- **Last changed:** an `AFTER UPDATE` trigger. A default only runs on insert, so a default alone leaves the value at the creation time for every later edit.
- Store timestamps in UTC.

A timestamp the writer is trusted to set is one someone forgets to set, and nothing fails to say so. For a table a program empties and refills, replace the rows inside one transaction so readers never see an empty or half-loaded table.

## Queries

- **Reference a CTE once.** SQL Server does not materialize a CTE, so referencing it twice runs it twice. When a result is needed more than once, materialize it into a temp table. A recursive CTE is the exception.
- **Temp tables, not table variables.** A temp table has column statistics; a table variable has none (only a row count on SQL Server 2019 and later), so plans built on one guess badly once the data is not tiny. A table-valued parameter is the exception, with a `-- why:` comment.
- **Filter first, carry only what you need.** In a multi-step procedure, apply filters in the first step that reads a table and carry forward only the rows and columns later steps use. Reduce, then join, then shape the result.
- **Predicates must be SARGable.** Keep the column bare on one side of the comparison and put any function, calculation or conversion on the other side. `WHERE OrderDate >= '20260101' AND OrderDate < '20270101'`, not `WHERE YEAR(OrderDate) = 2026`. Other breaks: `ISNULL(Column, '') = @Value`, a `LIKE` that starts with `%`, comparing columns of different types, and `TRIM` on a column in a join. Fix the stored data or column type instead of converting at query time.
- **Schema-qualify every object** a statement refers to (`Sales.Customer`). An unqualified name resolves against the caller's default schema first, so the same text can reach different objects and plans.
- Join with explicit `INNER JOIN` or `LEFT JOIN ... ON`. End every statement with a semicolon. Never `SELECT *` in committed code. Compare to `NULL` with `IS NULL`, never `= NULL`. Use `!=`, and `COUNT(*)` to count rows.

## No NOLOCK, no READ UNCOMMITTED

Do not use `WITH (NOLOCK)` or `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED`; they are the same thing. `NOLOCK` does not mean "free of waiting". It means the query reads data that is not committed: a row a transaction later rolls back, missed rows, the same row twice while pages split, or an error when a page moves. For commerce, inventory, pricing or money that means wrong figures reaching a customer or a feed, with nothing in the result to show it.

If readers waiting on writers is the problem, turn on row versioning for the database: `ALTER DATABASE ... SET READ_COMMITTED_SNAPSHOT ON`. It is a database option, not a session setting, and it uses `tempdb` space for row versions, so it is the database owner's deliberate change. Check whether it is on before removing `NOLOCK` from existing code, because removing the hint without it can introduce blocking.

An exception needs a `-- why:` comment and is limited to queries where an approximate answer is acceptable and no one acts on the result, such as a rough row count for monitoring a very large table.

## Procedures

- Begin every procedure with `SET NOCOUNT ON;`. A procedure that modifies data also sets `SET XACT_ABORT ON;`, wraps its body in `TRY`/`CATCH`, rolls back any open transaction in the `CATCH`, logs, and rethrows with `THROW;`. A `CATCH` that logs without rethrowing turns a failed run into a successful one.
- Wrap the body of a multi-statement procedure in `BEGIN ... END`.
- Parameterize values in dynamic SQL and wrap identifiers in `QUOTENAME`.
- Keep objects in a schema that reflects their purpose, not `dbo`.

## Constraints and indexes

- Name constraints and indexes by pattern: `PK_{Table}`, `FK_{Table}_{ReferencedTable}`, `UX_{Table}_{Columns}` for unique, `DF_{Table}_{Column}` for defaults, `IX_{Table}_{Columns}` for indexes, `CK_{Table}_{Rule}` for checks. A generated name like `PK__Customer__A4AE64D8` is different on every server and impossible to reference in a script.
- Declare foreign keys, unique constraints and check constraints in the database. The database is the only place that enforces them for every writer. Index the foreign-key columns you join or delete through.
- Index for the queries that exist: put equality columns before range columns, use `INCLUDE` for columns only selected, and use a filtered index for a hot subset. Do not add an index "just in case"; each one slows every write.
- Create constraints `WITH CHECK` so they are trusted by the optimizer. An untrusted constraint is not used to simplify plans.

## Common traps

- **`NOT IN` with a nullable column** returns no rows if the subquery yields a `NULL`. Use `NOT EXISTS`.
- **`TOP` without `ORDER BY`** returns an arbitrary set. Always order, with a tiebreaker column when the sort key is not unique.
- **`MERGE`** has a history of concurrency and correctness bugs. Prefer separate `UPDATE` and `INSERT` in a transaction, or, if you must use it, add `HOLDLOCK` and test the concurrent case.
- **Identity values:** use `OUTPUT` or `SCOPE_IDENTITY()`, never `@@IDENTITY`, which can return a value from a trigger.
- **`DISTINCT` to hide duplicates** from a join usually hides a wrong join. Fix the join.
- **Scalar functions and multi-statement table functions** in a `SELECT` or `WHERE` often run row by row. Prefer an inline table-valued function or a join.
- **Implicit conversions** (comparing a `VARCHAR` column to an `NVARCHAR` parameter, or text to a number) silently stop index use. Match the types.
- **`SELECT INTO` and temp tables** carry the source types. Check them.
- **`ORDER BY` in a view** does nothing guaranteed. Order in the outer query.
- **Retry on deadlock and timeout** (error 1205) in the caller, with a bounded number of attempts, and keep transactions short and ordered the same way across code paths.
- Do not use `sp_` as a procedure prefix; SQL Server looks in `master` first.

## Database changes

Ship a database change as a new, timestamped, immutable script. Do not edit a script that has already been applied.

### Environment-sensitive scripts detect their environment

A script that touches configs, parameters or anything else that differs between Test and Production works out which environment it is running in from the server. It does not take the environment from a variable someone has to edit before running. Deployers run scripts unedited, and a setting that must be changed by hand is one that gets forgotten, so a Test value lands in Production without anything failing.

- Derive the environment from `@@SERVERNAME`. It includes the instance name, so compare with `LIKE 'ServerName%'`, not `=`.
- Fail closed. When the server matches no known environment, `THROW` with a message that names the server and says nothing was changed. Never default to one environment.
- Do the check before the first change, then look up environment-specific keys (such as `@EnvironmentId`) from the result.
- Declare `@ScriptName` and `@Msg` earlier in the script, so the error names the script that refused to run.
- Keep the server names in a `-- why:` comment, because they are the one part that changes if a host is renamed.
- A script with nothing environment-sensitive does not need the check.

```sql
-- why: deployers run scripts unedited, so the environment comes from the server rather than a setting someone must
-- change. HRMT-DB-02 hosts Test and HRM-DB-02 hosts Production; @@SERVERNAME includes the instance name, hence LIKE.
DECLARE @Environment VARCHAR(100)
    = CASE
        WHEN @@SERVERNAME LIKE 'HRMT-DB-02%' THEN 'Test'
        WHEN @@SERVERNAME LIKE 'HRM-DB-02%' THEN 'Production'
    END;

IF @Environment IS NULL
BEGIN
    SET @Msg = @ScriptName + ': server ''' + @@SERVERNAME
        + ''' is neither HRMT-DB-02 (Test) nor HRM-DB-02 (Production). Nothing was changed.';
    THROW 50005, @Msg, 1;
END;

SELECT @EnvironmentId = ce.ID
FROM [Applications].[Config].[Config_Environment] AS ce
WHERE ce.Environment = @Environment
    AND ce.IsActive = 1;
```
