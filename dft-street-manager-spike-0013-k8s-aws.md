# AWS Self-managed K8s
This ODP describe the design, implementation and learnings from spike STREEWORK-198.

### High-Level PoC Design

![Street Manager high level data model](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/images/aws-k8s-architecture.jpg)

### Internet publishing approach
To expose service to public Kubernetes uses [Ingresses](https://kubernetes.io/docs/concepts/services-networking/ingress/). This approach uses single cloud-provided load balancer and [Nginx-as-reverse-proxy pods](https://github.com/kubernetes/ingress-nginx). In that scenario we're able to use Nginx in it's full potential (ie. TLS termination, header modifications, redirects etc.).

Another approach is to publish service directly using cloud-provided load balancers. The downside is lack of controll over Layer7.

### Implementation Tooling
[Terraform](https://www.terraform.io) will be used to provide most necessary components. This is well proven tool, which allows to use Infrastracture-as-a-Code approach.

Kubernetes cluster will be provided and maintaned using [KOPS](https://github.com/kubernetes/kops) tool. KOPS uses S3 bucket as a backend to store configuration. It also allows to export/import cluster configuration in/from YAML format files [according to documentation](https://github.com/kubernetes/kops/blob/master/docs/manifests_and_customizing_via_api.md). All changes are being deployed partially using rolling deployment approach and verified afterwards.

This approach allows us to do proper code reviews, test and promote changes, version configuration using source version control (ie. Git) and deploy small changes quickly while not having any service downtime.

### K8s cluster reconfiguration / scale-up / scale-down approach
As configuration will be stored as a code in Git, WebOps engineer will create a branch, do neccessary changes, push local branch to origin server and open a Pull Request and assign it to senior team member. After code review and passing tests, senior team member will merge pull request to master branch. CI server will deploy the delta.

### Application rolling-update approach
Until not specified otherwise, Kubernetes uses rolling update approach by default. Any update to deployment resource (ie. container image update) will be treated that way.

All configuration will reside as a YAML files in Git. This approach allows us to do proper code reviews, test and promote changes, version configuration and deploy/promote releases quickly while not having any service downtime.

### Application scale-up & scale down approach
Application scaling can be done using [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) based on various metrics. Most common to use is CPU usage, but this is well-know as not being much effective as Latency.

### Required CICD tooling, code

CircleCI/Travis is sufficient, as long as we can configure `kubectl` credentials for interraction with Kubernetes clusters. Both solutions are cloud based and well integrated with GitHub.

We might require to build and maintain small Jenkins instance to use Terraform more efficient.

### Production Operational management considerations

**Q: How are the servers patched?**

A: KOPS is using prebuild AMIs (VM images) to build AutoScalling Groups. This is known as Immutable-Infrastructure approach.

Altho there will be SSH access enabled in case of immediate intervention needed, but generally we should use KOPS to use newer AMIs (if any released) and do rolling-update.

We can build our own base images based on official ones.

**Q: How are the servers & services monitored?**

A: By default CloudWatch is used, but comunity tends to use Prometheus/Grafana for in-depth cluster monitoring and alerting.

**Q: What tools/approaches are available to detect and troubleshoot k8s cluster issues? Distributed system debugging can be extremely painful; does the abstraction provided by k8s potentially increase this pain?**

A: This will require a spike.

**Q: How are admin user logins managed across the servers?**

A: Single SSH public key is deployed to servers when maintained by KOPS. Having our own base images will allow us for more customisation.

By deafult `kubectl` uses certificates for API access, but additionally [RBAC](https://kubernetes.io/docs/admin/authorization/rbac/) can be enabled in Kubernetes for increased security. This will require a spike.

**Q: What is required to implement cluster self-healing?**

A: This is implemented by design. Additionally we can configure pod healtchecks.

**Q: What additional configuration code is required to operate a production-grade cluster?**

A: None.

**Q: How do you store and manage secrets within the solution? Are there any limitations of the inbuilt secrets management solution?**

A: Kubernetes provides [build-in object for secret storage](https://kubernetes.io/docs/concepts/configuration/secret/#built-in-secrets). These can be used to store sensitive data like passwords, certificates, docker repository credentials etc.

**Q: Certificates - what TLS certificates are deployed internally and externally.  How are these managed, replaced, when do they expire, what is the cert authority, etc?**

A: Initially no TLS certificates are deployed. These can be managed using [kube-lego](https://github.com/jetstack/kube-lego) or provided via build-in secret storage.

**Q: Add any other consideration**

A: Placeholder.

### Issues/Challenges encountered

None so far.