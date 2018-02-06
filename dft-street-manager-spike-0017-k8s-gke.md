# GKE (Kubernetes-as-a-Service)
This ODP describe the design, implementation and learnings from spike STREEWORK-229.

## High-Level PoC Design

### Internet publishing approach
To expose service to public Kubernetes uses [Ingresses](https://kubernetes.io/docs/concepts/services-networking/ingress/). This approach uses single cloud-provided load balancer and [Nginx-as-reverse-proxy pods](https://github.com/kubernetes/ingress-nginx). In that scenario we're able to use Nginx in it's full potential (ie. TLS termination, header modifications, redirects etc.).

Another approach is to publish service directly using cloud-provided load balancers. The downside is lack of controll over Layer7.

### Implementation Tooling
[Terraform](https://www.terraform.io) will be used to provide most necessary components. This is well proven tool, which allows to use Infrastracture-as-a-Code approach.  Some updates recently have been provided to allow Terraform to now create [Google Container Registry](https://github.com/terraform-providers/terraform-provider-google/pull/954/files/251397515336267a07db0f58576746210619563e#diff-733a723819d38efc8761b97f49a136b0) items using updated [Google provider for Terraform](https://github.com/terraform-providers/terraform-provider-google) using from updated GO package resources.

Alternativly resources can also be controlled through the use of [Google Cloud SDK](https://cloud.google.com/sdk/docs/)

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

A: GKE is using prebuild VM images. This is known as Immutable-Infrastructure approach. This is Google responsibility to patch the servers.

**Q: How are the servers & services monitored?**

A: [Google Cloud Monitoring](https://cloud.google.com/monitoring/) and [Google Cloud Logging](https://cloud.google.com/logging/) can be used through integration of [Heapster](https://github.com/kubernetes/kops/tree/master/vendor/k8s.io/heapster). Heapster supports a pluggable storage backend. It supports [InfluxDB](http://influxdb.com/) with [Grafana](http://grafana.org/docs/features/influxdb), [Google Cloud Monitoring](https://cloud.google.com/monitoring/), [Google Cloud Logging](https://cloud.google.com/logging/), [Hawkular](http://www.hawkular.org/), [Riemann](http://riemann.io/) and [Kafka](http://kafka.apache.org/).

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

**Q: Further questions.**

A: Placeholder.

### Issues/Challenges encountered
* cluster rebuild is required for changes in:
  * networking (network, subnet allocation) - rarely
  * maintenance policy - rarely
  * most of the initial node pool configuration - you can assign extra node pools
* NAT and routing must be manually created and maintaned

There is no possibility to use PostgreSQL database in private network, but you can authorise external network access.

## Design and Implementation

### Google Cloud Projects

For better resource isolation, we will be using two Google Projects - `streetworks-dev` for development purpose, and `streetworks-prod` for staging and production environments.

Project will be bootstrapped using shell script (with `google sdk` under-the-hood) using Project Owner credentials. Some part of this script may be moved to terraform code in later stage of project.

These elements must be created/enabled prior to going any further:

  * Compute API
  * SQLAdmin API
  * CICD IAM service account, API key generated and granted roles:
    * `roles/compute.admin`
    * `roles/container.admin`
    * `roles/cloudsql.admin`
    * `roles/iam.serviceAccountUser`
    * `roles/storage.admin`
  * bucket for Terraform state storage with versioning enabled
  * CICD IAM service account should have RW access to the bucket
  * OPS Team members should have `roles/editor` and `roles/container.admin` access

It might be also possible to use "Master Google Project", and create other projects and their resources using Terraform. This will require separate spike, as it was not properly tested yet.

**[MS: Should we allow to manage IAM to any other user than project owner?]**
### Terraform Code Layout

Terraform code should be organised using pattern:

```
.
├── environment_1
│   ├── backend.tf
│   ├── database.tf -> ../database.tf
│   ├── kubernetes.tf -> ../kubernetes.tf
│   ├── outputs.tf -> ../outputs.tf
│   ├── provider.tf -> ../provider.tf
│   ├── terraform.tfvars
│   └── variables.tf -> ../variables.tf
│
.
.
.
│
├── environment_N
│   ├── backend.tf
│   ├── database.tf -> ../database.tf
│   ├── kubernetes.tf -> ../kubernetes.tf
│   ├── outputs.tf -> ../outputs.tf
│   ├── provider.tf -> ../provider.tf
│   ├── terraform.tfvars
│   └── variables.tf -> ../variables.tf
├── database.tf
├── deploy.sh
├── kubernetes.tf
├── outputs.tf
├── provider.tf
└── variables.tf
```

There will be separate backend configuration (terraform state file) and different values per project (ie. project, database secrets). Proposed solution will allow to test and deploy all changes in controlled manner. `develop` branch will be used for develop project and `master` branch for production project.

To avoid duplicate code, we will be using modules from [Terraform Registry](http://registry.terraform.io). If required, these modules can be forked and adjusted to our needs.

Development flow:

  * `git pull origin/develop`
  * `git checkout -b feature/JIRA_ID`
  * make changes, keep in mind that `lifecycle { create_before_destroy = true }` won't work everywhere due to Google API limitations, if it is required split changes to small parts
  * format the code using `terraform fmt` command (this can be pre-commit hooked)
  * rebase your branch, so it contains only one commit
  * `git push -u origin`
  * open `Pull Request` to `develop` branch and assign other team member for a code review
  * verify after deployment
  * open `Pull Request` to `master` branch and assign other team member for a code review
  * verify after deployment

**[MS: Should we tag code?]**
**[TBC resource naming convention if required]**

### Kubernetes cluster design

Cluster will be split across 3 separate zones (europe-west2a, europe-west2b, europe-west2c). Each cluster will have two `node_pools` attached - `baseline` and `work`. For alpha phase, we will use `g1-small` machine types (subject to change).

Number of `baseline` nodes per zone: 1. Number of `work` machines per zone: 1 (subject to change).
This will give us total of 3 `baseline` nodes (3CPU 11,25GB) and 3 `work` nodes (3CPU 11,25GB) in total for a start.

Labels used for `baseline` nodes:

  * `system: true`
  * `preemptible: false`

Labels used for `work` nodes:

  * `system: false`
  * `preemptible: false`

This approach will allow us to run system services (ie. Prometheus, Grafana, etc.) on separate nodes and not impact any other environment performance. Preemptible is implemented for possible further usage with preemptible nodes.

Environments should be segregated per namespace. Each environment should have its own `nginx-ingress` controller deployed (subject to change) with `HorizontalPodAutoscaling` enabled.

Persistent storage volumes should be provisioned via Terraform and not via K8S (this will require a spike, to confirm this is better appraoch rather than managing volumes from K8S).

### CICD

Terraform requires `*.json` credential file to authorize to Google Cloud. Its content should be encoded using `base64` and passed to CI job as `GOOGLE_CREDENTIALS` environment variable.

Porperly configured job:

  * should fail on very first / ANY failure
  * should run tests on any `git push` or `opened Pull Request` event
  * should run tests, and deploy develop project changes on merge to `develop` branch only if tests passed
  * should run tests, and deploy production project changes on merge to `master` branch only if tests passed

**[TBC how to test Terraform code]**
