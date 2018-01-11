# Data model and standards

Data for Street Manager can sometimes be called NSWRA (after New Roads and Street Works act, 1991, see [here](https://www.gov.uk/government/publications/street-works-co-ordination)).

## Alpha model

![Street Manager high level data model](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/street-manager-high-level-data-model.png)

[draw.io diagram](https://drive.google.com/open?id=1LNIYVqAluEsk0TVI_q3C6RbEw92U6eA7)

This is a high level proposed data model, subject to change as our knowledge improves.

Link to known work data fields [here](https://docs.google.com/spreadsheets/d/1v3RrhuzOLTSExg3YPpVy-EjGHWjy7jARjFloMIOsRms/edit#gid=0).

### Versioning

Works are subject to updates and changes by various parties (Planners/HAs/contractors etc.) through their lifetime. It is important that these changes are recorded so that all parties know who changed what and when. 

It is important that the Work Reference Number is not updated as it is the common identifier that Promoters are legally required to display on site about the work.

TODO Versioning approach

### Auditing

TODO Basic details on auditing

### Optimistic concurrency control

TODO how we lock records to prevent concurrent updates

## Archiving

TODO data archiving approach

## Database change control

TODO 

## Permissions and restrictions

TODO

## External data

The system will require access to external data such as:

* AddressBase (for postcode lookup)
* OS Mastermap data (tiling service for maps)

## Standards

TODO - Database standards and approach will be based on implementation choice, we should declare we will follow best practises and conventions upfront, as well as standard approach for common structures like reference data tables.
