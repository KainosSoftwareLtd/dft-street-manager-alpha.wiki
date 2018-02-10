# Geoserver and PostgreSQL with Postgis extension
This ODP describe the design, implementation and learnings from spike STREEWORK-375.

## Introduction

Spike to investigate how we could serve works information for mapping via WMS/WFS using a mapping server. The Web Map Service (WMS) supports requests for map images (and other formats) generated from geographical data.  The Web Feature Service (WFS) supports requests for geographical feature data (with vector geometry and attributes).  Requirements have dictated that we will be using the BNG (British National Grid) versus the inbuilt EPSG grid references.  

### Internet Mapping with GeoServer, PostgreSQL, and Openlayers

[GeoServer](http://geoserver.org/) is the OGS reference implementation for WFS and an extremely popular product for serving GeoSpacial data for mapping. It fully supports WFS and WFS-T and allows you to generate custom queries against a PostGIS database via [SQL views](http://geoserver.geo-solutions.it/edu/en/adding_data/add_sqllayers.html) and [CQL](http://docs.geoserver.org/latest/en/user/tutorials/cql/cql_tutorial.html). GeoServer is a web application, supporting any common servlet container (a standalone distribution is available with the Jetty (web server) as an embedded server).  We may use the embedded Jetty server or choose to use the more documented Tomcat service. The application provides a REST API implemented for WMS and WFS services.

PostgreSQL contains a single database with multiple tables of grid reference data to be referenced and stored via the Rest API from the WMS and WFS services.  The database must also allow for mapping tiles to be updated in the database tables

### High-Level PoC Design

### Internal API Webserver linking to the Database Server
The Geoserver will be clustered and have the ability to scale up/down to facilitate the queries to the mapping database.  Dependencies of the API to run with version 8 of Java.  The Geoserver will sit on the backend services and link to the PostgreSQL instance referencing grid mapping relational data.  Geoserver requires loading of a data directory containing the web service API configurations and the Geoserver web application itself. The files required contain XML, HTML, image types (png, jpeg, tif, etc), java script, layers, and style configuration files for the Geoserver hosted services.  To keep the images stateless we will require using Persistent Volumes or Stateful sets within Kubernetes to map the configuration data required by the containerised Geoserver.  Logs can be written to unqiue directories as the Geoserver nodes are being spun up.  This can be achieved through startup scripts configured in the image or container configuration tasks.  The configuration settings and mount points will most likely be a combination of settings within the baked image for Geoserver, Kubernetes configuration settings, and mounting persistent volumes.  

Geoserver will require update of styles to the layers and also the stores that allow the services to be provided to Streetworks.  This will most likely happen on a monthly and possibly even quarterly udpate cycle due to the infrequent nature of changes required by the business. 


### PostgreSQL with PostGIS extensions enabled
The core database which will serve the Streetworks service will have PostGIS extension installed on the PostgreSQL instance.  PostGIS extensions are enabled for each database that requires the PostGIS services.  The PostGIS database will contain the the grid referencing data used by the Geoserver Rest APIs.  

The Geoserver Web service will be configured to point to the PostGIS enabled database internally.  

### Internet publishing approach
The front end server will connect to the backend Geoserver application server.  To expose service to public Kubernetes uses [Ingresses](https://kubernetes.io/docs/concepts/services-networking/ingress/). This approach uses single cloud-provided load balancer and [Nginx-as-reverse-proxy pods](https://github.com/kubernetes/ingress-nginx). In that scenario we're able to use Nginx in it's full potential (ie. TLS termination, header modifications, redirects etc.).

Another approach is to publish service directly using cloud-provided load balancers. The downside is lack of control over Layer7.

### K8s cluster reconfiguration / scale-up / scale-down approach
As configuration will be stored as a code in Git, WebOps engineer will create a branch, do necessary changes, push local branch to origin server and open a Pull Request and assign it to senior team member. After code review and passing tests, senior team member will merge pull request to master branch. CI server will deploy the delta.

### Application rolling-update approach
Until not specified otherwise, Kubernetes uses rolling update approach by default. Any update to deployment resource (ie. container image update) will be treated that way.

All configuration will reside as a YAML files in Git. This approach allows us to do proper code reviews, test and promote changes, version configuration and deploy/promote releases quickly while not having any service downtime.

### Application scale-up & scale down approach
Application scaling can be done using [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) based on various metrics. Most common to use is CPU usage, but this is well-know as not being much effective as Latency.

### Required CICD tooling, code

CircleCI/TravisCI is sufficient, as long as we can configure `kubectl` credentials for interaction with Kubernetes clusters. Both solutions are cloud based and well integrated with GitHub.

We might require to build and maintain small Jenkins instance to use Terraform more efficient.

### FAQ
**Q: How is the Geoserver services used within the Streetworks frontend application?**

The Geoserver provides a backend service for the client giving them the ability to mark out works in a grid layer and store this computational data in a PostGIS enabled PostgreSQL database.   

**Q: How would we automate the testing & deployment of our apps - ie what are the industry/community-recommended approaches for CICD within this domain?**

The easiest way to accomplish the goal would be to use containers. Docker suite contains `docker compose` tool, which can be used to run whole applications (with mocks if required) or some part of it.

It is much easier to implement proper development process and setup pipelines within any CDCD tool, because once app is containerised you can use the same container in every environment.

**Q: What might the developer experience and workflow look like? Will developers be able to have full access to investigate and resolve CICD pipeline issues, for example? Will they be able to define and deploy apps to dev environments with zero ops involvement?**

Developers will be able to build and run containers locally.

Once their code is pushed to remote repo / merged to proper branch, CICD will build and publish (upload to private repo) container.

CICD will take care for development deployments. For any other deployments (qa, demo, stage, production, ....) we will be using `Helm`.

**Q: How much of the solution can be covered by IaaC tooling? What gaps are there? What tools/approaches are available to plug those gaps?**

While we are building the services initially on Google, the design is to be able to be portable between other services offered by Microsoft and Amazon. 

**Q: What would the patching process look like? How could this be achieved without impacting service?**

Application patching process is no different than any usual release.

Kubernetes-As-A-Service - provider takes care about infrastructure patches.


**Q: Are internal services deployed with TLS enabled? If not, is it an option?**

Initially no TLS certificates are deployed.

Enabling TLS for internal services might require to also deploy internal-nginx-rev-proxy containers. 

SNI functionality is now supported for TLS for ingress controllers such as [heptio/contour]( https://github.com/heptio/contour ) and [Envoy]( https://blog.heptio.com/making-it-easy-to-use-envoy-as-a-kubernetes-load-balancer-dde82959f171).  In short Kubernetes now supports multiple certificates through the use of kubernetes.io/ingress.class without having to use nginx.

Certificates can be provided via built-in secret storage.

For external-exposed services TLS can be managed using kube-lego or provided via build-in secret storage.


**Q: Is it possible to use acls/security groups to whitelist trusted IPs/ports at the perimeter? eg locking down cluster/apps in dev environments to Kainos IPs only**

Kubernetes API and SSH access can be restricted to certain CIDRs.

ACLs can be sets inside Kubernetes.

**Q: Can the service provide fully automatic auto-scaling (and auto-healing)?**

Auto-healing is implemented by design. Additionally pod health checks will be implemented.

Application auto-scaling can be implemented using `Horizontal Pod Autoscaler`.

Cluster auto-scaling can be implemented using `Cluster Autoscaler`.

**Q: How does outbound internet access work, eg for third party API calls? Do outbound calls originate from a fixed IP, to allow IP whitelisting on the remote side?**

By default everything is public. It might be possible to create custom managed and maintained VM, which will act as a NAT Gateway.

**Q: What technical gaps, limitations or technical challenges were encountered with the technology, tooling or process, during the spike?**

There has been a large technical spike in understanding the configuration tasks required to get the Geoserver web services up and running with the RestAPI services (WFS and WMS).  Also there is a requirement reference persistent storage for the purposes of configuring the scalable Geoserver stateless instances.  Luckily there are methods within the Kubernetes/Docker methodology which allow for this stateless images to pointed towards mapped resources.  