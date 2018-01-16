# Solution Architecture

###### Author(s) - Alistair Cowan, Phil Allen, Steven Alexander

## Table of contents
- [Introduction](#introduction)
- [Functional view](#functional-view)
- [Information view](#information-view)
- [Deployment View](#deployment-view)
- [Development principles](#development-principles)
- [Security overview](#security-overview)
- [Testing strategy](#testing-strategy)
- [Technical overview of Alpha](#technical-overview-of-alpha)

## Introduction

Street Manager is a centralised system for collecting and processing street work information, used by Promoters (utility companies) and Local Authorities.

The vision of the project is:

_**To transform the planning, management and communication of street works through open data and intelligent services to minimise disruption and improve journeys for the public.**_

### Audience

This document is aimed at Software Architectures, Delivery and Operations teams.

### Architectural design approach

In this document, we will describe the system from different viewpoints so that each member of the delivery/operations team have a shared understanding of the system.

We are using a cross functional agile approach to delivery, so all functions of the team are represented (dev/test/operations).

We are taking a DevOps approach to implementation, including fully automated testing, deployment and security testing. Teams are responsible for pushing their code from development to live, taking all non-functional requirements into consideration when starting and completing a story.

## Functional view

We use the [C4 approach](http://www.codingthearchitecture.com/2014/08/24/c4_model_poster.html) to illustrating the overall system architecture.
See [draw.io](https://drive.google.com/drive/folders/1rN2ICk93Sp8mmUJDu1EMs57X6XYcVL1B) for the source of diagrams below.

### System context

TODO diagram

### System Containers

TODO diagram

### Services and Responsibilities

TODO description of components from the diagram above

e.g. 

**Party Service**

* “Details” for identity and contact
* Roles, e.g. Fred Smith is an importer
* Party Relationships, e.g. Fred works for Young’s Fish
* Reference data for parties and location (contacts)

Some parties have user accounts, which have credentials (identifiers, secrets). Identifiers are stored with Credentials are mastered in one or more external directories.

### Scenarios

Scenarios show how the components of the solution collaborate on key behaviours of the solution.

** A planner enters forward planning details of a work **
TODO

## Information view

### Information principles

TODO

### Reporting

## Deployment View

Overview of build pipeline, quality gates etc. will be outlined here, these will be standard across the project.


## Development principles

### Development architecture overview

TODO diagram

### Technology Stack

TODO list

### Definition of done

TODO link

### Monitoring

TODO overview of how we will monitor the components

### CI/CD Principles

TODO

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

TODO diagram

TODO description of gates

### Build pipeline

TODO diagram

## Security overview

### Data flow

TODO data flow diagram

### Authentication and authorisation

TODO diagram

### Connection between components

TODO

### Database user access

Each component which accesses a database should do so with specific user credentials with permissions set following the [principle of least privilege](https://www.owasp.org/index.php/Least_privilege). Database changes/migrations should be performed using separate credentials as part of the deployment process, so not exposed in the running application. 

### Common types of attacks

The system should have prevention/countermeasures for attacks described in the [OWASP top 10](https://www.owasp.org/index.php/Top_10-2017_Top_10).

TODO list specific countermeasures

## Testing strategy

### Unit testing

### Browser capability and testing

### Performance testing

### Security testing

## Technical overview of Alpha

TODO link