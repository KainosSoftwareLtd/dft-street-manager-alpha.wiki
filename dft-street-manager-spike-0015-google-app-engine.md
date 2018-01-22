# Google App Engine
This ODP describe the design, implementation and learnings from spike STREEWORK-200.

### FAQ
**Q: How would we automate the testing & deployment of our apps - ie what are the industry/community-recommended approaches for CICD within this domain?**

**Q: What might the developer experience and workflow look like? Will developers be able to have full access to investigate and resolve CICD pipeline issues, for example? Will they be able to define and deploy apps to dev environments with zero ops involvement?**

**Q: How much of the solution can be covered by IaaC tooling? What gaps are there? What tools/approaches are available to plug those gaps?**

**Q: What would the patching process look like? How could this be achieved without impacting service?**

**Q: Are internal services deployed with TLS enabled? If not, is it an option?**

**Q: Is it possible to use acls/security groups to whitelist trusted IPs/ports at the perimeter? eg locking down cluster/apps in dev environments to Kainos IPs only**

**Q: Can the service provide fully automatic auto-scaling (and auto-healing)?**

**Q: How does outbound internet access work, eg for third party API calls? Do outbound calls originate from a fixed IP, to allow IP whitelisting on the remote side?**

**Q: What technical gaps, limitations or technical challenges were encountered with the technology, tooling or process, during the spike?**

During my research, I found out that Google App Engine might not be designed for soultions we aim to build.

In Two-Tier application approach you have publicly available part, and private part (which is not exposed to public). GAE doesn't support the latter - eveything is public by design and available under *appspot.com* domain. TLS is supported by default, but that doesn't reflect private application components *at all*. I couldn't also find a way to *not assign* public IP address to the service. This is not as flexible as ie. AWS ElasticBeanstalk solution, where you can ie. decide in which network app should reside.

I'm under impression, that this solution might be good if you wan't to build busines card for company or event. Or the one that doesn't require private backend.

Application deployment process looks very easy - it is just a matter of writing proper `app.yaml`. Deployments are done invoking `gcloud app deploy` command.

I had some troubles running [demo API service](https://github.com/michalschott/go-restful-api-example). It was very hard to debug, why it wasn't operational - gave up after a hour of investigation.
