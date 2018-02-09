# CICD ODP placeholder

## Components

* CI tool - Travis.
* CI tooling provisioned and base configuration applied (via code) - Travis allows you to define single job per repository using `.travis.yml` file in root directory of your repository.
* Necessary security permissions in place to allow CI to control k8s cluster:
  * separate IAM Service Account, with these roles / permissions assigned:
    * roles/compute.admin
    * roles/container.admin
    * roles/cloudsql.admin
    * roles/iam.serviceAccountUser
    * roles/storage.admin

## Architecture & Integration

Travis is hosted CICD solution, free for open-source projects and payed for private ones. Billing is based on active workers. Integration with GitHub is done via webhooks.

Currently we're using two repositories: 1 public (dtf-streetworks-alfa) and 1 private (dtf-streetworks-ops). In future we will use more granular approach and split artifacts to different repositories.

## Pipeline Build Steps

### Pipeline build steps for microservices

Once travis gets any event notification, job defined in `.travis.yml` will start.

  * On `pull request event`, destination branch will be temporarly merged to current one before running the tasks.
  * On `push event` notification the tasks will start normally.

Depends on branch, artifacts will be deployed to various environments. For alpha/beta purpose, we will use two environments - `develop` and `production`. Each merge event to `develop` branch will start deployment to `develop` environment after artifact is properly build, tested and released to container registry.

Each `tag` event will start deployment to `production` environment. We will be targeting commits for tags, which were already build, tested and released to `develop` environment - this will be equal to regualar artifact promotion.

### Pipeline build steps for infrastrucure

Initially we will maintain two Kubernetes clusters and two database instances. These will be managed via Terraform.

Once travis gets any event notification, job defined in `.travis.yml` will start.

  * On `pull request event`, destination branch will be temporarly merged to current one before running the tasks - during this time only code validation and dry run will run.
  * On `push event` notification the tasks will start normally.

Depends on branch, Terraform code will be applied to proper cluster and databse instance. For alpha/beta purpose, we will use two - `develop` and `production`. Each merge event to `develop` branch will start deployment to `develop` components, each merge event to `master` branch will start deployment to `production` components.

**[MS: we will not tag infrastructure code]**

## Developer Notes
[TBC]
