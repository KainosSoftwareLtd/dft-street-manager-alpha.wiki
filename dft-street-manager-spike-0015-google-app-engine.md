# Google App Engine
This ODP describe the design, implementation and learnings from spike STREEWORK-200.

### FAQ
**Q: How would we automate the testing & deployment of our apps - ie what are the industry/community-recommended approaches for CICD within this domain?**

Application deployment process looks very easy - it is just a matter of writing proper `app.yaml`. Deployments are done invoking `gcloud app deploy` command. Theres no easy way to separate applications via environments.

Not beeing able to launch docker containers makes testing much harder and build process is less consistent.

**Q: What might the developer experience and workflow look like? Will developers be able to have full access to investigate and resolve CICD pipeline issues, for example? Will they be able to define and deploy apps to dev environments with zero ops involvement?**

Probably not, because the idea of PaaS is that you upload you application source code as a bundle and the cloud does everything for you (build and deploy).

**Q: How much of the solution can be covered by IaaC tooling? What gaps are there? What tools/approaches are available to plug those gaps?**

Due to other limitations we skipped this step.

**Q: What would the patching process look like? How could this be achieved without impacting service?**

Consider patch as a regular deployment.

**Q: Are internal services deployed with TLS enabled? If not, is it an option?**

Every service is publicly exposed and available under *appspot.com* domain with TLS enabled by default.

**Q: Is it possible to use acls/security groups to whitelist trusted IPs/ports at the perimeter? eg locking down cluster/apps in dev environments to Kainos IPs only**

Due to other limitations we skipped this step.

**Q: Can the service provide fully automatic auto-scaling (and auto-healing)?**

Yes, that's builded in.

**Q: How does outbound internet access work, eg for third party API calls? Do outbound calls originate from a fixed IP, to allow IP whitelisting on the remote side?**

You will have to provide and maintain your own NAT instance and adjust routing.

**Q: What technical gaps, limitations or technical challenges were encountered with the technology, tooling or process, during the spike?**

During our research, we received the impression that Google App Engine may not be designed for Enterprise-grade solution we aim to build.

In Two-Tier application approach you have publicly available part, and private part (which is not exposed to public) - this kind of application can not be build using this service.

I'm under impression, that this solution might be good if you're a small agile startup, and don't need/want to care about having flexibility around security and deployment approaches - for instance, if you're fine deploying all your apps/services as public facing, then GAE might be an ideal fit.  

We had issues running [a sample API service](https://github.com/michalschott/go-restful-api-example). These issues proved to be extremely difficult to troubleshoot - we eventually ran out of time on this spike, so were forced to abandon troubleshooting and move onto another spike.

There is no possibility to use PostgreSQL database in private network, but you can authorise external network access.