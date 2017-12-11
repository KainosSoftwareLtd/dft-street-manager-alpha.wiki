# Solution overview

## Introduction

## Technology stack

## Development approach

### Code branching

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

This model is based of the "DVSA MOT Code Workflow - 27/02/2017", available on request.

## Data model

## Integration points

Possible integrations required

* Authentication
* Email (Notify?)
* SMS (Notify?)
* Payments (gov payment)
* gov.uk performance platform

## Proposed infrastructure

### Monitoring

## Test strategy

### Browser capability

### Performance testing

## Questions

* Do we need to host/serve Local Authority boundaries for maps? (Land Registry do this via their own GeoServer)