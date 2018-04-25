# Reporting

The different parties using Street Manager need the ability to report on the data being captured by the solution.

For full details see [Solution Architecture](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0002-solution-architecture#reporting-and-archive-system).

## Types of reports

* Real time - access to real time data about what is going on with the road network, either locally or nationally (provides a single view of truth, not currently available).
* Analytical - statistical analysis of the data collected by the solution, custom reporting used by planners, open ended.
* Operational - standard reports used by parties on a regular basis (e.g. Jeopardy reports used by Utilities). Many people would call this functionality querying and filtering, but it is conventional in the street works would to think of this as part of reporting.
* Query - specific request for information, such as a minister question or FoI.

## Options

* Pre-canned reports - standard reports, either sent to users or generated on an application screen.
* Data export - CSV dump of data, appropriate for users who only need a limited set of data such as Utilities who should only see their own data.
* Reporting API - differs from main transactional REST API in being read-only, set-oriented (supports query, supports paging) and possibly "flatter", in the sense of both inlining sub-resources to avoid the need for multiple trips and adding values of query parameters so that query results contain their own context.
* Direct SQL access - replicated read-only copy of the database, available to select users for performing custom reporting.
* Embedded (web-based) report definition tool offering a subset of enterprise tools such as Business Objects.

In an online solution, it is conventional to serve all of the above from a read replica of the master DB.

## Options for user-defined reports and combined data sets

Two pieces of evidence suggesting a need for organisations to be able to define their own reports, and to combine street works data with other data sets.

* There is a "long tail" of bespoke reports commissioned by LHAs and utilities from EToN vendors. Some of these reports include data from the wider feature set of the EToN packages, which are not in the SM MVP scope and may never be part of SM.
* Some of the larger utilities currently extract EToN data to a replica DB and use enterprise tools to explore the data and create their own reports. Moreover, we know of cases where utilities combine data from EToN packages with data from asset management, project management and finance systems. (Finance because reconciliation of charges from LHAs.)

There are two strategies for addressing the need for user-defined reporting, and they could be complementary.

* Embed a web-based report definition tool, e.g. JasperSoft, QlikView. 
* Make data available to report definition tools that organisations already have via SQL or web API access.

The sponsor favours embedding on "one stop shop" grounds. This addresses user definition of reports, subject to functionality constraints of the embedded tool, but it does not address combining data sets. None of the tools we know of are GDS-friendly, involving heavy dependency on JavaScript and bringing functionality into SM scope that is challenging to make accessible (e.g. reliance on drag and drop). And then there is licensing: FOSS offerings are not very good, and proprietary offerings start at around $100 per seat per year.

Making data available to off-the-shelf tools has three parts:

* Discovery: allow the tool to show the user what data is available for reporting and how it makes sense to use it. (Some data are measures that afford aggregation, some are dimensions that afford slicing and dicing measures.)
* Query: asking for (just) the data for the report the user defines. This often involves some smarts about which aggregations (and other functions) the data sources can perform, and which have to be performed by the tool. This has to be driven by meta-data found as part of discovery.
* Results processing: parsing returned data and turning it into a report or visualisation.

Within corporate firewalls, SQL is a lingua franca that supports discovery, query and results processing. This is what COTS tools all support. The trouble is: SQL is a full programming language and is not suitable for access by promoters and LHAs to the "multi-tenant" SM database over the web. (It is suitable for DfT access, as a special case, since they are trusted.)

All tools support headed CSV and its variants. However, these file formats support only result processing, provide negligible help for discovery or query.

MDX is a dedicated OLAP language. Microsoft tried to push this and its web binding (XMLA, which is MDX over SOAP). However, support in off-the-shelf solutions is very limited, both in terms of reporting tools that can address it and cubes that can serve it. (Mondrian is the only FOSS cube that supports it.)

Similarly, the Microsoft OData protocol failed to gain traction.

There are emerging web standards that may be useful in the future: GraphQL (arbitary queries over graphs of REST resources) and JSON-LD (linked data, e.g you can link facts to dimensions). Current support is limited to a few open source libraries, with support from off-the-shelf reporting tools.

Lastly, there's the option of building a bespoke JSON reporting API. The problem with a bespoke API is that tools cannot do the discovery and querying out of the box: exploitation requires integration work, probably by people with development skills. E.g. write a program to query the bespoke reporting API and push the results into a Business Objects Universe.

As of April 2018, we backlogged and estimated only the following for MVP:
* SQL access for DfT
* Bespoke reporting API returning either JSON or CSV.

However, we also recommend tracking the adoption of emerging data API standards by off-the-shelf tools.
