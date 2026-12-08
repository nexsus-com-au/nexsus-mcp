## Refusals reference

Page: https://www.nexsus.com.au/docs/reference/refusals.html

Read from the service on 16 November 2026: DESCRIBE refusals listed 229 refusal classes; this page shows 228 of them. The other one is described only inside a workspace.

### AGGREGATE_FIELD_TYPE

What it means: This total was refused: that kind of calculation cannot be made on the kind of information that field holds.

What to do: Count that field instead, or choose a number field for a sum, average or other calculation.

For example:

```
SELECT SUM(<char field>) FROM <model>
```

### AGGREGATE_POPULATION_UNSUPPORTED

What it means: This aggregate population is not admitted. PREVIEW owns bounded fan-in counts.

What to do: Use the generated remedy statements in order.

For example:

```
SELECT COUNT(*) FROM LINKED_TO(record)
```

### AMBIGUOUS_RELATIONSHIP

What it means: Ambiguous relationship.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN RELATIONSHIP test ON <code> TO <code>
```

### APPEND_ONLY

What it means: This was not done: saved history cannot be changed or removed.

What to do: Make the change as a new write instead.

### ARCHIVE_WITHOUT_ACT

What it means: This was not done: records are archived only through the archive statement.

What to do: Use ARCHIVE to archive the record.

### ARMS_MUTUALLY_EXCLUSIVE

What it means: Supply only one arm from this exclusive group.

For example:

```
ALTER MODEL fields SET PURPOSE 'a', ADD COLUMN x TYPE char
```

### ARM_REPEATED

What it means: Supply each arm once.

For example:

```
ALTER MODEL fields SET PURPOSE 'a', SET PURPOSE 'b'
```

### ARM_REQUIRED

What it means: Supply an admitted arm.

For example:

```
ALTER MODEL fields
```

### AUTHORSHIP_UNRESOLVED

What it means: This was not done: the workspace could not tell who made this change.

What to do: Ask the workspace operator to retry with a recognised key.

### BASE_INVALID

What it means: This was not done: the change was based on an out-of-date copy of the record.

What to do: Read the record again and repeat the change.

### BASE_REQUIRED

What it means: This was not done: the change did not say which saved copy of the record it updates.

What to do: Read the record again and repeat the change.

### BASE_UNKNOWN

What it means: This was not done: the record named as the starting point does not exist.

What to do: Check the record code and try again.

### CALC_PAIRING

What it means: Release the projection when leaving its format group.

### CALC_POOL_EXHAUSTED

What it means: Clean the residue or release a claimed projection.

For example:

```
ALTER FIELD fields.type SET TYPE int
```

### CALL_TIMEOUT

What it means: This took too long and was stopped, so nothing was changed.

What to do: Ask for less at once - fewer rows or a narrower filter - and try again.

### CASCADE_BOUND_EXCEEDED

What it means: Cascade bound exceeded.

What to do: Use the generated remedy statements in order.

For example:

```
ARCHIVE FROM fields WHERE code = <code> CASCADE
```

### CASCADE_BOUND_RAISE_REFUSED

What it means: This was not done: the reach of this change cannot be widened.

What to do: Run it with the standard limits or smaller ones.

### CASCADE_DEPTH_EXCEEDED

What it means: This was not done: archiving this would reach too many linked records at once.

What to do: Preview the archive and archive the linked records in smaller steps.

### CASCADE_MEMBER_UNSETTLEABLE

What it means: This was not done: one of the linked records cannot be archived right now.

What to do: Preview the archive to see the linked records and deal with that one first.

### CASCADE_NOT_ON_MODEL

What it means: Cascade not on model.

What to do: Use the generated remedy statements in order.

For example:

```
ARCHIVE MODEL fields CASCADE
```

### CASCADE_REACH_ACK_REQUIRED

What it means: This was not done: archiving this record would also archive linked records.

What to do: Preview the archive, then repeat it with the confirmation it gives you.

### CASCADE_REACH_EXCEEDS_SUBJECT

What it means: The inbound reach includes active records outside the subject set.

What to do: Use the generated remedy statements in order.

For example:

```
ARCHIVE FROM fields WHERE code = <code>
```

### CHECK_UNAVAILABLE

What it means: The service cannot check its data right now.

What to do: Tell the workspace operator.

### CLOSE_ALREADY_OPEN

What it means: This clean-up was not started: another clean-up of this workspace is still under way.

What to do: Finish or cancel the clean-up already under way, then start this one.

For example:

```
OPEN CLOSE ON WORKSPACE CUT '2026-01-01T00:00:00+00:00' PURPOSE 'second close'
```

### CLOSE_CONSERVATION_MISMATCH

What it means: Close conservation mismatch.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'artifact-verified'
```

### CLOSE_GRACE_NOT_ELAPSED

What it means: Close grace not elapsed.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'removed'
```

### CLOSE_ILLEGAL_TRANSITION

What it means: Close illegal transition.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'removed'
```

### CLOSE_NOT_AUTHORISED

What it means: The close operation has no live authorization window.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
CLOSE 'absent-operation' AT '2026-01-01'
```

### CLOSE_NOT_AUTHORIZED

What it means: Close not authorized.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'artifact-verified'
```

### CLOSE_REFUSED

What it means: Close refused.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
CLOSE 'test-operation' AT '2026-01-01'
```

### CLOSE_SCOPE_FORBIDDEN

What it means: This operation was not applied because its CLOSE scope contains protected machinery.

What to do: Exclude the protected model or chain from the requested scope.

### CLOSE_WINDOW_REQUIRED

What it means: This operation was not applied. A live human-opened window is required.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'artifact-verified'
```

### CLOSE_WITNESS_NOT_GREEN

What it means: Close witness not green.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'witnessed'
```

### CODE_MALFORMED

What it means: This was not done: a record code in the request is not well formed.

What to do: Copy the record code exactly as a read returned it.

### CODE_REQUIRED_FOR_VERSION_FORM

What it means: Choose a record before selecting an earlier revision.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM fields FOR SYSTEM_VERSION AS OF 2
```

### COHORT_STAMP_FORGED

What it means: This was not done: the request set a value only the system may set.

What to do: Remove that value and try again.

### CREDENTIAL_TAKEN

What it means: This was not done: this key is already in use.

What to do: Ask the workspace operator for a new key.

### CREDENTIAL_UNKNOWN

What it means: This connection is not signed in with a key the service knows, so nothing was run.

What to do: Connect again and sign in, or use an active API key.

### DECODE_UNKNOWN_TYPE

What it means: This was not done: the code does not name any kind of record this workspace keeps.

What to do: Copy the record code exactly as a read returned it.

### DEPTH_NOT_ON_ACT

What it means: Depth not on act.

What to do: Use the generated remedy statements in order.

For example:

```
ARCHIVE FROM fields WHERE code = <code> DEPTH 1
```

### DERIVED_DEFAULT_NAME

What it means: This was not saved: that name is kept for the models that are in no folder.

What to do: Choose another name.

For example:

```
CREATE FLOOR 'unfiled'
```

### EMBEDDING_UNAVAILABLE

What it means: This search was refused: searching by meaning is not available right now.

What to do: Try again shortly, or search for exact words in a field instead.

For example:

```
SELECT * FROM <model> WHERE ABOUT 'a'
```

### ENDPOINT_CHAIN_SETTLED

What it means: This was not done: one end of the link is archived.

What to do: Restore that record first, or link a current one.

### ENDPOINT_CHAIN_UNKNOWN

What it means: This was not done: one end of the link does not exist.

What to do: Check both record codes and try again.

### ENGINE_BUSY

What it means: The service is busy with other requests right now, so this one was not run.

What to do: Send it again in a moment; nothing was changed.

### FD36_MANIFEST_CONFLICT

What it means: This was not done: the workspace set-up is inconsistent.

What to do: Ask the workspace operator to check the installation.

### FD36_MANIFEST_WRITER_REQUIRED

What it means: This was not done: only the system may change this part of the workspace set-up.

What to do: Ask the workspace operator to check the installation.

### FIELDS_AGG_SCOPE

What it means: This total was refused: the only total given over a field list is the number of fields.

What to do: Count the fields instead, or list them.

For example:

```
SELECT SUM(field_position) FROM FIELDS(<model>)
```

### FIELDS_PSEUDO_COLUMN

What it means: This search was refused: the field list does not give that column.

What to do: Ask for the field coordinate, at, instead.

For example:

```
SELECT code FROM FIELDS(<model>)
```

### FIELDS_TEMPORAL_BETWEEN

What it means: This search was refused: the field list is given at one moment, not across a period.

What to do: Ask for the field list at one moment, or for the changes over the period.

For example:

```
SELECT * FROM FIELDS(<model>) FOR SYSTEM_VERSION BETWEEN '2026-01-01' AND '2026-02-01'
```

### FIELDS_VECTOR_SCOPE

What it means: This search was refused: the field list cannot be searched by meaning.

What to do: Filter the field list by name instead.

For example:

```
SELECT * FROM FIELDS(<model>) WHERE ABOUT 'price'
```

### FIELD_HAS_LIVE_VALUES

What it means: Active records still contain values for this field.

What to do: Move the values or archive those records first.

For example:

```
ARCHIVE FIELD fields.type
```

### FIELD_HEAD_UNIQUE

What it means: This was not done: the model already has a field with that name.

What to do: Choose another field name.

### FIELD_MODEL_CLOSURE

What it means: Address the field through its owning model.

For example:

```
ALTER FIELD fields.<code> SET PURPOSE 'x'
```

### FIELD_NAME_TAKEN

What it means: Choose an unused field name.

For example:

```
ALTER FIELD fields.type RENAME TO 'required'
```

### FIELD_RETIRED

What it means: Restore the field before changing its properties.

For example:

```
ALTER FIELD fields.type SET PURPOSE 'x'
```

### FIELD_SPEC_INCOMPLETE

What it means: This was not saved: a field is missing what kind of information it holds.

What to do: Say for every field whether it holds text, a number, a date or yes/no.

For example:

```
CREATE MODEL b7_example (title)
```

### FLOORS_SHAPE_UNSUPPORTED

What it means: This search was refused: the folder list is read as it is now, with filters and sorting only.

What to do: Ask for the folder list without that clause.

For example:

```
SELECT COUNT(*) FROM FLOORS()
```

### FLOOR_AUTOMATION_ABSENT

What it means: This operation was not applied because its gate requirements were not satisfied.

What to do: Review the operation permissions and current gate status.

### FLOOR_NAME_TAKEN

What it means: This was not saved: a folder with that name already exists.

What to do: Choose another name.

For example:

```
CREATE FLOOR 'Main'
```

### FLOOR_SOURCE_INVALID

What it means: This was not done: the arrangement of models in this workspace is not valid.

What to do: Ask the workspace operator to check how the models are arranged.

### FLOOR_STRUCTURE_INVALID

What it means: This was not done: the arrangement of models in this workspace is not valid.

What to do: Ask the workspace operator to check how the models are arranged.

### FLOOR_TREE_CYCLE

What it means: This was not saved: a folder cannot go inside itself.

What to do: Choose a folder outside this one.

For example:

```
MOVE FLOOR 'Main' UNDER 'Main'
```

### FLOOR_TREE_DEPTH_EXCEEDED

What it means: This was not saved: folders cannot be nested that deeply.

What to do: Choose a folder nearer the top.

For example:

```
CREATE FLOOR 'deep' PARENT '<a floor at the ceiling>'
```

### FLOOR_UNKNOWN

What it means: This was not saved: there is no folder with that name.

What to do: Choose one of the existing folders, or create the folder first.

For example:

```
ALTER FLOOR 'No such floor' SET PURPOSE 'x'
```

### GATE_NOT_ARMED

What it means: This operation was not applied: relation locks are not switched on in this workspace.

What to do: Ask the workspace operator whether relation locks should be switched on.

### GATE_SECRET_ABSENT

What it means: This was not done: the workspace is not ready to accept keys yet.

What to do: Ask the workspace operator to finish setting it up.

### GATE_WINDOW_REQUIRED

What it means: This operation was not applied: this change is locked and needs a person to approve it first.

What to do: Try again once this kind of change has been approved for this connection.

### GENESIS_NOT_BARE

What it means: This was not done: the workspace has already been set up.

What to do: Nothing more is needed to set it up.

### GOVERNANCE_CONTEXT_INVALID

What it means: This was not done: the permissions for this request could not be confirmed.

What to do: Try again; if it repeats, ask the workspace operator.

### GOVERNANCE_ISOLATION_REQUIRED

What it means: This was not done: the request ran in a mode the workspace does not accept for it.

What to do: Try again.

### GOVERNANCE_NOT_SEEDED

What it means: This was not done: the workspace is not fully set up yet.

What to do: Ask the workspace operator to finish setting it up.

### GOVERNANCE_REFUSED

What it means: This connection is not allowed to make this change, so nothing was changed.

What to do: Ask the workspace operator for access, or use a connection that has it.

### GOVERNANCE_SCOPE_CHANGED

What it means: This was not done: other changes happened at the same moment.

What to do: Try again.

### GOVERNANCE_SECRET_ABSENT

What it means: This was not done: the workspace is not fully set up yet.

What to do: Ask the workspace operator to finish setting it up.

### GOVERNANCE_WOULD_BE_UNRECOVERABLE

What it means: This was not done: it would lock everyone out of the workspace.

What to do: Keep at least one active key holder.

### GROUP_LABEL_HIDDEN

What it means: This total cannot be grouped by that field, because some of the records it counts keep that field hidden from you.

What to do: Ask for the total without grouping by that field, or group by a field you can see on every record.

### HISTORY_TRUNCATED

What it means: The retained history is incomplete; acknowledge the retention horizon.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM HISTORY(<code>)
```

### HORIZON_AMBIGUOUS

What it means: The retention declarations disagree.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM fields FOR SYSTEM_VERSION AS OF '2026-01-01'
```

### HORIZON_BELOW

What it means: The requested instant precedes the declared retention horizon.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM fields FOR SYSTEM_VERSION AS OF '1900-01-01'
```

### HORIZON_IMMUTABLE

What it means: Horizon immutable.

What to do: Use the declared earliest answerable date or request authorization.

### HORIZON_OBLIGATION_VIOLATED

What it means: Horizon obligation violated.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM HISTORY(<code>)
```

### HORIZON_OVERDECLARED

What it means: This operation was not applied because the horizon advancement has no corresponding measured history loss.

What to do: Reconcile the declaration with the actual atomic removal effects.

### HORIZON_RETROGRADE

What it means: This operation was not applied because the offered horizon precedes the recorded horizon.

What to do: Use a horizon that does not precede the recorded boundary.

### HORIZON_SCOPE_DUPLICATE

What it means: This operation was not applied because the model has more than one horizon declaration.

What to do: Resolve the conflicting horizon declarations through the governed repair path.

### HORIZON_UNDECLARED

What it means: The retention declaration is absent.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM fields FOR SYSTEM_VERSION AS OF '2026-01-01'
```

### HORIZON_UNREADABLE

What it means: This operation was not applied because the history boundary could not be measured.

What to do: Restore access to a valid horizon declaration before retrying.

### HYPER_EDGE_REFUSED

What it means: This was not done: a link can only join two records, not another link.

What to do: Link the records themselves.

### IDENTITY_IS_NOT_A_PROPERTY

What it means: Use display order to change field ordering.

For example:

```
ALTER FIELD fields.type SET POSITION 1
```

### INDEX_DDL_REFUSED

What it means: The stored field head does not authorize this index operation.

What to do: Read the current field and retry the declared change.

### INVALID_PARAMS

What it means: The request is missing a part it needs, or a part is in the wrong form.

What to do: Send the tool name and the statement as text.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"nexsus_query","arguments":{}}}
```

### KIND_DECLARATION_INVALID

What it means: This was not done: the kind of link named is not a valid one.

What to do: Use one of the relationships the reference pages list.

### KIND_DECLARATION_UNAVAILABLE

What it means: This was not done: the kind of link named is no longer available.

What to do: Use one of the relationships the reference pages list.

### KIND_PROPERTY_INVALID

What it means: This was not done: the link does not fit the rules of its kind.

What to do: Check the relationship in the reference pages and try again.

### KIND_PROPERTY_PROVIDER_NONCONFORMING

What it means: This was not done: the workspace set-up is inconsistent.

What to do: Ask the workspace operator to check the installation.

### KIND_PROPERTY_SOURCE_INVALID

What it means: This was not done: the workspace set-up is inconsistent.

What to do: Ask the workspace operator to check the installation.

### KIND_SOURCE_INVALID

What it means: This was not done: the workspace set-up is inconsistent.

What to do: Ask the workspace operator to check the installation.

### LIFECYCLE_CALLER_UNAUTHORIZED

What it means: This was not done: this key is not allowed to do that.

What to do: Ask the workspace operator.

### LIMITATION_SCOPE_DISAGREES

What it means: This was not done: the workspace set-up is inconsistent.

What to do: Ask the workspace operator to check the installation.

### LINE_CONTRADICTS_RECORD

What it means: This was not saved: the sentence you wrote mentions a number or date that the record itself does not have.

What to do: Change the sentence so its numbers and dates match the record, or leave the sentence out.

### LITERAL_TYPE_MISMATCH

What it means: This search was refused: a value in it does not match the kind of information that field holds.

What to do: Check the value against the field, for example a number for a number field or a date written YYYY-MM-DD.

For example:

```
SELECT * FROM <model> WHERE <int field> = 'abc'
```

### LOCK_ORDER_RESTART

What it means: This was not done: other changes happened at the same moment.

What to do: Try again.

### MACHINERY_IMMUTABLE

What it means: This was not done: this part of the workspace cannot be changed.

What to do: Change your own models instead.

### MIGRATION_UNDECIDABLE

What it means: This was not done: this item cannot be moved automatically.

What to do: Ask the workspace operator.

### MODEL_ARCHIVED

What it means: Model archived.

What to do: Use the generated remedy statements in order.

For example:

```
INSERT INTO fields (type) VALUES ('x')
```

### MODEL_CLASS_NOT_WRITABLE

What it means: This model category does not admit field evolution.

For example:

```
ALTER FIELD v7_refusal.errcode SET PURPOSE 'x'
```

### MODEL_HAS_LIVE_RECORDS

What it means: Model has live records.

What to do: Use the generated remedy statements in order.

For example:

```
ARCHIVE MODEL fields
```

### MODEL_NAME_TAKEN

What it means: This was not saved: that model name is already taken.

What to do: Choose another name.

For example:

```
CREATE MODEL fields (label text)
```

### MODEL_NOT_UNIQUE

What it means: This was not done: more than one place has that name.

What to do: Ask an operator which one you mean, then use its exact reference.

For example:

```
SELECT * FROM <a name two models share>
```

### MODEL_UNKNOWN

What it means: This was not found: there is no model with that name.

What to do: Check the name and try again.

For example:

```
SHOW FIELDS no_such_model
```

### MULTIPLE_TEMPORAL_POINTS

What it means: Multiple temporal points.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM fields FOR SYSTEM_VERSION AS OF '2026-01-01' FOR SYSTEM_VERSION AS OF '2026-01-02'
```

### NEAREST_SEED_NOT_SEARCHABLE

What it means: This search was refused: the record you started from cannot be used to find similar records.

What to do: Start from another record, or search by words instead.

For example:

```
SELECT * FROM <model> WHERE NEAREST TO <code>
```

### NOT_FOUND

What it means: Not found.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM HISTORY(<code>)
```

### NO_CHANGE

What it means: Supply a changed property.

For example:

```
ALTER FIELD fields.type SET PURPOSE 'type'
```

### NO_FIELDS

What it means: This was not saved: the model has no fields.

What to do: Add at least one field.

For example:

```
CREATE MODEL b7_example ()
```

### NO_SUCH_LINK

What it means: Nothing was unlinked: those two records are not linked that way.

What to do: Check the two records, their order and the relationship name, and try again.

For example:

```
UNLINK <code> FROM <code> VIA <relationship name>
```

### NO_SUCH_RELATIONSHIP

What it means: No such relationship.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN RELATIONSHIP absent ON <code> TO <code>
```

### ONE_FIELD_PER_STATEMENT

What it means: Issue one statement for each field in order.

For example:

```
ALTER FIELD fields.type SET PURPOSE 'x', fields.required SET PURPOSE 'x'
```

### ORIGIN_REFUSED

What it means: This request came from a web page this service does not accept, so nothing was run.

What to do: Connect from your app, or from a page this service accepts.

### OWNER_POOL_EXHAUSTED

What it means: This was not saved: this workspace cannot hold more models.

What to do: Contact the workspace operator.

For example:

```
CREATE MODEL b7_last (label TEXT)
```

### PAIR_LOCK_STEP

What it means: Pair lock step.

What to do: Use the generated remedy statements in order.

For example:

```
ADVANCE CLOSE <code> TO 'artifact-verified'
```

### PAPER_AGGREGATE_NOT_SERVED

What it means: This was not done: these reference pages cannot be counted or totalled.

What to do: Read the reference pages instead.

For example:

```
SELECT COUNT(*) FROM REFUSALS()
```

### PAPER_ARGUMENT_REQUIRED

What it means: This was not done: say which model you mean.

What to do: Name the model and ask again.

For example:

```
SELECT * FROM MODEL()
```

### PAPER_COLUMN_UNKNOWN

What it means: This was not done: the reference page has no column of that name.

What to do: Ask for one of the page's own columns, or read the whole page.

For example:

```
SELECT nosuch FROM PAPERS()
```

### PAPER_FILTER_NOT_SERVED

What it means: This was not done: the reference pages cannot be filtered this way.

What to do: Read the reference pages instead.

For example:

```
SELECT * FROM REFUSALS() WHERE class = 'PARSE'
```

### PAPER_SEARCH_NOT_SERVED

What it means: This was not done: the reference pages cannot be searched this way.

What to do: Read the reference pages instead.

For example:

```
SELECT * FROM REFUSALS() WHERE ABOUT 'stale writes'
```

### PARSE

What it means: Use the published field grammar.

For example:

```
ALTER FIELD
```

### PARTS_SHAPE_NOT_SERVED

What it means: This read was refused: a long value is read one text field of one record at a time.

What to do: Ask for one text field of one record, one part at a time.

For example:

```
SELECT * FROM PARTS()
```

### PAYLOAD_KEY_MALFORMED

What it means: This was not done: a field name in the request is not well formed.

What to do: Use the field names the model lists.

### PAYLOAD_KEY_NOT_DECLARED

What it means: This was not done: the request named a field the record does not have.

What to do: Use the fields the model lists.

### PAYLOAD_KEY_UNKNOWN_FIELD

What it means: This was not done: the request named a field the model does not have.

What to do: Use the fields the model lists.

### PIN_VERSION_UNKNOWN

What it means: The requested saved state does not exist.

What to do: Choose an available saved state, or clear the pin to follow later changes.

### POSITION_POOL_EXHAUSTED

What it means: This was not done: this model cannot hold any more records.

What to do: Ask the workspace operator.

### PREDECESSOR_UNKNOWN

What it means: This was not done: the change was based on a copy of the record that cannot be found.

What to do: Read the record again and repeat the change.

### PRINCIPAL_MODEL_UNKNOWN

What it means: This was not done: the workspace is not fully set up yet.

What to do: Ask the workspace operator to finish setting it up.

### PRINCIPAL_UNRESOLVED

What it means: This connection's key is not recognised in this workspace, so nothing was done.

What to do: Ask the workspace operator for a key to this workspace.

### PRIOR_COMPLIANCE_VIOLATION

What it means: Remediate the violating records as versions.

For example:

```
ALTER FIELD fields.type SET REQUIRED true
```

### PROPERTY_DOMAIN

What it means: Supply a value in the declared property domain.

For example:

```
ALTER FIELD fields.type SET REQUIRED 17
```

### PROPERTY_KEY_MISSING

What it means: This was not done: the description of the field is incomplete.

What to do: Give every required detail of the field.

### PROTOCOL_VERSION_UNSUPPORTED

What it means: This app asked to connect in a form this service does not speak yet, so nothing was run.

What to do: Connect again: your app will choose a form the service speaks.

### PROVENANCE_REFERENCE_NOT_REPOINTABLE

What it means: The relationship declares provenance; moving it would change the recorded assertion.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### PROXIMITY_INPUT_INVALID

What it means: This search was refused: the record to measure nearness from, or the number of results asked for, is not one it can use.

What to do: Use a full record code and a whole number of results.

For example:

```
SELECT * FROM <model> ORDER BY PROXIMITY TO 12345
```

### PROXIMITY_SHAPE_NOT_SERVED

What it means: This search was refused: nearness ordering cannot be combined with what else this search asks for.

What to do: Search one model, ordered by nearness alone, and leave out the other ordering or grouping.

For example:

```
SELECT * FROM <model> ORDER BY PROXIMITY TO <code> DESC
```

### PSEUDO_COLUMN_NOT_SERVED

What it means: This search was refused: it asks for a column this kind of search does not give, or a name that means two things here.

What to do: Search the way the message suggests, or put the field name in double quotes.

For example:

```
SELECT relevance FROM <model>
```

### RANKED_SHAPE_UNSUPPORTED

What it means: This search was refused: a search by meaning cannot be combined with what else this search asks for.

What to do: Search one place by meaning with a single search phrase, and leave out the other parts.

For example:

```
SELECT * FROM <model> WHERE ABOUT 'a' OR ABOUT 'b'
```

### REACH_CHANGED

What it means: The EXPECT REACH fingerprint does not match what this would archive now: the records changed since they were read, or the fingerprint was not read from a PREVIEW.

What to do: Run the PREVIEW in the remedy, read what it would archive, and send the statement again with the fingerprint that PREVIEW gives.

For example:

```
ARCHIVE FROM fields WHERE code = <code> CASCADE EXPECT REACH '<code>'
```

### REASSIGN_DUPLICATE

What it means: Nothing was changed: the same link was listed twice.

What to do: List each link once.

### REASSIGN_KIND_IMMUTABLE

What it means: An existing relationship chain cannot change its kind.

What to do: Unlink the old relationship, then link the intended kind.

### REASSIGN_NOT_REPOINTABLE

What it means: This relationship is declared not reassignable.

What to do: Keep this relationship, or unlink it before forming a replacement.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### REASSIGN_NO_CHANGE

What it means: Reassign no change.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### REASSIGN_SELF

What it means: This relationship kind does not allow a record to refer to itself.

What to do: Choose a different target allowed by the relationship kind.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### REASSIGN_SET_EMPTY

What it means: Nothing was changed: there was nothing to move.

What to do: Choose at least one link to move.

### REASSIGN_SET_PARTIAL

What it means: This was not done: some of the links could not be moved, so none were.

What to do: Check the links named and try again.

### REASSIGN_SINGLE_PARENT

What it means: This was not done: the record already has a parent of this kind.

What to do: Unlink the current parent first.

### REASSIGN_TARGET_MODEL_MISMATCH

What it means: This was not done: the new target is not a record of the right model.

What to do: Choose a record of the model the field points to.

### REASSIGN_TARGET_NOT_ACTIVE

What it means: This was not done: the new target is archived or does not exist.

What to do: Choose a current record.

### REASSIGN_WOULD_CYCLE

What it means: Reassign would cycle.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### RECORD_UNSETTLED

What it means: This was not done: the record still has live links.

What to do: Preview the archive to see the links, then archive them together.

### REFERENCE_ALREADY_SET

What it means: This was not done: this reference already points to a record.

What to do: Update the reference to change where it points.

### REFERENCE_REQUIRED_MISSING

What it means: This was not done: a required reference was left empty.

What to do: Give it a record to point to.

### REFUSAL_DECLARATION_INVALID

What it means: The refusal declaration violates its declared domain.

What to do: Complete the declaration using the refusal reference.

### REFUSAL_KEY_TAKEN

What it means: The refusal binding key already has a current declaration.

What to do: Use the existing declaration or append its next revision.

### REFUSAL_SCHEMA_INCOMPATIBLE

What it means: The facts schema changes an existing meaning.

What to do: Declare a new error identity for the changed facts.

### REGISTER_COUNT_CEILING

What it means: This was not done: this model is full.

What to do: Archive records you no longer need, or ask the workspace operator.

### RELATION_UNRESOLVED

What it means: This operation was not applied: that relationship name was not recognised.

What to do: Check the relationship name and try again.

For example:

```
GRANT WRITE ON RELATION no_such_relation
```

### REMOVAL_REFUSED

What it means: This operation was not applied because a removal requirement was not satisfied.

What to do: Review the failed removal requirement and its reported blockers.

### REPLY_TOO_LARGE

What it means: The answer is too long to send in one reply.

What to do: Ask for fewer rows at a time with LIMIT and OFFSET, then ask for the next page. One long record is read in parts: SELECT <field> FROM PARTS('<record code>'), one part at a time.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"nexsus_query","arguments":{"query":"SELECT * FROM fields"}}}
```

### REQUEST_ID_INVALID

What it means: The request could not be answered: its id is not text or a number.

What to do: Give the request a text or number id.

For example:

```
{"jsonrpc":"2.0","id":null,"method":"ping"}
```

### REQUEST_NOT_JSON

What it means: The request could not be read: its body is not valid JSON.

What to do: Send the request again as valid JSON.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"ping"
```

### REQUEST_NOT_OBJECT

What it means: The request could not be read: it is not a single request.

What to do: Send one request at a time.

For example:

```
[{"jsonrpc":"2.0","id":1,"method":"ping"}]
```

### REQUEST_TOO_LARGE

What it means: The request is too large to accept, so it was not read.

What to do: Send it again in smaller parts, over several calls.

### REQUIRED_ON_POPULATED_MODEL

What it means: This was not saved: that field cannot be required here while records exist.

What to do: Add the field as optional.

For example:

```
ALTER MODEL <model> ADD COLUMN extra TEXT NOT NULL
```

### RESERVED_FIELD_NAME

What it means: This was not saved: that field name is reserved.

What to do: Choose another field name.

For example:

```
CREATE MODEL b7_example (code text)
```

### RESTORE_BELOW_HORIZON

What it means: This was not done: part of what you asked to restore is older than the workspace keeps.

What to do: Restore only records from after the earliest answerable date.

### RESTORE_ENDPOINT_ARCHIVED

What it means: This was not done: a link being restored points to a record that is still archived.

What to do: Restore that record first.

### RESTORE_INCOMPLETE

What it means: Restore incomplete.

What to do: Use the generated remedy statements in order.

For example:

```
RESTORE FROM fields WHERE code = <code> CASCADE
```

### RESTORE_MEMBER_SUPERSEDED

What it means: This was not done: part of what you asked to restore was changed after it was archived.

What to do: Restore the changed record on its own.

### RESTORE_MODEL_ARCHIVED

What it means: This was not done: the record's model is archived.

What to do: Restore the model first.

### RESTORE_NOT_ARCHIVED

What it means: This record is already active.

What to do: Read the current record. It does not need restoration.

### RESTORE_REACH_EXCEEDS_SUBJECT

What it means: Restore reach exceeds subject.

What to do: Use the generated remedy statements in order.

For example:

```
RESTORE FROM fields WHERE code = <code>
```

### RETENTION_PIN_HELD

What it means: An active relationship protects the saved state selected for removal.

What to do: Keep the saved state, or explicitly move or clear each protecting pin before closing.

### SCHEMA_MOVED_UNDER_LOCK

What it means: Schema moved under lock.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
INSERT INTO fields (type) VALUES ('test')
```

### SCOPE_IS_NOT_A_PARAMETER

What it means: This connection reads only its own workspace.

What to do: Ask that workspace's operator for its read-only connection and use it.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"nexsus_reference","arguments":{"section":"grammar","workspace":"cust_other"}}}
```

### SELF_REFERENCE

What it means: This was not done: a record cannot be linked to itself this way.

What to do: Link two different records.

### SET_REASSIGN_BLOCKED

What it means: Set reassign blocked.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN INBOUND REFERENCES ON <code> TO <code>
```

### SET_TOO_LARGE

What it means: Set too large.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN INBOUND REFERENCES ON <code> TO <code>
```

### SINGLE_PARENT_VIOLATION

What it means: Single parent violation.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### STALE_BASE

What it means: Read the true head and retry.

For example:

```
ALTER FIELD fields.type SET PURPOSE 'x' EXPECT VERSION 9
```

### SUBJECT_ARCHIVED

What it means: Subject archived.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### SUBSTRATE_ABSENT

What it means: The service is running but its data is not set up.

What to do: Tell the workspace operator.

### SUBSTRATE_UNREACHABLE

What it means: The service is running but cannot reach its data right now.

What to do: Try again shortly; if it persists, tell the workspace operator.

### SYSTEM_AXIS_AGGREGATE

What it means: System-axis columns do not enter an aggregate payload population.

What to do: Use the generated remedy statements in order.

For example:

```
SELECT COUNT(*) FROM items WHERE version = 1
```

### TARGET_ARCHIVED

What it means: Target archived.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### TARGET_MODEL_IN_USE

What it means: Target model in use.

What to do: Use the generated remedy statements in order.

For example:

```
ARCHIVE MODEL fields
```

### TARGET_MODEL_MISMATCH

What it means: Target model mismatch.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN EDGE 0700000000000000100000000000000000 TO <code>
```

### TEMPLATE_UNKNOWN_PLACEHOLDER

What it means: This change was not saved: the sentence pattern for this kind of record mentions a field the record does not have.

What to do: Use only the names of the record's fields inside the braces of the sentence pattern.

### TEMPORAL_SHAPE_UNSUPPORTED

What it means: Temporal shape unsupported.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM HISTORY(<code>) LIMIT 0
```

### TEMPORAL_WRITE

What it means: Use a schema history read.

For example:

```
ALTER FIELD fields.type SET PURPOSE 'x' FOR SYSTEM_VERSION AS OF '2020-01-01'
```

### TRAVERSAL_SHAPE_UNSUPPORTED

What it means: This search was refused: it uses LINKED TO in a way searches do not support.

What to do: Use LINKED TO as a plain condition joined with AND, with a depth of 1 or more.

For example:

```
SELECT * FROM <model> WHERE LINKED TO <code> DEPTH 0
```

### UNDECLARED_RESTORE

What it means: This was not done: records are restored only through the restore statement.

What to do: Use RESTORE to restore the record.

### UNKNOWN_ALTER

What it means: This was not saved: that change to the model is not available.

What to do: Add a field, set the model's purpose or rename the model.

### UNKNOWN_ARM

What it means: Use an admitted arm.

For example:

```
ALTER FIELD fields.type SET UNDECLARED true
```

### UNKNOWN_EDGE_COLUMN

What it means: Unknown edge column.

What to do: Use the generated remedy statements in order.

For example:

```
REASSIGN INBOUND REFERENCES ON <code> TO <code> WHERE unknown_column = 1
```

### UNKNOWN_FIELD_KEY

What it means: This was not done: the request named a field the model does not have.

What to do: Use the fields FIELDS() lists for the model.

### UNKNOWN_FIELD_NAME

What it means: Use the current name or a schema history read.

For example:

```
ALTER FIELD fields.missing SET PURPOSE 'x'
```

### UNKNOWN_METHOD

What it means: The request asked for something this connector does not offer.

What to do: Use initialize, tools/list, tools/call or ping.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"tools/run"}
```

### UNKNOWN_RECORD

What it means: This was refused: that code belongs to a different kind of record, or to no record you can see.

What to do: Check the code, or look in the kind of record the code belongs to, as the message suggests.

For example:

```
SELECT * FROM <model> WHERE code = <a record code of another model>
```

### UNKNOWN_SECTION

What it means: The requested paper is not in the current paper set.

What to do: Choose a paper from the offered sections.

For example:

```
DESCRIBE missing
```

### UNKNOWN_STATEMENT

What it means: The statement is not declared.

For example:

```
SELCT * FROM fields
```

### UNKNOWN_TOOL

What it means: The request named a tool this connector does not have.

What to do: Use one of the tools the connector lists.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"nexsus_delete","arguments":{"query":"SELECT * FROM fields"}}}
```

### UNKNOWN_TYPE

What it means: This was not saved: that kind of field is not available.

What to do: Use text, number, date, boolean or a reference to another model.

For example:

```
CREATE MODEL b7_example (title colour)
```

### UNSUPPORTED_ARM

What it means: Cardinality is not an ALTER FIELD property.

For example:

```
ALTER FIELD fields.type SET CARDINALITY ONE
```

### UNSUPPORTED_MODIFIER

What it means: This was not saved: that field option is not available.

What to do: Remove the option and try again.

For example:

```
CREATE MODEL b7_example (title TEXT UNIQUE)
```

### V6_CODE_OFFERED

What it means: This was refused: that reference comes from the previous system and is not a reference of this one.

What to do: Look the record up by its old reference instead, as the message suggests.

For example:

```
SELECT * FROM <model> WHERE code = '<code>'
```

### V6_CODE_ON_V7_MODEL

What it means: This was refused: that reference comes from the previous system, and this list was made in this system and keeps no old references.

What to do: Look in the list the record was moved into, by its old reference.

For example:

```
SELECT * FROM <model> WHERE code = '<code>'
```

### VALUE_NOT_REPRESENTABLE

What it means: The answer holds a value that cannot be sent exactly.

What to do: Ask for the other fields, or tell the operator which field it was.

For example:

```
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"nexsus_query","arguments":{"query":"SELECT SUM(amount) FROM fields"}}}
```

### VECTOR_WRITE_NOT_DERIVER

What it means: This was not done: search fingerprints are made by the system itself and cannot be written directly.

What to do: Write the record itself; its search fingerprints follow automatically.

### VERB_ROLE_TYPE

What it means: This was not done: this tool cannot make that change.

What to do: Use the tool meant for it.

### VERSION_AXIS_EXHAUSTED

What it means: This was not done: this record cannot take any more changes.

What to do: Create a new record to continue.

### VERSION_NOT_ON_CHAIN

What it means: The requested revision is not available for this record.

What to do: Use the declared earliest answerable date or request authorization.

For example:

```
SELECT * FROM fields WHERE code = '<code>' FOR SYSTEM_VERSION AS OF 9
```

### WINDOW_CLASS_SINGULAR

What it means: This operation was not applied because its gate requirements were not satisfied.

What to do: Review the operation permissions and current gate status.

### WINDOW_IN_PLACE_EDIT

What it means: This operation was not applied because its gate requirements were not satisfied.

What to do: Review the operation permissions and current gate status.

### WINDOW_OPENER_NOT_OPERATOR

What it means: This operation was not applied because its gate requirements were not satisfied.

What to do: Review the operation permissions and current gate status.

### WINDOW_SELF_OPENED

What it means: This operation was not applied because its gate requirements were not satisfied.

What to do: Review the operation permissions and current gate status.

### WINDOW_TTL_EXCEEDED

What it means: This operation was not applied because its gate requirements were not satisfied.

What to do: Review the operation permissions and current gate status.

### WORKSPACE_READ_NEEDS_SEARCH

What it means: This was not done: searching everything at once needs a search phrase.

What to do: Add a search phrase describing what you are looking for, or look in one place instead.

For example:

```
SELECT * FROM WORKSPACE()
```

### WORKSPACE_READ_ONLY

What it means: Your workspace is read-only right now, so this change was not made.

What to do: You can still read everything; to make changes again, bring the account up to date.

### WRONG_VERB

What it means: Use the tool that owns this statement.

For example:

```
SELECT * FROM fields
```
