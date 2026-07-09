# Intermediate PostgreSQL  <!-- omit in toc -->

- [SQL Techniques](#sql-techniques)
  - [Dates](#dates)
- [Using SQL Techniques](#using-sql-techniques)
- [Text in PostgreSQL](#text-in-postgresql)
- [Regular Expressions](#regular-expressions)


## SQL Techniques

### Dates
- `UTC` (**Coordinated Universal Time**) is the world's primary time standard. It serves as the reference point for time zones around the globe.
  - `UTC` **nerver changes** throughout the year. It does not observe **daylight saving time** (`DST`).
  - Time zones are expressed as an offset from `UTC`, such as: `UTC+0`, `UTC+5:30`, `UTC-5`, etc.
- PostgreSQL handles UTC time mainly through the `TIMESTAMPZ` (Timestamp with Time Zone) data type. The important thing to understand is that:
  - PostgreSQL **does not store** the time zone name.
  - It stores the **absolute point in time** (*internally normalized to* `UTC`).
  - *For example:* `'2026-07-08 10:00:00+05:30'` and `'2026-07-08 04:30:00+00'` are stored by the same instant `'2026-07-08 04:30:00 UTC'` in the database.
- **ISO 8601** is an international standard for **representing dates and times in a consistent, unambiguous format.**
  - Date format: `YYYY-MM-DD`. *For example:* `2026-07-08`.
  - Date and time format: `YYYY-MM-DDTHH:mm:ss`. *For example:* `2026-07-08T12:15:20`.
    - The `T` character is **used for separating** the date and time.
  - UTC time format: `YYYY-MM-DDTHH:mm:ssZ` or `YYYY-MM-DDTHH:mm:ss+offset`. *For example:* `2026-07-08T12:15:20Z`, `2026-07-08T12:15:20+05:30`.
    - The `Z` (**Zulu time**) character indicates UTC time without offset.

## Using SQL Techniques

## Text in PostgreSQL

## Regular Expressions

