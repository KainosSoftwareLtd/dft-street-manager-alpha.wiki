# Technical spike - Managed authentication investigation Google Firebase

[Jira](https://kainosstreetworks.atlassian.net/browse/STREEWORK-399)

## Introduction

This is a technical spike to review [Google Firebase](https://firebase.google.com/products/auth/) to see if it could be used in our application for authentication and authorisation.

## Questions to answer:

* _How would we integrate with our applications?_ via [Firebase SDK Authentication](https://firebase.google.com/docs/auth/web/password-auth) using Password provider.
* _How would we configure it?_ - Via Firebase Admin site. There are limited Admin functions via SDK and it is unlikely we can automate the configuration (see [here](https://firebase.google.com/docs/auth/custom-email-handler))
* _Does it support:_
    * _2FA (from Phil and Threat model workshop)_ - No, 2FA does not work with standard user/pass provider (see [here](https://github.com/firebase/firebaseui-web/issues/285)). Google account provider can allow 2FA but this is unlikely to be acceptable. In theory we could add 2FA around Firebase auth, but it would be additional work.
    * _Ability to style login (GDS GOV.UK styles, need some customisation)_ - Yes, but this rules out using FirebaseUI (full drop in auth UI) and we would create and manage our own login/password reset screens. Firebase would then just manage sessions and password reset emails. You can customise the email templates in the Firebase admin (see [here](https://firebase.google.com/docs/auth/custom-email-handler)).
    * _Non-javascript support (preferable, I know Azure B2C doesn't support this)_ - Yes, via [Firebase SDK Authentication](https://firebase.google.com/docs/auth/web/password-auth), however this requires creating our own login/password reset screens.
    * _Ability to pre-register or invite specific users by email_ - Yes, although not an invitation and we would have to send our own notifications and force password reset, see [here](https://firebase.google.com/docs/auth/admin/manage-users) for admin functions to create users.
    * _Authorisation/Directory services (so we can identity users roles for permission checking)_ - No, Firebase authentication only provides authentication and session management. We would need to manage user roles using the unique id (see [here](https://firebase.google.com/docs/auth/admin/manage-users) for an example app that does this via roles in NoSQL store)

## Conclusion

TODO

**Useful links:**
* Node passport auth library with firebase - https://www.npmjs.com/package/passport-firebase-auth

## Further questions

**These are questions we should answer before using in production:**
* How could we migrate users out of Firebase if we moved authentication providers?
* How do we monitor usage? (especially failures/errors)
* Verify we can style login and notifications to GDS standards with PoC