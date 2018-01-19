# GCE Self-managed K8s
This ODP describe the design, implementation and learnings from spike STREEWORK-199.

### High-Level PoC Design

### Internet publishing approach
To expose service to public Kubernetes uses [Ingresses](https://kubernetes.io/docs/concepts/services-networking/ingress/). This approach uses single cloud-provided load balancer and [Nginx-as-reverse-proxy pods](https://github.com/kubernetes/ingress-nginx). In that scenario we're able to use Nginx in it's full potential (ie. TLS termination, header modifications, redirects etc.).

Another approach is to publish service directly using cloud-provided load balancers. The downside is lack of control over Layer7.

### Implementation Tooling
[Terraform](https://www.terraform.io) will be used to provide most necessary components. This is well proven tool, which allows to use Infrastracture-as-a-Code approach. Some updates recently have been provided to allow Terraform to now create [Google Container Registry](https://github.com/terraform-providers/terraform-provider-google/pull/954/files/251397515336267a07db0f58576746210619563e#diff-733a723819d38efc8761b97f49a136b0) items using updated [Google provider for Terraform](https://github.com/terraform-providers/terraform-provider-google) using from updated GO package resources.

Other resources can also be controlled through the use of [Google Cloud SDK](https://cloud.google.com/sdk/docs/)

Kubernetes cluster will be provided and maintained using [KOPS](https://github.com/kubernetes/kops) tool. KOPS uses Google Storage Bucket as a backend to store configuration. It also allows to export/import cluster configuration in/from YAML format files [according to documentation](https://github.com/kubernetes/kops/blob/master/docs/manifests_and_customizing_via_api.md). All changes are being deployed partially using rolling deployment approach and verified afterwards.

This approach allows us to do proper code reviews, test and promote changes, version configuration using source version control (ie. Git) and deploy small changes quickly while not having any service downtime.

### K8s cluster reconfiguration / scale-up / scale-down approach
As configuration will be stored as a code in Git, WebOps engineer will create a branch, do necessary changes, push local branch to origin server and open a Pull Request and assign it to senior team member. After code review and passing tests, senior team member will merge pull request to master branch. CI server will deploy the delta.

### Application rolling-update approach
Until not specified otherwise, Kubernetes uses rolling update approach by default. Any update to deployment resource (ie. container image update) will be treated that way.

All configuration will reside as a YAML files in Git. This approach allows us to do proper code reviews, test and promote changes, version configuration and deploy/promote releases quickly while not having any service downtime.

### Application scale-up & scale down approach
Application scaling can be done using [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) based on various metrics. Most common to use is CPU usage, but this is well-know as not being much effective as Latency.

### Required CICD tooling, code

CircleCI/Travis is sufficient, as long as we can configure `kubectl` credentials for interaction with Kubernetes clusters. Both solutions are cloud based and well integrated with GitHub.

We might require to build and maintain small Jenkins instance to use Terraform more efficient.

### Production Operational management considerations

**Q: How are the servers patched?**

A: KOPS is using prebuilt [Container-Optimized OS](https://cloud.google.com/container-optimized-os/docs/concepts/features-and-benefits) in GCE (VM images) to build AutoScaling Groups. This is known as Immutable-Infrastructure approach.

[Container-Optimized OS](https://cloud.google.com/container-optimized-os/docs/concepts/features-and-benefits) provides the following benefits:

> Run Containers Out of the Box:
Container-Optimized OS instances come pre-installed with the Docker runtime and cloud-init. With a Container-Optimized OS instance, you can bring up your Docker container at the same time you create your VM, with no on-host setup required.
Smaller attack surface: Container-Optimized OS has a smaller footprint, reducing your instance's potential attack surface.
Locked-down by default: Container-Optimized OS instances include a locked-down firewall and other security settings by default.
Automatic Updates: Container-Optimized OS instances are configured to automatically download weekly updates in the background; only a reboot is necessary to use the latest updates.

> Container-Optimized OS is the default node OS Image in Kubernetes Engine and other Kubernetes deployments on Google Cloud Platform. See the Kubernetes Engine Quickstart for more information on using Container-Optimized OS with Kubernetes Engine.

> Container-Optimized OS is the default node OS Image in Kubernetes Engine and other Kubernetes deployments on Google Cloud Platform. See the Kubernetes Engine Quickstart for more information on using Container-Optimized OS with Kubernetes Engine.

We can build our own base [images](https://cloud.google.com/compute/docs/images) based on official ones.

**Q: How are the servers & services monitored?**

A: [Google Cloud Monitoring](https://cloud.google.com/monitoring/) and [Google Cloud Logging](https://cloud.google.com/logging/) can be used through integration of [Heapster](https://github.com/kubernetes/kops/tree/master/vendor/k8s.io/heapster). Heapster supports a pluggable storage backend. It supports [InfluxDB](http://influxdb.com/) with [Grafana](http://grafana.org/docs/features/influxdb), [Google Cloud Monitoring](https://cloud.google.com/monitoring/), [Google Cloud Logging](https://cloud.google.com/logging/), [Hawkular](http://www.hawkular.org/), [Riemann](http://riemann.io/) and [Kafka](http://kafka.apache.org/).

**Q: What tools/approaches are available to detect and troubleshoot k8s cluster issues? Distributed system debugging can be extremely painful; does the abstraction provided by k8s potentially increase this pain?**

A: This will require a spike.

**Q: How are admin user logins managed across the servers?**

A: Single SSH public key is deployed to servers when maintained by KOPS. Having our own base images will allow us for more customisation.

By default `kubectl` uses certificates for API access, but additionally [RBAC](https://kubernetes.io/docs/admin/authorization/rbac/) can be enabled in Kubernetes for increased security. This will require a spike.

**Q: What is required to implement cluster self-healing?**

A: This is implemented by design. Additionally we can configure pod health checks.

**Q: What additional configuration code is required to operate a production-grade cluster?**

A: None.

**Q: How do you store and manage secrets within the solution? Are there any limitations of the inbuilt secrets management solution?**

A: Kubernetes provides [build-in object for secret storage](https://kubernetes.io/docs/concepts/configuration/secret/#built-in-secrets). These can be used to store sensitive data like passwords, certificates, docker repository credentials etc.

**Q: Certificates - what TLS certificates are deployed internally and externally.  How are these managed, replaced, when do they expire, what is the cert authority, etc?**

A: Initially no TLS certificates are deployed. These can be managed using [kube-lego](https://github.com/jetstack/kube-lego) or provided via build-in secret storage.

**Q: What documentation is available for KOPS for use on the Google Cloud Platform (GCE) platform.

A: KOPS documentation for google is limited.  The forums provide more insight into configuring the product.  It is also still in Alpha. Some [KOPS on GCE1](https://github.com/kubernetes/kops/blob/master/docs/tutorial/gce.md) [KOPS on GCE2](https://github.com/kubernetes/kops/blob/a9a7aff85616ecc5593ae3a7c145e0cb45cf5041/docs/cli/kops_create_cluster.md) example installation/configuration.

**Q: Further questions.**

A: Placeholder.

### Issues/Challenges encountered

Getting KOPS up and running from the limited documentation scattered on the internet made configuring KOPS on Google difficult.  The product does have most of the equivalent features such as the more mature product on AWS but it harder to implement.  Google does have one ace up it's sleeve with the advanced development of Kubernetes back in 2014. [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/blob/master/cluster-autoscaler/FAQ.md#should-i-use-cpu-usage-based-node-autoscaler-with-kubernetes) works with GCE and GKE.  There is more maturity with the base product of Kubernetes running within the Google cloud. Some features in Terraform for configuration have only recently been implemented such as the [Google Container Registry](https://cloud.google.com/container-registry/docs/using-with-google-cloud-platform) Object.

There are some features in KOPS which have only been implemented very recently.  Security features such as RBAC which is now default in version 1.8.0 of KOPS.  Whilst some issues like admins gaining access to all resources has been addressed in the latest update of KOPS.  An example of the previous security breach can be found [here](https://cloud.google.com/container-registry/docs/using-with-google-cloud-platform).  Though this info is provided for AWS the same was true for Google.
