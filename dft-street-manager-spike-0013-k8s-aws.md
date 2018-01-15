# AWS Self-managed K8s
This ODP describe the design, implementation and learnings from spike STREEWORK-198.


### High-Level PoC Design
- High-level diagram, including:
- components
- network(s)
- denote public frontends and private backends (including sql) 


### Internet publishing approach
- how are frontend services published to internet clients (dns, load-balancing, etc)

### Implementation Tooling

### K8s cluster reconfiguration approach


### K8s cluster scale-up and scale-down approach

### Application rolling-update approach

### Application scale-up & scale down approach


### Required CICD tooling, code


### Production Operational management considerations
- How are the servers patched?
- How are the servers & services monitored?
- What tools/approaches are available to detect and troubleshoot k8s cluster issues? Distributed system debugging can be extremely painful; does the abstraction provided by k8s potentially increase this pain?
- How are admin user logins managed across the servers?
- What is required to implement cluster self-healing?
- What additional configuration code is required to operate a production-grade cluster?
- How do you store and manage secrets within the solution? Are there any limitations of the inbuilt secrets management solution?
- Certificates - what SSL certificates are deployed internally and externally.  How are these managed, replaced, when do they expire, what is the cert authority, etc?
- Add any other consideration



### Issues/Challenges encountered 