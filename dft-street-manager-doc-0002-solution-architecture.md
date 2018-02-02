# Solution Architecture

###### Author(s) - Alistair Cowan, Phil Allen, Steven Alexander

## Table of contents
- [Introduction](#introduction)
- [Functional view](#functional-view)
- [Information view](#information-view)
- [Deployment view](#deployment-view)
- [Operations view](#operations-view)
- [Development principles](#development-principles)
- [Security overview](#security-overview)
- [Testing strategy](#testing-strategy)
- [Technical overview of Alpha](#technical-overview-of-alpha)

## Introduction

Street Manager is a centralised system for collecting and processing street work information, used by Promoters (utility companies) and Local Authorities.

The vision of the project is:

_**To transform the planning, management and communication of street works through open data and intelligent services to minimise disruption and improve journeys for the public.**_

### Audience

This document is aimed at Product Delivery, Software Architects, Delivery and Operations teams.

### Architectural design approach

In this document, we will describe the system from different viewpoints so that each member of the delivery/operations team have a shared understanding of the system.

We are using a cross functional agile approach to delivery, so all functions of the team are represented (dev/test/operations).

We are taking a DevOps approach to implementation, including fully automated testing, deployment and security testing. Teams are responsible for pushing their code from development to live, taking all non-functional requirements into consideration when starting and completing a story.

## Functional view

We use the [C4 approach](http://www.codingthearchitecture.com/2014/08/24/c4_model_poster.html) to illustrating the overall system architecture.
See [draw.io](https://drive.google.com/drive/folders/1rN2ICk93Sp8mmUJDu1EMs57X6XYcVL1B) for the source of diagrams below.

### System context

![System context](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/street-manager-c4-system-context.png)

[draw.io diagram](https://drive.google.com/drive/folders/1rN2ICk93Sp8mmUJDu1EMs57X6XYcVL1B)

*NOTES:*
* Assuming [GOV.UK Notify](https://www.notifications.service.gov.uk/) for email/sms/post notifications.
* NSG data will be loaded from regular data dumps from GeoPlace which will be imported into the application database. The data will be used in mapping and business logic, initially directly as data but may be separated into another service later if necessary.

TODO DRAFT: Phil to review

### System Containers

#### Street Manager system

![Street Manager system containers](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/street-manager-c4-street-manager-system-containers.png)

[draw.io diagram](https://drive.google.com/drive/folders/1rN2ICk93Sp8mmUJDu1EMs57X6XYcVL1B)

##### Services and responsibilities

**Undertaker web**

Separate front end for serving undertaker HTML requests so that it can handle load and scale independently.

Requires common elements: GDS styles, mapping Javascript, security filters.

**Local Highways Authority web**

Separate front end for serving undertaker HTML requests so that it can handle load and scale independently.

Requires common elements: GDS styles, mapping Javascript, security filters.

**Mapping Server**

TODO

**Work API**

API for handling all updates to works data, persisting into database. Works data will use an event data model approach, so all updates to the works will be recorded as events.

Requires common elements: database change management, security filters, API documentation.

**Party API**

API for handling all updates to Person and Organisation data, persisting into database. Data will be modelled based on the [Universal Person and Organization Data Model](http://tdan.com/a-universal-person-and-organization-data-model/5014) approach. Separate to scale and manage independently as other systems may require party details, such as authentication and registration.

Requires common elements: database change management, security filters, API documentation.

**Task API**

API for adding/checking tasks. Tasks are regularly scheduled, fragile external calls to integration points or long running jobs required by the system. They should record their status (created, in progress, completed, failed) and capable of re-running in case of failure. Only internal components should call the Task API.

Requires common elements: database change management, API documentation.

**Questions:**
* Mapping Server questions:
    * Do we need one?
_**SA** - "Assuming yes"_
    * Do we need to expose WMS layers publicly?
_**Phil** - "Public net - yes. Call to WMS/WFS could be from client-side tool. Unlike for RESTful APIs, which will always be server with a cert (and TBD white-listed IP address). We need a scenario about securing calls to WMS/WFS."_
    * How do we authenticate requests?
_**SA** - "GeoServer/MapServer supports using [authentication](http://docs.geoserver.org/stable/en/user/security/auth/providers.html) and if necessary we can put a whitelisting load balancer infront of it"_
    * GeoServer vs MapServer
_**SA** - "Assuming GeoServer"_
* Do we need to expose the Work API?
_**SA** - "Assuming all UI components need API"_
* Should we design for handling EToN messages now?
_**SA** - "Assuming no"_
* Do we need a Task queue or can we just use DB with worker approach?
_**SA** - "Assuming simple solution for Solution Architecture, queue for estimation"_

TODO DRAFT: Phil to review

### Scenarios

Scenarios show how the components of the solution collaborate on key behaviours of the solution.

**A planner enters forward planning details of a work via works planning tool**
TODO Steven


**A planner enters forward planning details of a work in the UI**
TODO Steven

#### Reporting and archive system

![Street Manager reporting and archive system containers](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/street-manager-c4-reporting-archive-system-containers.png)

[draw.io diagram](https://drive.google.com/drive/folders/1rN2ICk93Sp8mmUJDu1EMs57X6XYcVL1B)

TODO DRAFT: Phil to review

#### Authentication and Registration system

TODO Steven - need detail on managed authentication solutions available

## Information view

### Information principles

Full details on the Data model and standards approach are documented [here](dft-street-manager-spike-0004-data-model).

* SM will enforce organisation-level access policies on a single DB instance.
* SM will support messages (e.g. permit requests) in draft state and potentially not passing all validation rules, for UI access, only. The API made available to promoters will support only messages in their final state, fully valid.
* SM will preserve all successfully created messages between promoters and authorities immutably: requests, refusals, variations, and so on. Shared entities with mutable state will be summaries of these primitive messages. To that extent, the SM information model will be event-orientated.
* SM will support occurence times that precede insertion (capture) times, allowing SM to "catch up" during DR without losing time information.

### Reporting and Analysis

See the [Reporting and archive system containers diagram](#reporting-and-archive-system) for details and [here](dft-street-manager-spike-0004-data-model) for implementation details.

In Street Works industry parlance, reporting includes any operational queries where the user needs to export results for wider distribution.

Analysis includes aggregate queries, whether for wider distribution.

Intially, SM will provide a SQL endpoint to a read replica for DfT analytical use. DfT statisticians will access this via VPN from their office network.

## Deployment View

Overview of build pipeline, quality gates etc. will be outlined here, these will be standard across the project.

### CI/CD Principles

TODO Ali

### Branching Strategy

The project will use a feature branch workflow:

* Developers work on feature branches until their work is thoroughly tested and is signed off by the
product owner.
* They produce a squashed commit that combines all the changes on that branch
* Merging to master entails commitment to release order. The team tests merge commits and tags them
as release candidates
* Merging a feature to master means that other features that are in-flight will have to rebase their code
* Fixes are treated as urgent features. That is, other in-flight features should wait on branch for the fix
to be merged to master so that the rebasing overhead falls on them rather than on the urgent fix

See [here for a tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

This model is based of the "DVSA MOT Code Workflow - 27/02/2017" whitepaper.

### Workflow

TODO diagram Ali

TODO description of gates Ali

### Build pipeline

TODO diagram Ali

## Operations view

### Web analytics

SM will integrate with a web analytics service, and will not deploy a self-hosted solution. On grounds of cost-effectiveness, the most likely candidate is Google Analytics Pro. In that case, SM would be what is termed a _property_. It may sit within a DfT account, or another government account.

The selected tool will conform to the W3C CEDDL standard and we will integrate with our web tier on that basis. This will mitigate lock-in and will keep open options for future tag management by DfT staff who do not have development skills.

TODO - Steven review

### Integrating with GOV.UK performance platform

TODO - Steven

### Monitoring and Logging

TODO overview of how we will monitor the components: Steven

#### System monitoring

TODO - Alistair

#### Application logging

TODO - Alistair/Steven

#### Application monitoring

TODO - Alistair/Steven

## Development principles

### Development architecture overview

TODO diagram Steven

### Technology Stack

* Node (v8.x.x, latest LTS) - JavaScript language for server side web and api logic
* Express - Node web framework
* OpenLayers - JavaScript mapping framework
* PostGres with PostGIS extensions - Relational database with GIS functions

Useful links:
* [Node with TypeScript](https://blog.risingstack.com/building-a-node-js-app-with-typescript-tutorial/)
* [APVS ODP - GOV.UK node project](https://github.com/ministryofjustice/apvs/wiki) and [source](https://github.com/ministryofjustice/apvs-external-web)
* [LoopBack - Node API framework](http://loopback.io/getting-started/)
* [turbolinks - preserve map state in browser with back/forward navigation](https://github.com/turbolinks/turbolinks)

#### API design and documentation

TODO Steven

### Definition of done

The definition of done is defined [here](dft-street-manager-doc-0000-def-of-done).

## Security overview

### Data flow

TODO data flow diagram Steven/Ali/Phil

### Authentication and authorisation

TODO diagram Steven/Ali/Phil

TODO Registration Phil

TODO critical national infrastructure Phil

### Connection between components

TODO Steven/Phil

### Database user access

Each component which accesses a database should do so with specific user credentials with permissions set following the [principle of least privilege](https://www.owasp.org/index.php/Least_privilege). Database changes/migrations should be performed using separate credentials as part of the deployment process, so not exposed in the running application.

### Common types of attacks

The system should have prevention/countermeasures for attacks described in the [OWASP top 10](https://www.owasp.org/index.php/Top_10-2017_Top_10).

TODO list specific countermeasures: Steven

## Testing strategy

The test strategy is documented [here](dft-street-manager-doc-0004-test-strategy).

## Technical overview of Alpha

The technical overview of Alpha is documented [here](dft-street-manager-spike-0000-technical-overview).
