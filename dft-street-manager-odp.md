# Spikes and ODPs

NOTE: This repo is no longer in use, Street Manager code is now under DfT control, this content shows thinking and approach at time of the alpha project only.

Design decisions are informed by _spikes_ and _open design proposals_.

## Spikes

Spikes are bounded-effort practical experiments to answer a single question. Spikes should about one question, either about the solution itself (such as "how to manage session state") or tooling used in building the solution (such "what automated static analysis is useful on this project").

The output of a spike is demonstrable, both to the team and to any other stakeholders, which brings visibility to the research and architectural efforts, and also helps build collective ownership and shared responsibility for decision-making.

## Open Design Propoals

Open Design Documents are designed to be a documentation format like RFCs for the internet or PEPs for the Python language to define changes in the architecture of the project. Anyone on the project can be an author of a design proposal and anyone can edit a design proposal until it is agreed.

With Open Design Proposals we gain the following:

* Buy in for design changes - As anyone can edit these anyone can take part and are more likely to accept design decisions
* Documentation of design decisions in the context the decisions were taken - New people joining the project can see not just What decision was made but Why
* Peer review - Moving away from a central architecture model to a community driven model allows the pool of talent within the project to contribute to decisions Open Design Proposals are a way of "Open Sourcing" Our design.


[Template for ODPs](example-template)

## Progress during Alpha

This table lists the project technical discussions and decisions during Alpha:

|Ref|Name|Status|Purpose|
|-------------|------------|-------------|------------|
|0000|[Technical Overview](dft-street-manager-spike-0000-technical-overview)|DONE|Technical overview for Alpha|
|0001|[Registration and Authentication](dft-street-manager-odp-0001-reg-and-authn)|DONE|How we will verify the identity of our users and which user we are really talking to|
|0002|[Reporting](dft-street-manager-spike-0002-reporting)|DONE|How we provide reporting access to the various users|
|0003|[Mapping data](dft-street-manager-spike-0003-mapping-data)|DONE|Where we get mapping data and how we use it|
|0004|[Data model and standards](dft-street-manager-spike-0004-data-model)|DONE|High level data model and basic data standards and conventions|
|0006|[Leaflet vs OpenLayers](dft-street-manager-spike-0006-leaflet-openlayers)|DONE|Spike comparing Leaflet and OpenLayers for mapping|
|0010|[Hosting](dft-street-manager-spike-0010-hosting)|DONE|Hosting comparison for Beta|
|0011|[Data analytics and performance metrics](dft-street-manager-spike-0011-analytics-performance)|DONE|How we perform data analysis and capture performance metrics|
|0012|[Security](dft-street-manager-spike-0012-security)|DONE|Proposed approach for security testing and countermeasures in Beta|
|0013|[Kubernetes on AWS](dft-street-manager-spike-0013-k8s-aws)|DONE|Kubernetes on AWS PoC|
|0014|[Kubernetes on GCP](dft-street-manager-spike-0014-k8s-gcp)|DONE|Kubernetes on GCP PoC|
|0015|[Google App Engine](dft-street-manager-spike-0015-google-app-engine)|DONE|Google App Engine PoC|
|0016|[Azure App Services](dft-street-manager-spike-0016-azure-app-services)|DONE|Azure App Services PoC|
|0017|[Kubernetes on GKE](dft-street-manager-spike-0017-k8s-gke)|DONE|GKE (Kubernetes-As-A-Service on Google) PoC|
|0018|[Authorisation](dft-street-manager-odp-0018-authorisation)|DONE|Access policies and their enforcement|
|0019|[Transition suppport](dft-street-manager-spike-0019-transition)|DONE|Options for supporting transition to SM|
|0020|[Mapping - WMS/WFS data](dft-street-manager-spike-0020-wms-wfs)|DONE|Investigation of serving work data as WMS/WFS|
|0021|[Subscriptions](dft-street-manager-odp-0021-subscriptions)|TODO|ODP to provide change notifications from Street Manager to promoter and LHA systems|
|0022|[Localisation](dft-street-manager-spike-0022-localisation)|DONE|Spike into how we localise the service for  Welsh language support|
|0023|[Geoserver Containerisation](dft-street-manager-spike-0023-geoserver-containerisation)|DONE|Spike into how we containerisation Geoserver|
|0024|[Migration on demand](dft-street-manager-odp-0024-migration)|DRAFT|ODP about offering limited support for migration|
|0398|[Managed authentication investigation AWS Cognito](dft-street-manager-spike-0398-aws-cognito)|DONE|Spike into AWS Cognito for managed authentication and authorisation|
|0399|[Managed authentication investigation Google Firebase](dft-street-manager-spike-0399-google-firebase)|DONE|Spike into Google Firebase for managed authentication and authorisation|
|0475|[CircleCI v1.0 and v2.0](dft-street-manager-spike-0475-circleci-v20)|DONE|Spike into CircleCI v2.0 implementation|

## Technical chores

Less formal documentation for investigations into specific technical implementations.

|Name|Purpose|
|-------------|------------|
[Node SOAP](dft-street-manager-chore-0000node-soap-chore-)|PoC that Node could be used for SOAP API handling legacy EToN messages
[Node mapping PoC with PostGIS](dft-street-manager-chore-0000-node-mapping-postgis)|Persistence PoC with PostGIS
