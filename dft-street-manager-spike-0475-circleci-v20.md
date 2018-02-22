# Continuous Integration Circle CI v1.0 to v2.0
This ODP describe the design, implementation and learnings from spike STREEWORK-475.

## Introduction

To start off Wikipedia's definition of `Continuous Integration` "is … the practice, in software engineering, of merging all developer working copies with a shared mainline several times a day." Circle CI doesn't need to be administrated or have a dedicated server. Circle CI offers both free plans to support open source projects and Enterprise on-premises plans.  You get one build container free WITHOUT LIMITS.  The open source free plan offers use of one private repository.  Benefits of Circle CI are that it caches requirements installation.  You can enable an SSH feature for troubleshoot/debugging containers.  It enables minimal configuration to get up and running.  The platform will run on pretty much any language but the officially supported versions are Python, Node.js, Go 1.5.3 (Golang), Haskell 7.4, Java JDK+, PHP 5, Ruby/Rails 1.8+, Scala 0.13.11+.  Supports the widely adopted YAML syntax.  Enterprise is restricted to using the single build image Trusty 14.04 Ubuntu where the open source free versions currently support 2 builds Precise 12.04 and Trusty 14.04 for machine build images and there is a paid version for Mac OSx. Circle CI does offer a fully featured API which is compatible with v1.0 and v2.0 of the product.  CircleCI will work with Github, Bitbucket, AWS CodeDeploy/EC2, Azure, Google GKE, Heroku, SSH, Docker, dedicated server, Jira, HipChat, Slack.  The Enterprise paid version now uses v2.0 of Circle CI.  Currently Window builds are not supported but Android and iOS are. There is no requirement to use your own custom base image to get started. 

## Prerequisites for this comparison
This project consisted of Docker images for the Web front end with a backend API and PostGIS database.  Also there was a requirement for a separate Geoserver Docker image which will also link to the backend PostGIS database.  Circle CI has a build image with Google gcloud SDK which is used along with a preconfigured service principal account for api access which will allow the initial build with Terraform to configure the backend bucket and Kubernetes Cluster.  Google Container Registry was configured to hold the docker images.  Currently we have chosen Google as the provider due to it's maturity of the Kubernetes platform.  

### v1.0 Features and Info

Offers support for Python, Node.js, Go (Golang), Haskell, Java, PHP, Ruby/Rails, Scala languages.  Will run on all languages.  The CircleCI has an API which is a RESTful, fully-featured API that allows you to access all information and trigger all actions in Circle CI with the exception of billing functions.  The API (currently v1.1) has access to projects, build and artefacts.  It has a free plan even for a business account.  You can enable SSH for debugging/advanced troubleshooting.  Builds are completed in a sequential manner.   It requires minimal configuration to get up and running with a project in Github or Bitbucket. You can only run tests on Linux or Mac OSx sequentially.  Enterprise features though have been migrated to v2.0 of the product which allow a dedicated server to be used. CircleCI give a clear view of the configuration file used, enabling SSH debug, Summary tasks.  Email notifications for the build outcomes are automatically configured and while the configuration options are few, the out of box experience is pleasant.  Advanced configuration settings often missing in the documentation and often you must rely on support forums.  Environment variables can be configured globally within the Web application or individually within the Linux or Mac Osx build machine using the circle.yml. Some programs and utilities are pre-installed on CircleCI, but anything else required by your build must be installed in the dependencies section. Your project’s dependencies will be cached for the next build, so that they only need to be fully downloaded and installed once. When you have a PR that is being checked but then you push new changes to that same branch the first build needs to be completed before it can run the check with new changes.

circle.yml example
Basic flow is
```
machine: # build out machine Environment Variables and Dependency applications to perform tasks
  environment:
    PATH: "${HOME}/bin:${PATH}"
    TERRAFORM_VERSION: 0.11.2
    HELM_VERSION: 2.8.0
    PYTHONPATH: ${PYTHONPATH}:${HOME}/google_appengine
    COMPUTE_ZONE: europe-west2-a
  dependencies:
    pre: # Name the tasks
    - echo ${GOOGLE_CREDENTIALS} | base64 --decode > ${HOME}/cicd.json
    - gcloud --quiet version
    - sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update #Updates to 1.8.9
    - sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update kubectl
    - echo $(grep client_email ${HOME}/cicd.json |cut -d\" -f4)
    - gcloud config set project $(grep project_id ${HOME}/cicd.json |cut -d\" -f4)
    - gcloud config set compute/zone ${COMPUTE_ZONE}
    - gcloud auth activate-service-account $(grep client_email ${HOME}/cicd.json |cut -d\" -f4) --key-file=${HOME}/cicd.json
deployment: # Now do something with that deployment
  build: # Name of your deployment process
    branch: develop #what branch you want to run on
    commands: # Run something to build out the environment
      - cd terraform && ./deploy.sh && cd ..
      - echo Terraform DB Address $(terraform output db_address)
      - echo Terraform Info  $(terraform output kubectl_config_cmd)
      - gcloud container clusters get-credentials ${KUBERNETES_CLUSTER_NAME} --zone ${COMPUTE_ZONE} --project ${PROJECTID} && cd kubernetes/cluster_bootstrap && ./bootstrap.sh && cd ../../
test:
  override:
  - echo "test" #some sort of test that will complete as successful
```

### v2.0 Features and Info

Offers support above in v1.0 with the addition of Workflows which allows for blue/green deployments.  Workflows can be run in sequential, parallel, fan-in/fan-out, and workspace forwarding modes.  The RESTful API v1.1 currently does not support for Workflows but that functionality is being worked on.  In v1.0 you only had the ability to run sequential tasks.  The utilization of containers run faster and efforts were made to prevent them from sitting idle.  Jobs are broken into steps within a job to be run to your liking giving you far greater flexibility to get the build to run the way you want it.  Docker images can be public or private with no restrictions or differences in application versions.   Architecture changed from the project build circle.yml configuration file to migrating the initial build to .circleci/config.yml.  One of the requirements of v2.0 is that you need to specify version 2 in your config file.  The number of jobs is determined by the number of containers configured in your plan.  So if you only have 4 containers then you can only run 4 jobs at once.  You always have the ability to run jobs sequentially.  Fan-in/Fan-out allows you to run all of your multiple jobs waiting for the jobs to complete before running the dependent job.  CircleCI v2.0 allows blacklisting of branches in the build process. Contexts can be configured. Contexts provide a mechanism for securing and sharing environment variables across projects. The environment variables are defined as name/value pairs and are injected at runtime.

Security features are improved upon and more info obtained [here](https://circleci.com/docs/2.0/security/).  CircleCI uses HTTPS or SSH for all networking in and out of the service including from the browser to its services application, from the services application to the builder fleet, from the CircleCI builder fleet to your source control system, and all other points of communication.

[Scheduling](https://circleci.com/docs/2.0/nomad/) is provided through the use of [Nomad](https://www.hashicorp.com/blog/nomad-announcement/). 

You can use your own [VM-Service Image](https://circleci.com/docs/2.0/vm-service-custom-images/) so that you can save time rather than downloading the same dependencies repeatedly.  

The CircleCI Docker Layer Caching feature allows builds to reuse Docker image layers from previous builds. Image layers are stored in separate volumes in the cloud and are not shared between projects. Layers may only be used by builds from the same project. For additional information about how the secure environment is created, see the [Docker Layer Caching](https://circleci.com/docs/2.0/docker-layer-caching/) and [Running Docker Commands](/docs/2.0/building-docker-images/) documents.

.circleci/config.yml example
Basic flow is
```version: 2 # Needed for support debugging purposes

jobs: # Define Build Tasks
  terraform: # The job name
    machine: true # This is to use the Machine Build similar to v1.0 circle.yml
    environment: # Define some Environment Variables specific to this machine build
      TERRAFORM_VERSION: 0.11.3
      CLOUDSDK_CORE_DISABLE_PROMPTS: 1
      COMPUTE_ZONE: europe-west2-a
    steps: # Now get ready to run some BASH
      - run: echo 'export PATH=${HOME}/bin:$PATH' >> $BASH_ENV #required in v2.0 to use BASH
      - checkout #self explanatory
      - run:
          command: |
            if [ ! -f ${HOME}/bin/terraform ]; then curl -O https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION}/terraform_${TERRAFORM_VERSION}_linux_amd64.zip && unzip -o terraform_${TERRAFORM_VERSION}_linux_amd64.zip -d ${HOME}/bin; fi
            echo ${GOOGLE_CREDENTIALS} | base64 --decode > ${HOME}/cicd.json
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update
            sudo /opt/google-cloud-sdk/bin/gcloud --quiet components update kubectl
            gcloud config set project $(grep project_id ${HOME}/cicd.json |cut -d\" -f4)
            gcloud config set compute/zone ${COMPUTE_ZONE}
            gcloud auth activate-service-account --key-file=${HOME}/cicd.json
            cd terraform && ./deploy.sh
workflows: # Now do something with those defined builds. You can use only/ignore for branching logic
  version: 2 # Must be specified for debugging purposes
  build-release-deploy: #call it whatever you want
    jobs: # self explanatory
      - terraform # Name of the build above
```


### Required CICD tooling, code

Cloud based and well integrated with GitHub.  Credentials can be stored securely for use with the code.  


### FAQ
**Q: [Can I use Workflows with CircleCI 1.0](https://circleci.com/docs/2.0/faq/#can-i-use-workflows-with-circleci-10)?**

This feature only exists on CircleCI 2.0. In order to use Workflows, you must first be building on CircleCI 2.0.  

**Q: [Can I use Workflows with the Installable CircleCI](https://circleci.com/docs/2.0/faq/#can-i-use-workflows-with-the-installable-circleci)?**

Yes, Workflows are available in CircleCI as part of the 2.0 option for enterprise clients. Refer to the [Administrator’s Overview](https://circleci.com/docs/2.0/overview) for installation instructions.

**Q: [Is it possible to split the config.yml into different files](https://circleci.com/docs/2.0/faq/#can-i-build-fork-prs-using-workflows)?**

Splitting config.yml into multiple files is not yet supported.

**Q: [Can I build fork PR’s using Workflows](https://circleci.com/docs/2.0/faq/#can-i-use-workflows-with-the-installable-circleci)?**

We do not support fork PR’s yet.

**Q: [What time zone is used for schedules](https://circleci.com/docs/2.0/faq/#what-time-zone-is-used-for-schedules)?**

Coordinated Universal Time (UTC) is the time zone in which schedules are interpreted.

**Q:  Do the machine builders store any state?**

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

**Q: How much of the solution can be covered by IaaC tooling? What gaps are there? What tools/approaches are available to plug those gaps?**

While we are building the services initially on Google, the design is to be able to be portable between other services offered by Microsoft and Amazon. 

**Q: What would the patching process look like? How could this be achieved without impacting service?**

Application patching process is no different than any usual release.

Kubernetes-As-A-Service - provider takes care about infrastructure patches

**Q: What technical gaps, limitations or technical challenges were encountered with the technology, tooling or process, during the spike?**

Understanding the new Workflow process in v2.0 over the sequential build and deploy process in v1.0.  Overall the advantages of the new Parallel job runs and allowing for greater control over running.  Once the initial hurdle of syntax and what will run and requires additional privileges is overcome, getting things running in v2.0 is more usable in a production environment.  This changes the view that CircleCI had in v1.0 where it would not be chosen to run in a production environment due to its limitations.