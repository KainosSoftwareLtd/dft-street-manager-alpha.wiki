**Street Manager Service Needs**

Based on today’s understanding of Street Manager’s service needs, the
hosting solution:

**General**

-   Must provide service and data residency within the UK region

-   Must support the common industry runtime environments such as Java,
    Node, and Python

-   Must support the runtime environments of core third-party mapping
    components, such as AddressBase, Geoserver and MapServer

-   Must seek to minimise vendor lock-in where appropriate, ensuring the
    application and associated auxiliary components can be easily ported
    to a different hosting provider, should the need arise in future

-   Should tend towards the higher levels of abstraction – favouring
    SaaS over PaaS, PaaS over IaaS – IaaS should only be proposed if
    other solutions cannot meet core functional & non-functional
    requirements

-   Must provide a managed PostgreSQL service, which supports the
    PostGIS geospatial extension

**Development workflow**

-   Must support the ability to deploy and manage multiple
    segregated-but-identical service environments

-   Must provide a means to fully-automate end-to-end Continuous
    Integration and Continuous Deployment pipeline functionality through
    environments (build once; promote many approach)

-   Must provide a means for developers to commit code, and have this code automatically built, deployed to the development environments and tested.  The whole team must have visibility and access required to review build/test status and resolve issues.  

-   Should provide the ability to package bespoke applications, and
    third-party components, into container images

**Ops Management**

-   Must provide the facility to fully provision and manage entire-stack
    infrastructure via infrastructure as code

-   Should support inbuilt container/service orchestration,
    load-balancing

-   Must provide a managed, reliable and secure config-parameter and
    secret storage service

-   Must provide a means to administer the service securely from
    authorised remote office locations

-   Must provide a means to aggregate real-time infrastructure,
    application and service timeseries metrics data to a centralised
    location, for real-time visualisation and analysis

-   Must provide a means to aggregate full-stack logs and auditing data
    to centralised secure storage location for indexing, storage,
    analysis and visualisation

**Security**

-   Must provide a means to control inbound and outbound connectivity
    via IP:protocol whitelisting

-   Must provide a means to deploy private backend applications, APIs,
    and datastore components to internally-segregated networks –
    protected from any external access

-   Must provide a means to protect the service against common attack
    vectors, including network layer (3&4) and application layer (7)
    targeted-application and DDoS-style attacks

-   Must provide a means to alert to unusual or suspicious actor
    activity

**Connectivity**

-   Must provide a means to publish web applications, and APIs, to the
    public internet via TLS

-   Must provide a means for authorised internal components to connect
    with external, internet-situated API endpoints securely, efficiently
    and reliably

-   Does not need to support private connectivity uplinks such as the
    PSN, or similar private leased line technology

**Availability & Capacity**

-   Must provide single-region, multi-zone service resiliency

-   Must support inbuilt application auto-recovery and auto-scaling
    functionality

**Matrix**

|   | AWS IaaS (Kubernetes) | AWS PaaS (Elastic Beanstalk) | Google SaaS (Kubernetes Engine) | Google PaaS (App Engine) | Azure PaaS (App Services) |
| - | :-------------------: | :--------------------------: | :----------------------: | :---------------: | :----------------: |
| Must provide service and data residency within the UK region | :white_check_mark: | :white_check_mark: |
| Must support the common industry runtime environments such as Java, Node, and Python | :white_check_mark: | :white_check_mark: |
| Must support the runtime environments of core third-party mapping components, such as AddressBase, Geoserver and MapServer | :white_check_mark: | :white_check_mark: |
| Must seek to minimise vendor lock-in where appropriate, ensuring the application and associated auxiliary components can be easily ported to a different hosting provider, should the need arise in future | :white_check_mark: | :question: |
| Should tend towards the higher levels of abstraction – favouring SaaS over PaaS, PaaS over IaaS – IaaS should only be proposed if other solutions cannot meet core functional & non-functional requirements | :question: | :exclamation: |
| Must provide a managed PostgreSQL service, which supports the PostGIS geospatial extension | :white_check_mark: | :white_check_mark: |
| Must support the ability to deploy and manage multiple segregated-but-identical service environments | :white_check_mark: | :white_check_mark: |
| Must provide a means to fully-automate end-to-end Continuous Integration and Continuous Deployment pipeline functionality through environments (build once; promote many approach) | :white_check_mark: | :white_check_mark: |
| Must provide a means for developers to commit code, and have this code automatically built, deployed to the development environments and tested.  The whole team must have visibility and access required to review build/test status and resolve issues. | :white_check_mark: | :exclamation: |
| Should provide the ability to package bespoke applications, and third-party components, into container images | :white_check_mark: | :white_check_mark: |
| Must provide the facility to fully provision and manage entire-stack infrastructure via infrastructure as code | :white_check_mark: | :white_check_mark: |
| Should support inbuilt container/service orchestration, load-balancing | :white_check_mark: | :exclamation: |
| Must provide a managed, reliable and secure config-parameter and secret storage service | :white_check_mark: | :exclamation: |
| Must provide a means to administer the service securely from authorised remote office locations | :white_check_mark: |:white_check_mark: |
| Must provide a means to aggregate real-time infrastructure, application and service timeseries metrics data to a centralised location, for real-time visualisation and analysis | :white_check_mark: | :exclamation: |
| Must provide a means to aggregate full-stack logs and auditing data to centralised secure storage location for indexing, storage, analysis and visualisation | :white_check_mark: | :exclamation: |
| Must provide a means to control inbound and outbound connectivity via IP:protocol whitelisting | :white_check_mark: | :white_check_mark: |
| Must provide a means to deploy private backend applications, APIs, and datastore components to internally-segregated networks – protected from any external access | :white_check_mark: | :white_check_mark: |
| Must provide a means to protect the service against common attack vectors, including network layer (3&4) and application layer (7) targeted-application and DDoS-style attacks | :white_check_mark: | :white_check_mark: |
| Must provide a means to alert to unusual or suspicious actor activity | :question: | :question: |
| Must provide a means to publish web applications, and APIs, to the public internet via TLS | :white_check_mark: | :white_check_mark: |
| Must provide a means for authorised internal components to connect with external, internet-situated API endpoints securely, efficiently and reliably | :white_check_mark: | :white_check_mark: |
| Does not need to support private connectivity uplinks such as the PSN, or similar private leased line technology | :white_check_mark: | :white_check_mark: |
| Must provide single-region, multi-zone service resiliency | :white_check_mark: | :white_check_mark: |
| Must support inbuilt application auto-recovery and auto-scaling | :white_check_mark: | :white_check_mark: |

**Legend:**

:no_entry: - not supported at all

:question: - partially supportted (less than 50%)

:exclamation: - partially supported (more than 50%)

:white_check_mark: - fully supported
