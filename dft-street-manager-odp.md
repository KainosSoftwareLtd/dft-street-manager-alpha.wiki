# Department of Transport - Street Manager

This is a DfT project with the vision:

#### To transform the planning, management and communication of street works	through open data and intelligent services to minimise disruption and improve journeys for the public.

## Documentation

Formal documentation produced for project compliance and assessment.

|Name|Status (Alpha)|
|-------------|-------------|
|[Definition of done](dft-street-manager-doc-0000-def-of-done)|DONE|
|[Code review process](dft-street-manager-doc-0001-code-review-process)|DONE|
|[Solution architecture](dft-street-manager-doc-0002-solution-architecture)|DONE|
|[Test strategy](dft-street-manager-doc-0004-test-strategy)|DONE|
|[API design and documentation](dft-street-manager-doc-0005-api-design-documentation)|DONE|
|[Security overview](dft-street-manager-doc-0006-security-overview)|DONE|
[UX Prototype](dft-street-manager-chore-0000-ux-prototype)|UX prototype for sharing and demonstrating designs|DONE|

## Spikes and ODPs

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
|0017|[Kubernetes on GKE](dft-street-manager-spike-0017-k8s-gke)|TODO|GKE (Kubernetes-As-A-Service on Google) PoC|
|0018|[Authorisation](dft-street-manager-odp-0018-authorisation)|DRAFT|Access policies and their enforcement|
|0019|[Transition suppport](dft-street-manager-spike-0019-transition)|DRAFT|Options for supporting transition to SM|
|0020|[Mapping - WMS/WFS data](dft-street-manager-spike-0020-wms-wfs)|DONE|Investigation of serving work data as WMS/WFS|
|0021|[Subscriptions](dft-street-manager-spike-0021-subscriptions)|DRAFT|Spike into how to provide subscriptions for notifications|
|0022|[Localisation](dft-street-manager-spike-0022-localisation)|DRAFT|Spike into how we localise the service for  Welsh language support|
|0023|[Geoserver Containerisation](dft-street-manager-spike-0023-geoserver-containerisation)|DRAFT|Spike into how we containerisation Geoserver|
|0398|[Managed authentication investigation AWS Cognito](dft-street-manager-spike-0398-aws-cognito)|DONE|Spike into AWS Cognito for managed authentication and authorisation|
|0399|[Managed authentication investigation Google Firebase](dft-street-manager-spike-0399-google-firebase)|DONE|Spike into Google Firebase for managed authentication and authorisation|
|0475|[CircleCI v1.0 and v2.0](dft-street-manager-spike-0475-circleci-v20)|DRAFT|Spike into CircleCI v2.0 implementation|

## Technical chores

Less formal documentation for investigations into specific technical implementations.

|Name|Purpose|
|-------------|------------|
[Node SOAP](dft-street-manager-chore-0000node-soap-chore-)|PoC that Node could be used for SOAP API handling legacy EToN messages
[Node mapping PoC with PostGIS](dft-street-manager-chore-0000-node-mapping-postgis)|Persistence PoC with PostGIS
