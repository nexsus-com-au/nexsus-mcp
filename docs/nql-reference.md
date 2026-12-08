## Nexsus NQL reference

Page: https://www.nexsus.com.au/docs/reference/grammar.html

Read from the service on 16 November 2026: DESCRIBE grammar listed 32 statement kinds, 71 clause forms, 83 keywords, 21 operators, 6 pseudo-columns and 18 worked examples. This page also lists the 6 statement kinds DESCRIBE grammar does not list yet, and leaves out 9 notes the service gives only inside a workspace.

### ABANDON_CLOSE

Tool: `nexsus_govern`

```
ABANDON CLOSE close_code REASON text
```

### ADVANCE_CLOSE

Tool: `nexsus_govern`

```
ADVANCE CLOSE close_code TO state [ REPAIR REASON text ]
```

### ALTER_FIELD

Tool: `nexsus_evolve`

```
ALTER FIELD field_ref property_assignment ( <,> property_assignment )* [ EXPECT VERSION integer ]
```

Clause forms:

- `RENAME_TO`: `RENAME TO name_literal`
- `SET_TYPE`: `SET TYPE type_token`
- `SET_REQUIRED`: `SET REQUIRED bool_literal`
- `SET_INDEXED`: `SET INDEXED bool_literal`
- `SET_DISPLAY_ORDER`: `SET DISPLAY ORDER integer_literal`
- `SET_TARGET_MODEL`: `SET TARGET MODEL model_ref`
- `SET_PURPOSE`: `SET PURPOSE string_literal`
- `SET_ALLOWED_VALUES`: `SET ALLOWED VALUES ( <(> scalar_literal ( <,> scalar_literal )* <)> | NULL )`
- `SET_INTENT`: `SET INTENT intent_literal`
- `SET_RELATIONSHIP_INTENT`: `SET RELATIONSHIP INTENT token`

### ALTER_FLOOR

Tool: `nexsus_evolve`

```
ALTER FLOOR floor ( SET PURPOSE text | RENAME TO floor )
```

Clause forms:

- `SET_PURPOSE`: `SET PURPOSE text`
- `RENAME_TO`: `RENAME TO floor`

### ALTER_MODEL

Tool: `nexsus_evolve`

```
ALTER MODEL model ( ADD COLUMN field ( TEXT | NUMBER | DATE | BOOLEAN ) [ NOT NULL ] | ADD COLUMN field REFERENCES model | SET PURPOSE text | RENAME TO name )
```

Clause forms:

- `ADD_COLUMN`: `ADD COLUMN field TYPE type`
- `SET_PURPOSE`: `SET PURPOSE text`

### ARCHIVE

Tool: `nexsus_write`

```
ARCHIVE FROM model WHERE predicate [ CASCADE ] [ EXPECT REACH fingerprint ]
```

Clause forms:

- `CASCADE`: `CASCADE (acknowledgment of the identical reach)`
- `EXPECT_REACH`: `EXPECT REACH value`

### ARCHIVE_FIELD

Tool: `nexsus_evolve`

```
ARCHIVE FIELD field_ref [ EXPECT VERSION integer ]
```

### ARCHIVE_MODEL

Tool: `nexsus_evolve`

```
ARCHIVE MODEL model
```

### CLOSE

Tool: `nexsus_govern`

```
CLOSE operation AT instant
```

### CREATE_FLOOR

Tool: `nexsus_evolve`

```
CREATE FLOOR floor [ PARENT floor ] [ PURPOSE text ]
```

Clause forms:

- `PARENT`: `PARENT floor`
- `PURPOSE`: `PURPOSE text`

### CREATE_MODEL

Tool: `nexsus_evolve`

```
CREATE MODEL model [ PURPOSE text ] [ IN FLOOR floor ] ( field type [ NOT NULL ] | field REFERENCES model ( <,> ... )* ) [ IN FLOOR floor ]
```

### DESCRIBE

Tool: `nexsus_reference`

```
DESCRIBE grammar
```

### GRANT_RELATION

Tool: `nexsus_govern`

```
GRANT WRITE ON RELATION relation
```

### HISTORY

Tool: `nexsus_query`

```
SELECT * FROM HISTORY(chain) [ AS OF bound | BETWEEN bound AND bound ] [ SINCE HORIZON ] [ DIRECTION ASC | DESC ] [ LIMIT integer ] [ AFTER code ]
```

### INSERT

Tool: `nexsus_write`

```
INSERT INTO model (field) VALUES (value)
```

### LINK

Tool: `nexsus_write`

```
LINK RELATIONSHIP kind ON source TO target
```

### MOVE_FLOOR

Tool: `nexsus_evolve`

```
MOVE FLOOR floor UNDER floor
```

Clause forms:

- `UNDER`: `UNDER floor`

### MOVE_MODEL

Tool: `nexsus_evolve`

```
MOVE MODEL model TO FLOOR floor
```

### OPEN_CLOSE

Tool: `nexsus_govern`

```
OPEN CLOSE ON scope CUT instant GRACE integer DAYS PURPOSE text
```

### PREVIEW_ALTER_FIELD

Tool: `nexsus_query`

```
PREVIEW ALTER FIELD field_ref property_assignment ( <,> property_assignment )*
```

Clause forms:

- `RENAME_TO`: `RENAME TO name_literal`
- `SET_TYPE`: `SET TYPE type_token`
- `SET_REQUIRED`: `SET REQUIRED bool_literal`
- `SET_INDEXED`: `SET INDEXED bool_literal`
- `SET_DISPLAY_ORDER`: `SET DISPLAY ORDER integer_literal`
- `SET_TARGET_MODEL`: `SET TARGET MODEL model_ref`
- `SET_PURPOSE`: `SET PURPOSE string_literal`
- `SET_ALLOWED_VALUES`: `SET ALLOWED VALUES ( <(> scalar_literal ( <,> scalar_literal )* <)> | NULL )`
- `SET_INTENT`: `SET INTENT intent_literal`

### PREVIEW_ARCHIVE

Tool: `nexsus_query`

```
PREVIEW ARCHIVE FROM model WHERE predicate [ CASCADE ] [ EXPECT REACH fingerprint ] [ DEPTH integer ] [ LIMIT integer ]
```

Previews: `ARCHIVE`

Clause forms:

- `CASCADE`: `CASCADE (acknowledgment of the identical reach)`
- `EXPECT_REACH`: `EXPECT REACH value`
- `DEPTH`: `DEPTH value`
- `LIMIT`: `LIMIT value`

### PREVIEW_ARCHIVE_MODEL

Tool: `nexsus_query`

```
PREVIEW ARCHIVE MODEL model
```

Previews: `ARCHIVE_MODEL`

### PREVIEW_CLOSE

Tool: `nexsus_query`

```
PREVIEW CLOSE close_code
```

Previews: `ADVANCE_CLOSE`

### PREVIEW_REASSIGN

Tool: `nexsus_query`

```
PREVIEW REASSIGN reassign_body
```

Previews: `REASSIGN`

Clause forms:

- `FIELD_ADDRESSED`: `field addressed relationship population TO target`
- `RELATIONSHIP_ADDRESSED`: `relationship addressed relationship population TO target`
- `EDGE_ADDRESSED`: `edge addressed relationship population TO target`
- `OUTBOUND_SET`: `outbound set relationship population TO target`
- `INBOUND_SET`: `inbound set relationship population TO target`

### PREVIEW_RESTORE

Tool: `nexsus_query`

```
PREVIEW RESTORE FROM model WHERE predicate [ CASCADE ] [ STRICT ] [ EXPECT REACH fingerprint ] [ DEPTH integer ] [ LIMIT integer ]
```

Previews: `RESTORE`

Clause forms:

- `CASCADE`: `CASCADE (acknowledgment of the identical reach)`
- `EXPECT_REACH`: `EXPECT REACH value`
- `STRICT`: `STRICT value`
- `DEPTH`: `DEPTH value`
- `LIMIT`: `LIMIT value`

### PREVIEW_RESTORE_FIELD

Tool: `nexsus_query`

```
PREVIEW RESTORE FIELD field_ref ( <,> property_assignment )*
```

Clause forms:

- `RENAME_TO`: `RENAME TO name_literal`
- `SET_TYPE`: `SET TYPE type_token`
- `SET_REQUIRED`: `SET REQUIRED bool_literal`
- `SET_INDEXED`: `SET INDEXED bool_literal`
- `SET_DISPLAY_ORDER`: `SET DISPLAY ORDER integer_literal`
- `SET_TARGET_MODEL`: `SET TARGET MODEL model_ref`
- `SET_PURPOSE`: `SET PURPOSE string_literal`
- `SET_ALLOWED_VALUES`: `SET ALLOWED VALUES ( <(> scalar_literal ( <,> scalar_literal )* <)> | NULL )`
- `SET_INTENT`: `SET INTENT intent_literal`

### REASSIGN

Tool: `nexsus_write`

```
REASSIGN reassign_body
```

Clause forms:

- `FIELD_ADDRESSED`: `field addressed relationship population TO target`
- `RELATIONSHIP_ADDRESSED`: `relationship addressed relationship population TO target`
- `EDGE_ADDRESSED`: `edge addressed relationship population TO target`
- `OUTBOUND_SET`: `outbound set relationship population TO target`
- `INBOUND_SET`: `inbound set relationship population TO target`

### RESTORE

Tool: `nexsus_write`

```
RESTORE FROM model WHERE predicate [ CASCADE ] [ STRICT ] [ EXPECT REACH fingerprint ]
```

Clause forms:

- `CASCADE`: `CASCADE (acknowledgment of the identical reach)`
- `EXPECT_REACH`: `EXPECT REACH value`
- `STRICT`: `STRICT value`

### RESTORE_FIELD

Tool: `nexsus_evolve`

```
RESTORE FIELD field_ref ( <,> property_assignment )* [ EXPECT VERSION integer ]
```

Clause forms:

- `RENAME_TO`: `RENAME TO name_literal`
- `SET_TYPE`: `SET TYPE type_token`
- `SET_REQUIRED`: `SET REQUIRED bool_literal`
- `SET_INDEXED`: `SET INDEXED bool_literal`
- `SET_DISPLAY_ORDER`: `SET DISPLAY ORDER integer_literal`
- `SET_TARGET_MODEL`: `SET TARGET MODEL model_ref`
- `SET_PURPOSE`: `SET PURPOSE string_literal`
- `SET_ALLOWED_VALUES`: `SET ALLOWED VALUES ( <(> scalar_literal ( <,> scalar_literal )* <)> | NULL )`
- `SET_INTENT`: `SET INTENT intent_literal`

### RESTORE_MODEL

Tool: `nexsus_evolve`

```
RESTORE MODEL model
```

### REVOKE_RELATION

Tool: `nexsus_govern`

```
REVOKE WRITE ON RELATION relation
```

### SELECT

Tool: `nexsus_query`

```
SELECT * | column [, column] FROM model [ WHERE predicate ] [ ORDER BY field [ ASC | DESC ] [, field [ ASC | DESC ]] ] [ LIMIT n [ OFFSET m ] ]
```

Clause forms:

- `SCHEMA_AS_OF`: `FOR SYSTEM_VERSION AS OF instant`
- `AGGREGATE`: `COUNT | SUM | AVG | MIN | MAX ( payload_column ) [ GROUP BY payload_column ] [ HAVING aggregate_predicate ]`
- `CHANGES_WINDOW`: `SELECT * FROM CHANGES(model) SINCE instant [ UNTIL instant ] [ LIMIT integer ]`

### SHOW_CLOSE

Tool: `nexsus_govern`

```
SHOW CLOSE [ close_code ]
```

### SHOW_FIELDS

Tool: `nexsus_query`

```
SHOW FIELDS [ FROM | IN ] model
```

### SHOW_GRANTS

Tool: `nexsus_govern`

```
SHOW GRANTS
```

### SHOW_MODELS

Tool: `nexsus_query`

```
SHOW MODELS [ LIMIT n [ OFFSET m ] ]
```

### UNLINK

Tool: `nexsus_write`

```
UNLINK EDGE edge_chain
```

### UPDATE

Tool: `nexsus_write`

```
UPDATE record_coordinate SET field = literal
```

### Keywords

Reserved: `ADD`, `ALTER`, `ARCHIVE`, `CASCADE`, `COLUMN`, `FLOOR`, `FLOORS`, `FROM`, `INSERT`, `INTO`, `MODEL`, `ORDER`, `RESTORE`, `SELECT`, `SET`, `TO`, `VALUES`, `VERSION`

Soft: `ABANDON`, `ADVANCE`, `AFTER`, `ALLOWED`, `AS`, `ASC`, `AT`, `AVG`, `AXES`, `BETWEEN`, `BY`, `CHANGES`, `CLOSE`, `COUNT`, `CUT`, `DAYS`, `DEPTH`, `DESC`, `DIRECTION`, `DISPLAY`, `EDGE`, `EXPECT`, `FIELD`, `FOR`, `GRACE`, `GRAMMAR`, `GROUP`, `HAVING`, `HISTORY`, `HORIZON`, `IN`, `INBOUND`, `INDEXED`, `INTENT`, `INVARIANTS`, `LIKE`, `LIMIT`, `LINK`, `MAX`, `MIN`, `NOT`, `OF`, `OFFSET`, `OPEN`, `PAPERS`, `PREVIEW`, `REACH`, `REASON`, `REASSIGN`, `REFERENCES`, `REFUSALS`, `RELATIONSHIP`, `RENAME`, `REPAIR`, `REQUIRED`, `SINCE`, `STRICT`, `SUM`, `SYSTEM_VERSION`, `TARGET`, `TYPE`, `UNLINK`, `UNTIL`, `VIOLATIONS`, `WORKSPACE`

### Operators

- `=`: Equal to the value.
- `<>`: Not equal to the value.
- `!=`: Not equal to the value, the same as <>.
- `<`: Less than the value.
- `<=`: Less than or equal to the value.
- `>`: Greater than the value.
- `>=`: Greater than or equal to the value.
- `LIKE`: Matches a text pattern, case-blind; % stands for any run of characters and _ for one.
- `NOT LIKE`: Does not match the text pattern.
- `IN`: Equal to one of the listed values.
- `NOT IN`: Equal to none of the listed values.
- `BETWEEN`: Between the two values, both included.
- `NOT BETWEEN`: Outside the two values.
- `IS NULL`: The field has no value.
- `IS NOT NULL`: The field has a value.
- `AND`: Both conditions hold.
- `OR`: Either condition holds.
- `NOT`: The condition does not hold.
- `LINKED TO`: The record is linked to the given record, through any relationship or the one named after VIA, within DEPTH steps.
- `ABOUT`: Ranks the rows by meaning: ABOUT '<text>' keeps the rows whose meaning is close to the text, best first, with their relevance; one per read, FROM <model> or FROM WORKSPACE() (every content model, five rows unless LIMIT); the reply names the threshold used and what was held back.
- `NEAREST TO`: Ranks the rows by meaning against a record: NEAREST TO <code> uses that record's stored meaning, the record itself first when it is a row of the read; one per read, FROM <model> or FROM WORKSPACE().

### Pseudo-columns

- `code`: The 40-digit code of the record version a row serves; WHERE code = <code> reads one record.
- `nexsus_code`: Another name for code.
- `version`: The version number of the record version a row serves; it filters and sorts.
- `valid_from`: The instant the record version a row serves was written; it filters by instant or by whole UTC day and sorts.
- `meaning_line`: The sentence the record version a row serves carries, composed when it was written; it filters as text (=, <>, LIKE, IN) and sorts, and it is withheld when the read masks any value of the row.
- `relevance`: The similarity of a row to the search, 0 to 1, served on a ranked read only (WHERE ABOUT or NEAREST TO); filtered by relevance >= <x> alone, which replaces the default threshold for that read.

### Worked examples

- select, `nexsus_query`: `SELECT * FROM example_items LIMIT 10` answered
- select, `nexsus_query`: `SELECT label, amount FROM example_items ORDER BY amount DESC` answered
- writes, `nexsus_write`: `INSERT INTO example_items (label, amount) VALUES ('first', 10)` answered
- writes, `nexsus_write`: `DELETE FROM example_items WHERE label = 'first'` answered
- filters, `nexsus_query`: `SELECT * FROM example_items WHERE amount > 5 AND label LIKE 'f%'` answered
- filters, `nexsus_query`: `SELECT * FROM example_items WHERE amount BETWEEN 1 AND 100 AND label IS NOT NULL` answered
- semantic, `nexsus_query`: `SELECT relevance FROM example_items` refused: `PSEUDO_COLUMN_NOT_SERVED`
- semantic, `nexsus_query`: `SELECT label, relevance FROM example_items WHERE ABOUT 'first item' AND relevance >= 0.3` answered
- semantic, `nexsus_query`: `SELECT label, relevance FROM example_items WHERE NEAREST TO <code>` refused: `NEAREST_SEED_NOT_SEARCHABLE`
- semantic, `nexsus_query`: `SELECT * FROM WORKSPACE() WHERE ABOUT 'first item' LIMIT 5` answered
- temporal, `nexsus_query`: `SELECT code, version, valid_from FROM example_items WHERE valid_from >= '2026-01-01'` answered
- temporal, `nexsus_query`: `SELECT * FROM CHANGES() LIMIT 5` answered
- analytics, `nexsus_query`: `SELECT COUNT(*) FROM example_items` answered
- analytics, `nexsus_query`: `SELECT label, SUM(amount) AS total FROM example_items GROUP BY label` answered
- refusals, `nexsus_query`: `SELECT colour FROM example_items` refused: `UNKNOWN_FIELD_NAME`
- refusals, `nexsus_write`: `SELECT * FROM example_items` refused: `WRONG_VERB`
- govern, `nexsus_govern`: `SHOW GRANTS` answered
- govern, `nexsus_reference`: `DESCRIBE govern` answered
