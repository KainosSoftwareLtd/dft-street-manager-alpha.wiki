# Continuous Integration Circle CI v1.0 to v2.0
This ODP describe the design, implementation and learnings from spike STREEWORK-475.

## Introduction

CircleCI is cloud based CI/CD soultion widely used across open source community. It offers both free plans to support open source projects and Enterprise on-premises plans. By default you get one build container free, which can be used for one private repository.

You can enable an SSH feature for troubleshoot/debugging jobs. It enables minimal configuration to get up and running. The platform will run on pretty much any language but the officially supported versions are Python, Node.js, Go 1.5.3 (Golang), Haskell 7.4, Java JDK+, PHP 5, Ruby/Rails 1.8+, Scala 0.13.11+.

Jobs and workflows can be configured by using single YAML file stored in repository.

Enterprise is restricted to using the single build image Trusty 14.04 Ubuntu where the open source free versions currently support 2 builds Precise 12.04 and Trusty 14.04 for machine build images and there is a paid version for Mac OSx.

Circle CI does offer a fully featured API which is compatible with v1.0 and v2.0 of the product. It will work with Github, Bitbucket, AWS CodeDeploy/EC2, Azure, Google GKE, Heroku, SSH, Docker, dedicated server, Jira, HipChat, Slack.

There is no requirement to use your own custom base image to get started.

## Prerequisites for this comparison

This project consisted of Docker images for the Web front end with a backend API and PostGIS database. Also there was a requirement for a separate Geoserver Docker image which will also link to the backend PostGIS database.

Circle CI has a build image with Google gcloud SDK which is used along with a preconfigured service principal account for API access which will allow the initial build with Terraform to configure the backend bucket and Kubernetes Cluster. Google Container Registry was configured to hold the docker images. We have chosen Google as the provider due to it's maturity of the Kubernetes-as-a-service platform.

### v1.0 Features and Info

Offers support for Python, Node.js, Go (Golang), Haskell, Java, PHP, Ruby/Rails, Scala languages.

Builds are completed in a sequential manner.

It requires minimal configuration to get up and running with a project in Github or Bitbucket.

CircleCI give a clear view of the configuration file used. Email notifications for the build outcomes are automatically configured and while the configuration options are few, the out of box experience is pleasant.

Environment variables can be configured within the GUI or `circle.yml`. Good number of tools comes preinstalled with worker images.

`circle.yml` example for provisioning infrastructure on GCP:

```
machine:
  environment:
    PATH: "${HOME}/bin:${PATH}"
    TERRAFORM_VERSION: 0.11.2
    HELM_VERSION: 2.8.0
    PYTHONPATH: ${PYTHONPATH}:${HOME}/google_appengine
    COMPUTE_ZONE: europe-west2-a
  dependencies:
    pre:
    - echo ${GOOGLE_CREDENTIALS} | base64 --decode > ${HOME}/cicd.json
    - gcloud --quiet version
    - sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update
    - sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update kubectl
    - gcloud config set project $(grep project_id ${HOME}/cicd.json |cut -d\" -f4)
    - gcloud config set compute/zone ${COMPUTE_ZONE}
    - gcloud auth activate-service-account --key-file=${HOME}/cicd.json
test:
  override:
  - echo "Tests completed!"
deployment:
  build:
    branch: develop
    commands:
      - cd terraform && ./deploy.sh && cd ..
      - gcloud container clusters get-credentials ${KUBERNETES_CLUSTER_NAME} --zone ${COMPUTE_ZONE} --project ${PROJECTID} && cd kubernetes/cluster_bootstrap && ./bootstrap.sh && cd ../../
```

### v2.0 Features and Info

Offers support above in v1.0 with the addition of Workflows which allows to chain defined previously jobs into pipelines. Comparing to v1.0 you only had the ability to run sequential tasks. Workflows can be run in sequential, parallel, fan-in/fan-out, and workspace forwarding modes.

CircleCI API v1.1 currently does not support for Workflows but that functionality is being worked on.

The utilization of containers run faster and efforts were made to prevent them from sitting idle.  Jobs are broken into steps within a job to be run to your liking giving you far greater flexibility to get the build to run the way you want it. Docker images can be public or private with no restrictions or differences in application versions.

Architecture changed from the project build circle.yml configuration file to migrating the initial build to .circleci/config.yml.

The number of jobs is determined by the number of containers configured in your plan - so if you only have 4 containers then you can only run 4 jobs at once. You always have the ability to run jobs sequentially.  Fan-in/Fan-out allows you to run all of your multiple jobs waiting for the jobs to complete before running the dependent job.

Contexts can be configured - these essentially provide a mechanism for securing and sharing environment variables across projects. The environment variables are defined as name/value pairs and are injected at runtime.

Security features are improved upon and more info obtained [here](https://circleci.com/docs/2.0/security/). CircleCI uses HTTPS or SSH for all networking in and out of the service including from the browser to its services application, from the services application to the builder fleet, from the CircleCI builder fleet to your source control system, and all other points of communication.

[Scheduling](https://circleci.com/docs/2.0/nomad/) is provided through the use of [Nomad](https://www.hashicorp.com/blog/nomad-announcement/).

You can use your own [VM-Service Image](https://circleci.com/docs/2.0/vm-service-custom-images/) so that you can save time rather than downloading the same dependencies repeatedly.

The CircleCI Docker Layer Caching feature allows builds to reuse Docker image layers from previous builds. Image layers are stored in separate volumes in the cloud and are not shared between projects. Layers may only be used by builds from the same project. For additional information about how the secure environment is created, see the [Docker Layer Caching](https://circleci.com/docs/2.0/docker-layer-caching/) and [Running Docker Commands](/docs/2.0/building-docker-images/) documents (paid plans only).

`.circleci/config.yml` example for provisioning infrastructure on GCP:
```
version: 2

jobs:
  terraform:
    machine: true
    environment:
      TERRAFORM_VERSION: 0.11.3
      CLOUDSDK_CORE_DISABLE_PROMPTS: 1
    steps:
      - run: echo 'export PATH=${HOME}/bin:$PATH' >> $BASH_ENV
      - checkout
      - run:
          command: |
            if [ ! -f ${HOME}/bin/terraform ]; then curl -O https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip && unzip -o terraform_${TERRAFORM_VERSION}_linux_amd64.zip -d ${HOME}/bin; fi
            echo ${GOOGLE_CREDENTIALS} | base64 --decode > ${HOME}/cicd.json
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update kubectl
            gcloud config set project $(grep project_id ${HOME}/cicd.json |cut -d\" -f4)
            gcloud config set compute/zone europe-west2-a
            gcloud auth activate-service-account --key-file=${HOME}/cicd.json
            cd terraform && ./deploy.sh
  kubernetes:
    machine: true
    environment:
      HELM_VERSION: 2.8.0
      CLOUDSDK_CORE_DISABLE_PROMPTS: 1
    steps:
      - run: echo 'export PATH=${HOME}/bin:$PATH' >> $BASH_ENV
      - checkout
      - deploy:
          command: |
            if [ ! -f ${HOME}/bin/helm ]; then curl -O https://kubernetes-helm.storage.googleapis.com/helm-v${HELM_VERSION}-linux-amd64.tar.gz && tar zxvf helm-v${HELM_VERSION}-linux-amd64.tar.gz && mv linux-amd64/helm ${HOME}/bin/helm; fi
            echo ${GOOGLE_CREDENTIALS} | base64 --decode > ${HOME}/cicd.json
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update kubectl
            gcloud config set project $(grep project_id ${HOME}/cicd.json |cut -d\" -f4)
            gcloud config set compute/zone europe-west2-a
            gcloud auth activate-service-account --key-file=${HOME}/cicd.json
            gcloud container clusters get-credentials streetworks-dev-cluster --zone europe-west2-a --project lyrical-bolt-194013
  geoserver-configuration:
    machine: true
    environment:
      GEOSERVER_BUCKET_NAME: lyrical-bolt-194013-geoserver-config
      CLOUDSDK_CORE_DISABLE_PROMPTS: 1
    steps:
      - checkout
      - run:
          command: |
            echo ${GOOGLE_CREDENTIALS} | base64 --decode > ${HOME}/cicd.json
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update kubectl
            pip install --upgrade google-compute-engine
            gcloud config set project $(grep project_id ${HOME}/cicd.json |cut -d\" -f4)
            gcloud config set compute/zone europe-west2-a
            gcloud auth activate-service-account --key-file=${HOME}/cicd.json
      - run:
          command: tar zcf ../geoserver-config-$(git rev-parse HEAD).tgz ./*
          workdir: geoserver-configuration/data
      - deploy:
          command: gsutil cp geoserver-config-$(git rev-parse HEAD).tgz gs://${GEOSERVER_BUCKET_NAME}
          workdir: geoserver-configuration
workflows:
  version: 2
  build-release-deploy:
    jobs:
      - terraform
      - kubernetes:
          requires:
            - terraform
      - geoserver-configuration
```

With good `config.yaml` ogranisation and branching model, it might be possible to use this as for "Custom Job Runner Platform", which will completely remove the requirement for Jenkins.

### Required CICD tooling, code

Cloud based and well integrated with GitHub.  Credentials can be stored securely for use with the code.

### FAQ
**Q: Can I build fork PR’s using Workflows](https://circleci.com/docs/2.0/faq/#can-i-use-workflows-with-the-installable-circleci)?**

We do not support fork PR’s yet.

**Q: What time zone is used for schedules](https://circleci.com/docs/2.0/faq/#what-time-zone-is-used-for-schedules)?**

Coordinated Universal Time (UTC) is the time zone in which schedules are interpreted.

**Q: Do the machine builders store any state?**
They can be torn down without worry as they don’t persist any data. After a build is complete the container that ran the build is destroyed and rebuilt. Everything to do with the build machine is [sandboxed](https://circleci.com/docs/2.0/security/#sandboxing).

**Q: What is the order of Environment variable usage?**

Environment variables are considered in a specific order, as follows:

1. Project-level environment variables set on the Project Settings page.
2. Context environment variables (assuming the user has access to the Context).
3. Environment variables set with the environment key of a run step.
4. Environment variables declared inside a shell command in a run step, for example FOO=bar make install

**Q: Can Jenkins be transferred to CircleCI?**

Jenkins can be migrated to CircleCI with a bit of effort.  You can see some info [here](https://circleci.com/docs/1.0/migrating-from-jenkins/)

**Q: What might the developer experience and workflow look like? Will developers be able to have full access to investigate and resolve CICD pipeline issues, for example? Will they be able to define and deploy apps to dev environments with zero ops involvement?**

Developers will be able to build and run containers locally.

Once their code is pushed to remote repo / merged to proper branch, CICD will build and publish (upload to private repo) container.

CICD will take care for development deployments. For any other deployments (qa, demo, stage, production, ....) we will be using `Helm`.

**Q: What technical gaps, limitations or technical challenges were encountered with the technology, tooling or process, during the spike?**

Understanding the new Workflow process in v2.0 over the sequential build and deploy process in v1.0. Overall the advantages of the new Parallel job runs and allowing for greater control over running. Once the initial hurdle of syntax and what will run and requires additional privileges is overcome, getting things running in v2.0 is more usable in a production environment. This changes the view that CircleCI had in v1.0 where it would not be chosen to run in a production environment due to its limitations.
