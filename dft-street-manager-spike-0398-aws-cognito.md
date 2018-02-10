# Technical spike - Managed authentication investigation AWS Cognito

[Jira](https://kainosstreetworks.atlassian.net/browse/STREEWORK-398)

## Introduction

This is a technical spike to review [AWS Cognito](https://aws.amazon.com/cognito/) to see if it could be used in our application for authentication and authorisation.

## Questions to answer:

* _How would we integrate with our applications?_
    * OAuth2 as an identity provider (support Oauth 2.0, SAML 2.0, and OpenID Connect, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html))
* _How would we configure it?_
    * AWS CLI and Management Console ([here](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/index.html)), also supported by Terraform (see [here](https://www.terraform.io/docs/providers/aws/r/cognito_identity_pool.html))
* _Does it support:_
    * _2FA (from Phil and Threat model workshop)_ - Yes, SMS and time-based one-time password (TOTP), see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html)
    * _Ability to style login (GDS GOV.UK styles, need some customisation)_ - Yes, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-ui-customization.html), need to confirm if can be customised enough for GDS styles
    * _Non-javascript support (preferable, I know Azure B2C doesn't support this)_ - No, requires JS for OAuth redirect posts (same as most OAuth providers)
    * _Ability to pre-register or invite specific users by email_ - Yes, via AdminCreateUser API (see [here](https://aws.amazon.com/about-aws/whats-new/2016/10/amazon-cognito-introduces-administrator-creation-of-users-in-your-user-pools/)) you can populate and invite users.
    * _Authorisation/Directory services (so we can identity users roles for permission checking)_ - Yes, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-user-groups.html). "The groups that a user is a member of are included in the ID token provided by a user pool when a user signs in"

## Conclusion

AWS Cognito could be used and supports the main functionality we require.

The implementation would ressemble a standard OAuth2 authentication setup, setting up an AWS Cognito User Pool with our application users and our web applications directing to Cognito customised login to authenticate. Upon successful authentication the applications would issue user a session token in cookie for future requests, which would also store group memberships for RBAC permissions.

Additionally it supports federated authentication (see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-identity.html)), which means we could configure it to allow LHAs/Promoters own Active Directory systems to login, providing SSO for those users.

**Useful links:**
* Node sample app blog - https://aws.amazon.com/blogs/mobile/amazon-cognito-in-your-node-js-web-app/
* Node sample app source - https://github.com/awslabs/cognito-sample-nodejs
* SpaceFinder reference app - https://github.com/awslabs/aws-serverless-auth-reference-app

## Further questions

**These are questions we should answer before using in production:**
* How could we migrate users out of Cognito if we moved authentication providers?
* How do we monitor Cognito usage? (especially failures/errors)
* Verify we can style login and notifications to GDS standards with PoC
    * Check No-JS support
* Do they use links (only) or can you configure them to send 1-time value in regular text? (please go the portal and enter this value. Some users do not want, Cognito does offer [customisation](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools-working-with-aws-lambda-triggers.html#cognito-user-pools-lambda-trigger-syntax-custom-message) but need to check)
* Can we control which MFA options users are allowed (e.g. disable TOTP for all users)