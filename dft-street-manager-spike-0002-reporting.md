# Reporting

The different parties using Street Manager need the ability to report on the data being captured by the solution.

For full details see [Solution Architecture](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0002-solution-architecture#reporting-and-archive-system).

## Types of reports

* Real time - access to real time data about what is going on with the road network, either locally or nationally (provides a single view of truth, not currently available)
* Analytical - statistical analysis of the data collected by the solution, custom reporting used by planners, open ended
* Operational - standard reports used by parties on a regular basis (e.g. Jeopardy reports used by Utilities)
* Query - specific request for information, such as a minister question or FoI

## Options

* Reporting database - replicated read-only copy of the database, available to select users for performing custom real time reporting
* Data export - CSV dump of data, appropriate for users who only need a limited set of data such as Utilities who should only see their own data  
* Pre-canned reports - standard reports, either sent to users or generated on an application screen
