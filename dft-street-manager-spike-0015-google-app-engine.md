# Google App Engine
This ODP describe the design, implementation and learnings from spike STREEWORK-200.

### High-Level PoC Design

### Internet publishing approach

### Implementation Tooling

### Application rolling-update approach

### Application scale-up & scale down approach

### Required CICD tooling, code

### Production Operational management considerations

**Q: How are the servers patched?**

**Q: How are the servers & services monitored?**

**Q: What tools/approaches are available to detect and troubleshoot k8s cluster issues? Distributed system debugging can be extremely painful; does the abstraction provided by k8s potentially increase this pain?**

**Q: How are admin user logins managed across the servers?**

**Q: How do you store and manage secrets within the solution? Are there any limitations of the inbuilt secrets management solution?**

**Q: Certificates - what TLS certificates are deployed internally and externally.  How are these managed, replaced, when do they expire, what is the cert authority, etc?**

**Q: Add any other consideration**

### Issues/Challenges encountered
