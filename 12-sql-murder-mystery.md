---
title: SQL Murder Mystery
teaching: 5
exercises: 35
---

::::::::::::::::::::::::::::::::::::::: objectives

- Translate clues into SQL filters and joins in an unfamiliar database.
- Explain how independent pieces of evidence narrow a list of candidates.

::::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::::: questions

- How can we use a database schema to decide which tables to join?
- Which evidence distinguishes one candidate from the others?

::::::::::::::::::::::::::::::::::::::::::::::::::

## A missing report

A detective remembers three details about a missing police report. The crime
was a **murder** in **SQL City** on **15 January 2018**. Can you recover the
report and identify the killer?

Work in pairs. One person writes SQL while the other checks what each row
represents. Swap roles once you have found the witnesses.

## Switch databases

Save your DOAJ queries. Open [SQL Murder Mystery](https://mystery.knightlab.com/)
and find the schema diagram and the SQL editor below it. The database is
already loaded. Alternatively, download
[sql-murder-mystery.db](https://github.com/NUKnightLab/sql-mysteries/raw/master/sql-murder-mystery.db)
and open it in DB Browser for SQLite. Use the **Execute SQL** tab.

Keep a copy of each useful query in a text file. Add a comment starting with
`--` to record what you learned and what you want to check next.

::::::::::::::::::::::::::::::::::::::: challenge

## Recover the report (5 minutes)

Find the table that records crimes. Inspect a few rows to see how dates
are stored. Write a query that returns just the description of the incident.

:::::::::::::::: solution

## Hint 1 — Inspect the data

```sql
SELECT date, type, city
FROM crime_scene_report
LIMIT 5;
```

Combine the three details with `AND`. Write the date as an eight-digit
number in year, month, day order.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::: challenge

## Locate the witnesses (10 minutes)

Use the report to find both witnesses. Record their names and IDs.
Retrieve their statements. Which details can you check against other tables?

:::::::::::::::: solution

## Hint 2 — Read the addresses carefully

For the last house on a street, filter by street first, then use
`ORDER BY address_number DESC LIMIT 1`. For a first name, try a pattern
such as `name LIKE 'Alex %'`, replacing Alex with the name in the report.

:::::::::::::::::::::::::

:::::::::::::::: solution

## Hint 3 — Follow the person ID

Match `person.id` to `interview.person_id`. You can also look up each
interview separately using the ID from your previous query.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::: challenge

## Test the evidence (15 minutes)

Start with one statement. List everyone who fits it. Add the second
statement and check how many candidates remain. Use at least one `JOIN`.
Which clue rules out the strongest alternative?

:::::::::::::::: solution

## Hint 4 — Match the right IDs

A gym visit records a membership ID. Follow this path to reach a vehicle.

| From | To |
| --- | --- |
| `get_fit_now_check_in.membership_id` | `get_fit_now_member.id` |
| `get_fit_now_member.person_id` | `person.id` |
| `person.license_id` | `drivers_license.id` |

A prefix uses `LIKE 'ABC%'`. A fragment anywhere uses `LIKE '%ABC%'`.
Replace ABC with the relevant clue.

:::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::::::::::::::::

## Check and explain (5 minutes)

In **Check your solution**, replace the placeholder with the full name.
In DB Browser, run both statements below in the mystery database.

```sql
INSERT INTO solution VALUES (1, 'Full name here');
SELECT value FROM solution;
```

Show another pair the query that ruled out an alternative. Explain what
you would lose if you removed one of its filters.

**Finished early?** Read the killer's interview. Can you identify the
person behind the crime? Count matching event visits per person with
`GROUP BY` and `COUNT(*)`, then check the name in the same way.

[SQL Murder Mystery](https://github.com/NUKnightLab/sql-mysteries)
was created by Joon Park and Cathy He at Northwestern University Knight Lab.

:::::::::::::::::::::::::::::::::::::::: keypoints

- Inspect sample values before translating a clue into a filter.
- Follow the keys in the schema. A membership ID and a person ID identify different things.
- Keep the intermediate results so you can explain why a candidate was excluded.

::::::::::::::::::::::::::::::::::::::::::::::::::
