# Migration on demand

## Why migration matters

If Street Manager provides no support for migration at all, then organisations face a long period of:

1. Work within a time window being split between systems. This affects inspection planning for LHAs. For all organisations, it affects periodic reporting and reconciliation of finances.
2. Parallel running of different systems. This affects both IT (e.g. routing data to the right system, licence costs) and people (looking in the right system, learning two UIs).

## But migration is hard

The difficulty of migrating data in bulk between old and new systems is well-established: late discovery of data quality problems, the risk of unintended disclosure, the problem of "exactly one" loading and reconciliation. 

There are three additional factors that make Street Manager distinctively hard:

* Street Manager will have a tighter data model than EToN version 6. Differences between SM and EToN data are more than syntactic, so complete automation of migration is impossible.
* There is no standard export format for EToN data from EToN tools. Moreover, there are differences in interpretation of the EToN specification between EToN tools that cause inter-operability difficulties, and could lead to data mapping difficulties in migration.
* EToN works are really conversations of messages between an LHA and a promoter. Having each organisation replay its messages in order is clearly impractical. So one organisation (e.g. the LHA) would have to clean and load data about each work and the other (e.g. the promoter) would have to trust / validate / reconcile.

## Related functionality

Support for migration is related to two other areas of Street Manager.

1. Plan for offline working. We will build APIs that allow retrospective uploads of data by the LHA.
2. Highways England. SM will master works data for NSG streets but not for the HE network. SM will need to import a slave copy of HE works data.
