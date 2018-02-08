# Technical spike - Managed authentication investigation Google Firebase

[Jira](https://kainosstreetworks.atlassian.net/browse/STREEWORK-399)

## Introduction

This is a technical spike to review [Google Firebase](https://firebase.google.com/products/auth/) to see if it could be used in our application for authentication and authorisation.

## Questions to answer:

* _How would we integrate with our applications?_
* _How would we configure it?_
* _Does it support:_
    * _2FA (from Phil and Threat model workshop)_ - 
    * _Ability to style login (GDS GOV.UK styles, need some customisation)_ - 
    * _Non-javascript support (preferable, I know Azure B2C doesn't support this)_ - 
    * _Ability to pre-register or invite specific users by email_ - 
    * _Authorisation/Directory services (so we can identity users roles for permission checking)_ - 
## Details

**Useful links:**

## Conclusion

TODO

## Further questions

**These are questions we should answer before using in production:**
* How could we migrate users out of Firebase if we moved authentication providers?
* How do we monitor usage? (especially failures/errors)
* Verify we can style login and notifications to GDS standards with PoC