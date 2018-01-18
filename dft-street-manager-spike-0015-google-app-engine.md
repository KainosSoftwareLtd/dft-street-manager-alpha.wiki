# Google App Engine
This ODP describe the design, implementation and learnings from spike STREEWORK-200.

### Issues/Challenges encountered
During my research, I found out that Google App Engine might not be designed for soultions we aim to build.

In Two-Tier application approach you have publicly available part, and private part (which is not exposed to public). GAE doesn't support the latter - eveything is public by design and available under *appspot.com* domain. TLS is supported by default, but that doesn't reflect private application components *at all*. I couldn't also find a way to *not assign* public IP address to the service. This is not as flexible as ie. AWS ElasticBeanstalk solution, where you are much more flexible.

I'm under impression, that this solution might be good if you wan't to build busines card for company or event. Or the one that doesn't require private backend.

Application deployment process looks very easy - it is just a matter of writing proper `app.yaml`. Deployments are done invoking `gcloud app deploy` command.

I had some troubles running [demo API service](https://github.com/michalschott/go-restful-api-example). It was very hard to debug, why it wasn't operational - gave up after a hour of investigation.
