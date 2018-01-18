# Google App Engine
This ODP describe the design, implementation and learnings from spike STREEWORK-225.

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

### Issues/Challenges encountered
* No 100% Terraform Coverage
* ARM templates are hard to debug
* Limited configure options when using Linux in the background (ie. can't use private networking)
