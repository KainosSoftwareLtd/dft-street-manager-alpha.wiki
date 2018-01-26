# Data model and standards

Data for Street Manager can sometimes be called NSWRA (after New Roads and Street Works act, 1991, see [here](https://www.gov.uk/government/publications/street-works-co-ordination)).

The best data around volumes DfT have supplied suggest ~2.5 million works in England, for the purpose of NFRs we are assuming larger than that. Additionally this does not take variations (Promoter/HA changes) and phases (additional sites related to works) into account, which will increase the amount of data needed around a work.

Due to the transactional nature of the data being captured and the need to audit/report/notify about events that take place for works, we will be using an Event Model approach (see [here](https://snowplowanalytics.com/blog/2016/03/16/introduction-to-event-data-modeling/)). This means our data will be split into two main types; modelled application data which is opinionated and mutable, atomic event data which is unopinionated and immutable.

## Database naming standards and conventions

All database schema should follow the same naming convention based on common PostGres standards. See [here](https://dba.stackexchange.com/questions/68264/official-postgresql-capitalization-conventions) for more detail and [here](https://www.postgresql.org/docs/current/static/sql-syntax-lexical.html#SQL-SYNTAX-IDENTIFIERS) for official documentation on identifiers.

Overview:

* Table and column names should lowercase and `_` word separation, e.g. `person`, `person_id`
* Table names should be singular
* Id columns should include table name (e.g. `work_id` **not** `id`), so when included as foreign keys or queries are unique and identifiable
* In queries SQL key words should be capitalised for easy reading, e.g. `SELECT * from person`

## Modelled data model

This is the draft data model which will capture changes to the moving application data, which will feed the event data. 

![Street Manager high level data model](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/street-manager-high-level-data-model.png)

[draw.io diagram](https://drive.google.com/open?id=1LNIYVqAluEsk0TVI_q3C6RbEw92U6eA7)

This is a high level proposed data model, subject to change as our knowledge improves.

**Main entities:**
* _Work_ - main data entity storing data about street works
* _Inspection_ - details about inspections carried out against works
* _Penalty_ - details about penalties and fines against works
* _Party_ - links person/organisation details to works/other entities using the [Universal Person and Organization Data Model](http://tdan.com/a-universal-person-and-organization-data-model/5014)
* _User_ - user details linked to permissions, entities and audit events
* _Configuration_ - slow moving configuration data (date ranges for fines/inspections etc.)
* _NSWRA Event_ - data captured on works in the Street Manager system should generate a series of events when they are published (e.g. a permit being sent by a planner), similar to EToN messages. This will record a series of published events related to works which will be an immutable record and may be used for auditing/analytics

Link to known work data fields [here](https://docs.google.com/spreadsheets/d/1v3RrhuzOLTSExg3YPpVy-EjGHWjy7jARjFloMIOsRms/edit#gid=0).

**NOTE:** It is important that the Work Reference Number is not updated as it is the common identifier that Promoters are legally required to display on site about the work.

### Optimistic concurrency control

See [here](https://en.wikipedia.org/wiki/Optimistic_concurrency_control).

To prevent users from accidentally overwriting each others changes when viewing the same work record, all updates to moving data tables should be performed in a transaction which first validates that the row hasn't been updated since it was retrieved by the user. 

This requires that all moving data tables include columns:

* date_created - timestamp row was created
* date_modified - timestamp used to validate update
* modified_by_user_id - user id of last user to update/create

## Event data model

Works are subject to updates and changes by various parties (Planners/HAs/contractors etc.) through their lifetime. It is important that these changes are recorded so that all parties know who changed what and when. This data will be used in history/audit trail, reporting and notifications.

Every significant change to a work, major entity or auditable event should cause an immutable event row to be inserted. For example, creating a new work or modifying an existing work. These events should be inserted at the same time as the update in a single transaction. The event should record the event type, timestamp, id of the entity updated, reference, user name/id and any extra important relevant data. The schema of the event tables should be designed for ease of understanding and querying by external parties for reporting, with the full data included in JSON columns to allow more complex queries and avoid issues with modelled data schema changes.

As works are the primary item of interest, we will store event data for works separately from other events. This will allow us to include more work specific columns in the event schema with indexes to make it easier to query, such as geospacial data.

* **work_event** - all work changes and updates, flattened with full current works data stored in a JSON column and also important works columns as indexed columns (TBD)
* **party_event** - all party changes and updates
* **audit_event** - all other audit events, such as audited page views or changes

## Archiving

TODO data archiving approach

## Database change control

TODO 

## Permissions and restrictions

TODO

## External data

The system will require access to external data such as:

* AddressBase - for postcode lookup
* OS Mastermap data - tiling service data for maps
* National Street Gadgeteer (NSG) - Official records on streets and assets
* Local Highway Authorities (LHAs) - Local authority records on noticing officers, road restrictions etc.
* Legislative Reference data - a lot of reference data in the system is controlled by the NSWRA act 1991

## Standards

TODO - Database standards and approach will be based on implementation choice, we should declare we will follow best practises and conventions upfront, as well as standard approach for common structures like reference data tables.
