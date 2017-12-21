# Hosting

#### Authors: Phil Allen, Alistair Cowan, Steven Alexander

The purpose of this spike is to compare hosting providers based on our knowledge of project requirements and DfT preferences to draw a conclusion we can present to DfT for Beta hosting. It does not cover Alpha.

## Base Hosting Requirements - will evolve over time
* Service portability is an important consideration
* Data residency - UK:london (or potentially EU:dublin) region
* Single region, but multi-zone (eg eu-west-2a, eu-west-2b, eu-west-2c)
* A persistent, managed relational datastore (preferably PostgreSQL; assume 3TB)
* Persistent, mid/high-tier block storage (eg EBS; assume 600GB)
* Object storage (eg S3; assume 20TB)
* Data transfer out (assume 500GB/month)
* Atleast 1 external load-balancer, atleast 2 internal load-balancers
* High/low network separation (eg a means to expose a frontend to the public, but ensure the API/DB stays private)
* A robust-but-simple, fully automated CI/CD pipeline.

## Assumptions

* DfT Preferences:
    * DfT preference is SaaS over PaaS over IaaS (we should aim to avoid VMs) 
    * Mainstream tech choices
    * Solution should be portable

* Costings are for provider comparison only, NOT proposed project costing (may feed into this later)
* IaaS costings should be based on an assumed solution, consisting of:
    * Three load-balancers (one external, two internal - probably makes no difference for costing purposes)
    * Two instances of a single Web application (2core, 4GB RAM)
    * Two instances of a single API application (2core, 4GB RAM)
    * Two instances of a mapping application service (2core, 4GB RAM)
    * Fully-managed DB instance with HA redundancy/replication (eg Postgres RDS; 2cores, 8GB RAM, 3TB storage)
    * Block storage of 600GB, medium/high-tier (eg EBS)
    * Object storage of 20TB (eg S3)
    * 500GB/month data transfer out
    * Single region, but multi-zone
    * Use on-demand monthly pricing for now - we'll also cost price reserved instances, but later

[High level diagram](https://kainossoftwareltd-my.sharepoint.com/personal/michalsc_kainos_com1/_layouts/15/guestaccess.aspx?guestaccesstoken=Z2HQy%2FXXTRLSd02G7fOZr451SCSiFwoACv36dnBKITo%3D&docid=2_0dbcb7e15cb97458484764fca34515379&rev=1&e=923affe4d2bd481b91ef5f6272b64a13)

## Considerations

* PaaS offerings (should be costed separately if appropriate) - Initially, we will avoid Lambda/Functions, as they represent a high amount of vendor lock-in.
* Language support
* Tooling/skills required
* Costing
* NFRs (for consideration only):
   * Monitoring
   * Firewall options
   * Encryption at rest options (file storage/DB etc.) 
   * Network security (e.g. how we isolate internal components)

## Evaluation and Comparison
The provider evaluation worksheet is available within the google shared drive: https://docs.google.com/spreadsheets/d/1KtiZccLLgMs9Bb1ozlITqvZGm9QdT-6KFpa6C1D6pTE/edit?usp=sharing 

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