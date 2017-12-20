# Hosting

#### Authors: Phil Allen, Alistair Cowan, Steven Alexander

The purpose of this spike is to compare hosting providers based on our knowledge of project requirements and DfT preferences to draw a conclusion we can present to DfT for Beta hosting. It does not cover Alpha.

## Base Hosting Requirements - this will evolve over time
* Portability is important
* Data residency - UK:london (or potentially EU:dublin) region
* Single region, but multi-zone (eg eu-west-2a, eu-west-2b, eu-west-2c)
* A persistent, managed relational datastore (preferably PostgreSQL)
* Persistent, mid/high-tier block storage (eg EBS; assume 1TB)
* Object storage (eg S3; assume 20TB)
* Atleast 1 external load-balancer, atleast 1 internal load-balancer
* High/low network separation (eg a means to expose a frontend to the public, but ensure the API/DB stays private)




## Assumptions

* DfT Preferences:
    * DfT preference is SaaS over PaaS over IaaS (we should aim to avoid VMs) 
    * Mainstream tech choices

* Costings are for provider comparison only, NOT proposed project costing (may feed into this later)
* Costings should be based on an assumed solution (_SA: rough draft_) consisting of:
    * Load balancer/Firewall with redundancy (equivalent )
    * Single web application with multiple instances
    * Single API application with multiple instances
    * WMS server for serving application layer data (_SA: VM hosted? Based on land registry experience?_)
    * DB instance with redundancy/replication (PostGres preference or closest)
    * File storage of 1 terrabyte (_SA: only for estimate_) with medium tier access speed and redundancy (e.g. not AWS Glacier)
    * assuming single region

* Not including costing for WMTS server (ViaEuropa etc.)

## Considerations

* PaaS offerings (should be costed separately if appropriate)
* Language support
* Tooling/skills required
* Costing
* NFRs (for consideration only):
   * Monitoring
   * Firewall options
   * Encryption at rest options (file storage/DB etc.) 
   * Network security (e.g. how we isolate internal components)

## Providers

### Google Cloud Platform

#### [Google AppEngine](https://cloud.google.com/appengine/docs/)

Offers a Standard environment and a Flexible Environment, Standard offers better scalability but more constraints (more detail [here](https://cloud.google.com/appengine/docs/the-appengine-environments)).

##### Language support (Flexible Environment)
* Python 2.7, 3.6
* Java 8
* Node.js
* Go 1.8
* Ruby
* PHP 5.6,7
* .NET
* Custom runtimes 

##### Language support (Standard Environment)
* Python 2.7
* Java 7,8
* PHP 5.5
* Go 1.6

##### Costings

##### NFR support

#### Notes

### AWS

#### [AWS Elastic Beanstalk](https://aws.amazon.com/elasticbeanstalk/)

Amazon PaaS service.

##### Language support
* PHP
* Java
* Python
* Ruby
* Node.js
* .NET
* Go
* Docker

#### [AWS Lambda](https://aws.amazon.com/lambda/)

Amazons serverless computing offering for on demand usage.

##### Language support
* Node.js
* Java
* .NET C#
* Python

### Azure

#### [Azure App Service](https://azure.microsoft.com/en-gb/services/app-service/)

Azure PaaS offering.

##### Language support
* .NET
* Node.js
* PHP
* Java
* Python
* Static HTML


#### [Azure Functions](https://docs.microsoft.com/en-gb/azure/azure-functions/)

Azure serverless on demand computing.

##### Language support
* .NET C#,F#
* Node.js

### Other

#### [GOV.UK PaaS](https://www.cloud.service.gov.uk/)

GDS managed PaaS using CloudFoundry.

##### Language support
* Go
* Node.js
* Java (and other JVM-based languages such as Scala)
* PHP
* Python
* Ruby
* Static HTML/CSS/Javascript site
* A compiled binary
* Docker images (limited support)

## Conclusion

TODO