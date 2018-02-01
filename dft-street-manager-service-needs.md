# DFT Street Manager Service Needs
This document is intended to document the needs of the Street Manager service.  These needs will develop over the Alpha and early-beta period - this document will be updated as the evolution occurs, until settling on the final, definitive version.

The initial steer received from DfT Technical Architects was:
* The internal DfT Digitial Services function is still maturing, and at this point in time no strategic cloud provider had been selected
* Recent internal DfT digital projects have begun leveraging Google Cloud, there are also some AWS projects already in progress/production, and there is a drive to migrate physical datacentres into Azure
* Application portability is considered a key concern for all future digital services
* DfT prefer SaaS over PaaS, and PaaS over IaaS – however portability should be prioritised above this preference
* Street Manager is not considered as a DfT internal Digital Service, therefore the Kainos project team should investigate the options available, and propose the solution we think is best fit for the needs of the Street Manager service


## Base Kainos Recommendations
1. Pure Infrastructure-aaS approaches should be discounted due to build & management effort, complexity and cost
2. Function-aaS (and to a certain extent, Platform-aaS) services represent the ultimate vendor lock-in, and should therefore be discounted 
3. Containerisation-aaS represent levels of portability against ongoing maintenance/effort TCO
4. End-to-end containerisation (atomic, immutable units of application deployment leveraged from developer laptop through to production) ensures maximum service portability, and should enable an increase in continuous deployment velocity
5. In the containerisation orchestration world, kubernetes is the clear industry favourite, and should therefore represent a worthy longterm investment 
6. Solution design and build to strictly adhere to [12factor.net](https://12factor.net/) principles


## Street Manager Service Needs


Based on today’s understanding of Street Manager’s service needs, the
hosting solution:

### General

1a.   Must provide service and data residency within the UK region

1b.   Must support the common industry runtime environments such as Java,
    Node, and Python

1c.   Must support the runtime environments of core third-party mapping
    components, such as AddressBase, Geoserver and MapServer

1d.   Must seek to minimise vendor lock-in where appropriate, ensuring the
    application and associated auxiliary components can be easily ported
    to a different hosting provider, should the need arise in future

1e.   Should tend towards the higher levels of abstraction – favouring
    SaaS over PaaS, PaaS over IaaS – IaaS should only be proposed if
    other solutions cannot meet core functional & non-functional
    requirements

1f.   Must provide a managed PostgreSQL service, which supports the
    PostGIS geospatial extension

1g.   Must provide Enterprise-grade support for all provider services

### Development workflow

2a.   Must support the ability to deploy and manage multiple
    segregated-but-identical service environments

2b.   Must provide a means to fully-automate end-to-end Continuous
    Integration and Continuous Deployment pipeline functionality through
    environments (build once; promote many approach)

2c.   Must provide a means for developers to commit code, and have this code automatically built, deployed to the development environments and tested.  

2d.   Must provide full access to developers to review build/test status, initiate jobs, and resolve issues

2e.   Should provide the ability to package bespoke applications, and
    third-party components, into container images for runtime

### Ops Management

3a.   Must provide the facility to fully provision and manage entire-stack
    infrastructure via infrastructure as code

3b.   Must seek to minimise infra/ops build and management complexity, effort

3c.   Should support inbuilt container/service orchestration,
    load-balancing

3d.   Must provide a managed, reliable and secure config-parameter and
    secret storage service

3e.   Must provide a means to administer the service securely from
    authorised remote office locations

3f.   Must provide a means to aggregate real-time infrastructure,
    application and service timeseries metrics data to a centralised
    location, for real-time visualisation and analysis

3g.   Must provide a means to aggregate full-stack logs and auditing data
    to centralised secure storage location for indexing, storage,
    analysis and visualisation

### Security

4a.   Must provide a means to control inbound and outbound connectivity
    via IP:protocol whitelisting

4b.   Must provide a managed IAM service to act as an AAA service for application end users

4c.   Must provide a means to deploy private backend applications, APIs,
    and datastore components to internally-segregated networks –
    protected from any external access

4d.   Must provide a managed internal and external DNS service

4e.   Must provide a means to protect the service against common attack
    vectors, including network layer (3&4) and application layer (7)
    targeted-application and DDoS-style attacks

4f.   Should provide security inspection services to alert to potentially insecure configurations

### Connectivity

5a.   Must provide a means to publish web applications, and APIs, to the
    public internet via TLS

5b.   Must provide a means for authorised internal components to connect
    with external, internet-situated API endpoints securely, efficiently
    and reliably

5c.   Should support private connectivity uplinks such as the PSN, or similar private leased line technology

### Availability & Capacity

6a.   Must provide single-region, multi-zone service resiliency

6b.   Must support inbuilt application auto-recovery and auto-scaling functionality for all app components and dependencies

## Matrix

The matrix of needs against provider services is available on the 'Service Needs' tab within [this Google Sheets document.](https://docs.google.com/spreadsheets/d/1KtiZccLLgMs9Bb1ozlITqvZGm9QdT-6KFpa6C1D6pTE/edit?usp=sharing)