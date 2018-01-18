# Data model and standards

Data for Street Manager can sometimes be called NSWRA (after New Roads and Street Works act, 1991, see [here](https://www.gov.uk/government/publications/street-works-co-ordination)).

The best data around volumes DfT have supplied suggest ~2.5 million works in England, for the purpose of NFRs we are assuming larger than that. Additionally this does not take variations (Promoter/HA changes) and phases (additional sites related to works) into account, which will increase the amount of data needed around a work.

## Alpha model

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

## Versioning

Works are subject to updates and changes by various parties (Planners/HAs/contractors etc.) through their lifetime. It is important that these changes are recorded so that all parties know who changed what and when. 

It is important that the Work Reference Number is not updated as it is the common identifier that Promoters are legally required to display on site about the work.

TODO Versioning approach

## Auditing

TODO Basic details on auditing

## Optimistic concurrency control

TODO how we lock records to prevent concurrent updates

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
