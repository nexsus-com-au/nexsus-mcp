### 9. Working with data

- **Read** — `nexsus_query`: `SELECT` with `WHERE`, `ORDER BY` and `LIMIT` / `OFFSET`; `COUNT(*)`, `SUM`, `AVG`, `MIN` and `MAX` with `GROUP BY`; a row's history (`HISTORY(<code>)`) and the state as of an instant (`FOR SYSTEM_VERSION AS OF`); a value longer than one reply, read in parts (`SELECT <field> FROM PARTS('<code>') LIMIT 1 OFFSET 0`, then 1, 2 and on); search by meaning (`WHERE ABOUT '<text>'`, `NEAREST TO <code>`); and `PREVIEW` of a change before you make it.
- **Write** — `nexsus_write`: `INSERT`, `UPDATE`, `DELETE` (kept as an archive), `ARCHIVE` and `RESTORE`, `LINK RELATIONSHIP` and `UNLINK EDGE`. Every change is kept in the history.
- **Change shape** — `nexsus_evolve`: `CREATE MODEL`, `ALTER MODEL`, `ALTER FIELD`, archive and restore a model or a field, and floors, the folders your models sit in (`CREATE FLOOR`, `MOVE MODEL ... TO FLOOR`).
- **Governance** — `nexsus_govern`: `SHOW GRANTS` (what you may do here) and `SHOW CLOSE` (the closes of this workspace). Closing a period and write grants on a relation are made by a signed-in person on the dashboard.
- **The papers** — `nexsus_reference`: `DESCRIBE grammar`, `refusals`, `overview`, `floors`, `govern` and `invariants`.

### 13. Tool reference

Nexsus has five tools. This is the list the server gives, with its own description of each:

- **nexsus_query**: `Read Nexsus V7: SELECT * | fields FROM <model> [WHERE] [ORDER BY] [LIMIT n [OFFSET m]]; COUNT(*), SUM, AVG, MIN, MAX [GROUP BY]; FOR SYSTEM_VERSION AS OF '<instant>'; changed on a day: WHERE valid_from = 'YYYY-MM-DD' (the UTC day). SHOW MODELS [LIMIT n [OFFSET m]] (floor, purpose), SHOW FIELDS <model>. SELECT * FROM FIELDS('<model>'), FLOORS(), HISTORY(<code>), PAPERS(), GRAMMAR(). PREVIEW ARCHIVE | PREVIEW RESTORE | PREVIEW REASSIGN | PREVIEW ALTER FIELD | PREVIEW CLOSE (reads only: the bare forms change what is stored and run on nexsus_write, nexsus_evolve or nexsus_govern). Search by meaning: SELECT ... FROM <model> | WORKSPACE() WHERE ABOUT '<text>' | NEAREST TO <code> [AND relevance >= <x>] (best first; 5 rows from WORKSPACE(); the reply names the threshold used and what was held back). Every form: DESCRIBE grammar. Language: Nexsus NQL, https://www.nexsus.com.au/docs/reference/grammar.html.`
- **nexsus_write**: `Write to Nexsus V7: INSERT INTO <model> (field, ...) VALUES (...); UPDATE ... SET field = value; DELETE FROM <model> WHERE ... (kept as ARCHIVE); ARCHIVE | RESTORE FROM <model> WHERE ... [CASCADE]; LINK RELATIONSHIP <name> ON <code> TO <code>; UNLINK EDGE <edge>; REASSIGN. Every change is kept in the history; PREVIEW it first with nexsus_query. Every form: DESCRIBE grammar. Language: Nexsus NQL, https://www.nexsus.com.au/docs/reference/grammar.html.`
- **nexsus_evolve**: `Change shape in Nexsus V7: CREATE MODEL <name> [PURPOSE '<text>'] [IN FLOOR <floor>] (<field> TEXT | NUMBER | DATE | BOOLEAN [NOT NULL] | <field> REFERENCES <model>, ...); ALTER MODEL <model> ADD COLUMN | SET PURPOSE | RENAME TO; ALTER FIELD <model>.<field> RENAME TO | SET TYPE; DELETE MODEL; ARCHIVE | RESTORE MODEL | FIELD. Floors: CREATE FLOOR, ALTER FLOOR ... SET PURPOSE | RENAME TO, MOVE FLOOR ... UNDER, MOVE MODEL <model> TO FLOOR <floor>. Every form: DESCRIBE grammar. Language: Nexsus NQL, https://www.nexsus.com.au/docs/reference/grammar.html.`
- **nexsus_govern**: `Governance in Nexsus V7, read only through a connector: SHOW GRANTS (what you may do here); SHOW CLOSE (the closes of this workspace). OPEN CLOSE, ADVANCE CLOSE, ABANDON CLOSE, CLOSE ... AT, GRANT WRITE ON RELATION <relation> and REVOKE WRITE ON RELATION <relation> are made by a signed-in person on the dashboard and are refused here. Every form: DESCRIBE grammar. Language: Nexsus NQL, https://www.nexsus.com.au/docs/reference/grammar.html.`
- **nexsus_reference**: `Read the papers: DESCRIBE grammar, refusals, overview, floors, govern, invariants (DESCRIBE papers lists them all, with their rows and pages); a long paper names its pages. Or give section=<paper> or model=<model>.`

Every form of every statement: `DESCRIBE grammar`.

See also [Five doors, all watched](/pillars/governance.html#five-doors).
