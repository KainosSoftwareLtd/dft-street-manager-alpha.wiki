# Technical spike - Managed authentication investigation Google Firebase

[Jira](https://kainosstreetworks.atlassian.net/browse/STREEWORK-399)

## Introduction

This is a technical spike to review [Google Firebase](https://firebase.google.com/products/auth/) to see if it could be used in our application for authentication and authorisation.

Firebase is a collection of products Google offers to aid rapid development of applications, mainly focused on mobile apps. Firebase Authentication is offered as a simple way to add authentication to Google App Engine applications.

Firebase Auth has been used in Kainos, generally in iOS applications.

## Questions to answer:

* _How would we integrate with our applications?_ via [Firebase SDK Authentication](https://firebase.google.com/docs/auth/web/password-auth) using Password provider.
* _How would we configure it?_ - Via Firebase Admin site. There are limited Admin functions via SDK and it is unlikely we can automate the configuration (see [here](https://firebase.google.com/docs/auth/custom-email-handler))
* _Does it support:_
    * _2FA (from Phil and Threat model workshop)_ - Sort of, it supports SMS verification via one time tokens, but it requires JavaScript (see [here](https://firebase.google.com/docs/auth/web/phone-auth)). 2FA does not work with standard user/pass provider (see [here](https://github.com/firebase/firebaseui-web/issues/285)). Google account provider can allow 2FA but this is unlikely to be acceptable. We could add 2FA around Firebase auth, but it would be additional work.
    * _Ability to style login (GDS GOV.UK styles, need some customisation)_ - Yes, but this rules out using FirebaseUI (full drop in auth UI) and we would create and manage our own login/password reset screens. Firebase would then just manage sessions and password reset emails. You can customise the email templates in the Firebase admin (see [here](https://firebase.google.com/docs/auth/custom-email-handler)).
    * _Non-javascript support (preferable, I know Azure B2C doesn't support this)_ - Yes, via [Firebase SDK Authentication](https://firebase.google.com/docs/auth/web/password-auth), however this requires creating our own login/password reset screens.
    * _Ability to pre-register or invite specific users by email_ - Yes, although not an invitation and we would have to send our own notifications and force password reset, see [here](https://firebase.google.com/docs/auth/admin/manage-users) for admin functions to create users.
    * _Authorisation/Directory services (so we can identity users roles for permission checking)_ - No, Firebase authentication only provides authentication and session management. We would need to manage user roles using the unique id (see [here](https://firebase.google.com/docs/auth/admin/manage-users) for an example app that does this via roles in NoSQL store)

## Conclusion

Firebase Authentication would not be suitable for our application, as it's main approach is to maintain authentication on the client side via JavaScript. This makes it aimed at providing authentication for single page apps (e.g. AngularJS) and mobile applications where the client can be in consistent communication with Firebase, with server side functions restricted to verifying user auth state.

While it is possible to use REST APIs to implement server side auth, it is clunky and removes most of the advantages (see [here](https://medium.com/front-end-hacking/firebase-authentication-the-secure-way-a5d135c22b41)).

We could only use it if we accepted the limitation that the site can only be accessed by users with JavaScript enabled on modern browsers. Using this would have the advantage of handling session validation for us, which avoids needing that in application as we can call Firebase in application to verify the user has a valid session.

There are also other issues:

* It does not cover user groups, so we would need to manage and store user roles ourselves
* Does not invite users, only creates them and offers email verification/password reset function. We would need to send invitations
* Password provider (basic username/password auth not relying on external auth like a Google Account) does not provide a UI, so we would need to create and host our own login/reset screens
* There are usage limits, see [here](https://firebase.google.com/docs/auth/limits), free tier only allows 150 password reset emails a day). We would most likely need to purchase Firebase Flame/Blaze plans for auth (see [here](https://firebase.google.com/pricing)) which comes with other things like storage. 

**Useful links:**
* Node passport auth library with firebase - https://www.npmjs.com/package/passport-firebase-auth
* Node Firebase base - pattern 2 for server side - https://firebase.googleblog.com/2013/03/where-does-firebase-fit-in-your-app.html
* Server side auth - https://stackoverflow.com/questions/46626585/how-to-authenticate-a-firebase-user-from-server-without-client-side-auth
* Admin SDK REST Token usage - https://stackoverflow.com/questions/42927643/firebase-rest-auth-when-creating-token-with-node-js-admin-sdk

## Further questions

**These are questions we should answer before using in production:**
* How could we migrate users out of Firebase if we moved authentication providers?
* How do we monitor usage? (especially failures/errors)
* Verify we can style login and notifications to GDS standards with PoC