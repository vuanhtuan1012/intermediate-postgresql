# Intermediate PostgreSQL  <!-- omit in toc -->

- [SQL Techniques](#sql-techniques)
  - [Altering Table Schema](#altering-table-schema)
  - [Dates](#dates)
- [Using SQL Techniques](#using-sql-techniques)
- [Text in PostgreSQL](#text-in-postgresql)
- [Regular Expressions](#regular-expressions)


## SQL Techniques

### Altering Table Schema
- `ALTER TABLE` is used to **modify the structure** of an existing table **without deleting** the table or its data.
- Actions on a table:
  - `CREATE TABLE`: creates a new table. *For example:*

    ```sql
    CREATE TABLE employee (
      id SERIAL,
      oops TEXT,
      first_name VARCHAR(50),
      last_name VARCHAR(50),
      PRIMARY KEY(id)
    );
    ```
  - `ALTER TABLE`: changes an **existing table.** *For example:*

    ```sql
    ALTER TABLE employee
    DROP COLUMN oops;
    ```
  - `DROP TABLE`: deletes a table. *For example:*

    ```sql
    DROP TABLE employee;
    ```
- `ALTER TABLE` let us **change the design (schema)** of an **existing table:**
  - add or remove columns. *For example:*

    ```sql
    -- add email, salary, hire_date columns
    ALTER TABLE employee
    ADD COLUMN email VARCHAR(100),
    ADD COLUMN salary NUMERIC(10, 2),
    ADD COLUMN hire_date DATE;

    -- drop opps column
    ALTER TABLE employee
    DROP COLUMN oops;
    ```
  - change column definitions. *For example:*

    ```sql
    ALTER TABLE employee
    ALTER COLUMN email TYPE VARCHAR(255);
    ```
  - rename column or the table. *For example:*

    ```sql
    -- rename a column
    ALTER TABLE employee
    RENAME COLUMN first_name TO given_name;

    -- rename the table
    ALTER TABLE employee
    RENAME TO staff;
    ```
  - add or remove constraints such as `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, or `CHECK`. *For example:*

    ```sql
    -- set a NOT NULL constraint
    ALTER TABLE staff
    ALTER COLUMN salary SET NOT NULL;

    -- remove a NOT NULL constraint
    ALTER TABLE staff
    ALTER COLUMN salary DROP NOT NULL;

    -- set a DEFAULT value
    ALTER TABLE staff
    ALTER COLUMN salary SET DEFAULT 5000;

    -- remove a DEFAULT value
    ALTER TABLE staff
    ALTER COLUMN salary DROP DEFAULT;

    -- add a UNIQUE constraint
    ALTER TABLE staff
    ADD CONSTRAINT unique_email UNIQUE (email);

    -- another way to add a UNIQUE constraint
    ALTER TABLE staff
    ADD UNIQUE (email);

    -- add a CHECK constraint
    ALTER TABLE staff
    ADD CONSTRAINT positive_salary CHECK (salary > 0);

    -- another way to add a CHECK constraint
    ALTER TABLE staff
    ADD CHECK (salary > 0);

    -- drop a constraint
    ALTER TABLE staff
    DROP CONSTRAINT unique_email;

    -- add a FOREIGN KEY
    ALTER TABLE staff
    ADD COLUMN department_id INTEGER,
    ADD CONSTRAINT fk_department FOREIGN KEY (department_id) REFERENCES department(id) ON DELETE CASCADE;

    -- another way to add a FOREIGN KEY
    ALTER TABLE staff
    ADD COLUMN department_id INTEGER
    ADD FOREIGN KEY (department_id) REFERENCES department(id) ON DELETE CASCADE;

    -- add a PRIMARY KEY
    ALTER TABLE project
    ADD PRIMARY KEY (id);

    -- drop the PRIMARY KEY
    ALTER TABLE project
    DROP CONSTRAINT project_pkey;
    ```
  - **Note:**
    - use the `psql` command `\d+ table_name` to see constraint names on a table.
    - `nullable` and `default` are attributes of a column, so we can use `SET NOT NULL`, `DROP NOT NULL`, `SET DEFAULT`, `DROP DEFAULT` on a column.
    - for other constraints (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`) we have to use `ADD` or `ADD CONSTRAINT`.
- **Read and Execute** SQL commands **from a file:** The `psql` command `\i` allows to execute SQL commands from a text file. *For example:*

  ```cmd
  postgres=# \i sample_data.sql
  ```

### Dates
- There are two kinds of timestamps in PostgreSQL. They are both 8-bytes fields:
  - `TIMESTAMP`: Timestamp **without** time zone. PostgreSQL **stores exactly** what the value provided.

    It's **used for** values that are **intentionally timezone-independent** such as *birthdate, opening time, or recurring schedule, etc.*
  - `TIMESTAMPZ`: Timestamp **with** time zone, values provided are **internally converted** to `UTC`.

    It's **used for** *tracking user activity* including `created_at` and `updated_at` timestamps, as well as for *transactions, logs, appointments, and similar time-based events.*
- `UTC` (**Coordinated Universal Time**) is the world's primary time standard. It serves as the reference point for time zones around the globe.
  - `UTC` **nerver changes** throughout the year. It does not observe **daylight saving time** (`DST`).
  - Time zones are **expressed as an offset** from `UTC`, such as: `UTC+0`, `UTC+5:30`, `UTC-5`, etc.
- PostgreSQL handles `UTC` time mainly through the `TIMESTAMPZ` (Timestamp **with** time zone) data type. The important thing to understand is that:
  - PostgreSQL **does not store** the time zone name.
  - It stores the **absolute point in time** (*internally normalized to* `UTC`).
  - *For example:* `'2026-07-08 10:00:00+05:30'` and `'2026-07-08 04:30:00+00'` are stored by the same instant `'2026-07-08 04:30:00 UTC'` in the database.
- **ISO 8601** is an international **standard for representing dates and times** in a consistent, unambiguous format.
  - Date format: `YYYY-MM-DD`. *For example:* `2026-07-08`.
  - Date and time format: `YYYY-MM-DDTHH:mm:ss`. *For example:* `2026-07-08T12:15:20`.
    - The `T` character is **used for separating** the date and time.
  - UTC time format: `YYYY-MM-DDTHH:mm:ssZ` or `YYYY-MM-DDTHH:mm:ss+offset`. *For example:* `2026-07-08T12:15:20Z`, `2026-07-08T12:15:20+05:30`.
    - The `Z` (**Zulu time**) character indicates UTC time without offset.
- `NOW()` is a **date/time function** that returns the **current date and time** in a value of `TIMESTAMPZ` (timestamp **with** time zone).
  - is commonly used to automatically record creation and update timestamps.
  - `NOW()` **does not** return the exact clock time, it returns **the time when the transaction started.**

    > A transaction is **a group** of SQL operations that are **treated as one single unit** of work.
  - is **also used for** audit logs and transaction timestamps.
- **Casting** to different types. There're several syntactic ways that PostgreSQL does casting:
  - use the `CAST` function. This is the ANSI **SQL standard and works in** most relational databases. *For example:*

    ```sql
    SELECT CAST(NOW() AS DATE);
    ```
  - use the PostgreSQL shorthand `::`. This is **PostgreSQL's own casting operator.** *For example:*

    ```sql
    SELECT NOW()::DATE;
    ```
- `INTERVAL` is a PostgreSQL data type and keyword used to **represent a duration of time** such as `'1 day'`, `'2 hours'`, or `'30 minutes'`. It represents an amount of time that **can be added or subtracted** from dates and timestamps. *For example:*

  ```sql
  SELECT NOW() - INTERVAL '2 days';
  ```
- `DATE_TRUNC()` is a PostgreSQL function that **rounds a date/time** value down to a **specified precision.** It is commonly used for *creating a clear time boundaries* such as "today starts at midnight", *filtering rows* within a time period, *grouping by* day, month, or year, or *generating reports.* For example:

  ```sql
  SELECT id, content, created_at
  FROM comment
  WHERE created_at >= DATE_TRUNC('day', NOW()) AND created_at < DATE_TRUNC('day', NOW() + INTERVAL '1 day');
  ```
- **Performance:** Not all queries that return the same results have the same performance. *For example,* these two queries below returns the same results on the `comment` table but have different performance.
  - Query 1:

    ```sql
    SELECT id, content, created_at
    FROM comment
    WHERE created_at::DATE = NOW()::DATE;
    ```
  - Query 2:

    ```sql
    SELECT id, content, created_at
    FROM comment
    WHERE created_at >= DATE_TRUNC('day', NOW()) AND created_at < DATE_TRUNC('day', NOW() + INTERVAL '1 day');
    ```

  *In the first query,* PostgreSQL has to **do casting for every row** in the table. Only after converting each value to a `DATE` it can compare the value with today's date. The query is **not asking** PostgreSQL to **compare `created_at` directly.** Instead, it asks PostgreSQL apply a function to `created_at` and compare the results.

  As a result, PostgreSQL usually cannot use the B-tree index on `created_at` efficiently. It often **has to examine every row** (a **sequential scan**) or compute the cast for many index entries.

  *In the second query,* PostgreSQL evaluates the constants then **do a range search** on the original `created_at` column. The index is already sorted by `created_at`, so PostgreSQL **can jump directly** to the first matching value and **scan only** the relevant range.

  This is called an **index range scan** (or an **Index Scan** in PostgreSQL's execution plan). It's considered **sargable** (Search ARGument ABLE), meaning PostgreSQL can **use the index efficiently** to locate the matching rows.

  **Notes:**
  - `created_at` is **not indexed automatically,** but many applications index `created_at` since it's **commonly used** in searches and sorting.
  - With an index on `created_at`, PostgreSQL can often:
    - jump directly to the relevant rows,
    - efficiently return the newest rows for `ORDER BY ... DESC LIMIT ...`,
    - scan only the range of timestamps.
  - Only `PRIMARY KEY` and `UNIQUE` rows are **indexed automatically.**


## Using SQL Techniques

## Text in PostgreSQL

## Regular Expressions

