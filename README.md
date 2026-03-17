# SQL
SQL queries are grouped into five categories: DDL, DML, DCL, TCL, and DQL.

1. DDL – Data Definition Language

(Used to create/modify database structures)

CREATE – Creates a new database object (table, database, view, etc.).

ALTER – Modifies an existing database object.

DROP – Deletes a database object permanently.

TRUNCATE – Removes all rows from a table (keeps structure).

RENAME – Renames a table or column.

2. DML – Data Manipulation Language

(Used to modify table data)

SELECT – Retrieves data from a table.

INSERT – Inserts new records into a table.

UPDATE – Modifies existing records.

DELETE – Removes records from a table.

3. DQL – Data Query Language

(Used only to fetch data)

SELECT – Fetches data (main query command).

(Note: SELECT is used in both DML & DQL categories.)

4. DCL – Data Control Language

(Used to control permissions)

GRANT – Gives user access rights.

REVOKE – Removes user access rights.

5. TCL – Transaction Control Language

(Used to manage transactions)

COMMIT – Saves all transaction changes permanently.

ROLLBACK – Reverts uncommitted changes.

SAVEPOINT – Creates a temporary rollback point.

SET TRANSACTION – Sets transaction properties.

Other Useful SQL Clauses

WHERE – Filters records based on a condition.

ORDER BY – Sorts the result set.

GROUP BY – Groups rows by a column.

HAVING – Filters grouped results.

DISTINCT – Removes duplicate values.

BETWEEN – Selects values in a range.

IN – Selects values from a list.

LIKE – Searches using patterns (e.g., ‘A%’).

AND / OR / NOT – Combines conditions.

JOIN – Combines rows from multiple tables.

INNER JOIN – Returns matching rows from both tables.

LEFT JOIN – Returns all rows from left table + matched rows.

RIGHT JOIN – Returns all rows from right table + matched rows.

FULL JOIN – Returns all rows when there is a match in either table.

🟫 Advanced Queries

UNION – Combines result sets without duplicates.

UNION ALL – Combines result sets with duplicates.

INTERSECT – Returns common rows between two queries.

EXCEPT / MINUS – Returns rows from first query not in second.

SUBQUERY – Query inside another query.

VIEW – Creates a virtual table from a query.

INDEX – Speeds up searching on columns.
