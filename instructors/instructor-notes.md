---
title: Instructors' Guide
---

***

# Tips and Tricks

***

## Making a handout

To make a handout for this lesson, adapt/print from [https://librarycarpentry.org/lc-sql/reference](https://librarycarpentry.org/lc-sql/reference).

***

# General notes of SQL

> **database** (dā'tə-bās') noun:
> "A collection of data arranged for ease and speed of search and retrieval by a computer"
> 
> — The American Heritage® Science Dictionary
> {: .quotation}

- Three common options for storing data
- Text
  - Easy to create, work well with version control
  - But then we have to build search and analysis tools ourselves
- Spreadsheets
  - Good for simple analyses
  - But don't handle large or complex data sets well
- Databases
  - Include powerful tools for search and analysis
  - Can handle large, complex data sets.

## Overall

- Libraries often start off with spreadsheet-based projects and there are a number of examples provided in the [Introduction to SQL](01-introduction.md) where they might move to a database and use SQL. The *What are some of the uses of SQL in libraries* section can be possibly turned into a group exercise where workshop participants can share some projects that can benefit from moving to a database.

- If you are short on time, consider pointing workshop participants to the [Ordering and commenting](04-ordering-commenting.md) and [Saving queries](07-saving-queries.md) episodes to refer to later.

- The [Extra challenges](11-extra-challenges.md) episode is optional if workshop participants want to try additional challenge exercises later. Depending on time it can be done as homework or at the end of a workshop.

- [Database design](08-database-design.md) episode can be positioned at the start, during, at the end of the lesson. It adds more time and can be a more complex episode to teach but it also helps with providing further background on how databases can be helpful with structured data.

- Some advanced learners may have heard that NoSQL databases (i.e., ones that don't use the relational model) are the next big thing, and ask why we're not teaching those.
  The answers are:
  
  1. Relational databases are far more widely used than NoSQL databases.
  2. We have far more experience with relational databases than with any other kind,
    so we have a better idea of what to teach and how to teach it.
  3. NoSQL databases are as different from each other as they are from relational databases.
    Until a leader emerges, it isn't clear *which* NoSQL database we should teach.

## Import CSV in SQLite

For instructors demonstrating the use of SQLite, [Aaron Culich](https://github.com/aculich) recommends using a [Directory of Open Access Journals (DOAJ)](https://doaj.org/) example, importing a dataset CSV file from the CERN repository [Zenodo](https://zenodo.org/). The example is below:

```bash
$ sqlite3 output.db
sqlite> .mode csv
sqlite> .import dataset-final-20160825-zenodo.csv
sqlite> .schema
```

## Resources

- Where to go for more SQL tutorials: [https://brohrer.github.io/sql\_resources.html](https://brohrer.github.io/sql_resources.html).
- Software Carpentry has some starter lesson material on interacting with databases with [Python](https://swcarpentry.github.io/sql-novice-survey/10-prog) and [R](https://swcarpentry.github.io/sql-novice-survey/11-prog-R).

## SQL Murder Mystery (spoilers)

Allow 5 minutes to switch databases and 35 minutes for pair work.
If time is short, skip the optional DOAJ challenges. Before class, try the
[Knight Lab site](https://mystery.knightlab.com/) on the teaching network
and keep a local [SQLite copy](https://github.com/NUKnightLab/sql-mysteries/raw/master/sql-murder-mystery.db)
available. Keep this page off the projector.

### Report and witnesses

```sql
SELECT description FROM crime_scene_report
WHERE date = 20180115 AND type = 'murder' AND city = 'SQL City';

SELECT id, name FROM person
WHERE address_street_name = 'Northwestern Dr'
ORDER BY address_number DESC LIMIT 1;

SELECT id, name FROM person
WHERE address_street_name = 'Franklin Ave' AND name LIKE 'Annabel %';

SELECT person_id, transcript FROM interview
WHERE person_id = 14887 OR person_id = 16371;
```

Check for Morty Schapiro (14887) and Annabel Miller (16371).
Ask pairs why sorting all addresses before choosing a street could
lead to the wrong witness if they took the first row too early.

### Compare candidates

```sql
SELECT p.id, p.name, m.id AS membership, d.plate_number
FROM get_fit_now_member AS m
JOIN get_fit_now_check_in AS c ON c.membership_id = m.id
JOIN person AS p ON p.id = m.person_id
LEFT JOIN drivers_license AS d ON d.id = p.license_id
WHERE m.id LIKE '48Z%'
  AND m.membership_status = 'gold'
  AND c.check_in_date = 20180109;
```

Compare Joe Germuska and Jeremy Bowers. The left join preserves candidates
who lack a matching licence record. Replace the final semicolon with
`AND d.plate_number LIKE '%H42W%';`. Jeremy Bowers (67318) is the
only confirmed match. Ask whether a missing licence proves that someone
could not have driven the car. Have pairs check the name on the site.

### Extension

```sql
SELECT transcript FROM interview WHERE person_id = 67318;

SELECT p.id, p.name, COUNT(*) AS visits
FROM person AS p
JOIN drivers_license AS d ON d.id = p.license_id
JOIN facebook_event_checkin AS f ON f.person_id = p.id
WHERE d.gender = 'female' AND d.hair_color = 'red'
  AND d.height BETWEEN 65 AND 67
  AND d.car_make = 'Tesla' AND d.car_model = 'Model S'
  AND f.event_name = 'SQL Symphony Concert'
  AND f.date BETWEEN 20171201 AND 20171231
GROUP BY p.id, p.name
HAVING COUNT(*) = 3;
```

Miranda Priestly is the organiser. To demonstrate why the two sources of evidence matter,
remove the physical and vehicle filters and compare the candidates.
