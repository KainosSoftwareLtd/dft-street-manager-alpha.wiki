# Technical spike - Managed authentication investigation AWS Cognito

[Jira](https://kainosstreetworks.atlassian.net/browse/STREEWORK-398)

## Introduction

## Questions to answer:

* _How would we integrate with our applications?_
    * OAuth2 as an identity provider (support Oauth 2.0, SAML 2.0, and OpenID Connect, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-identity-pools.html))
* _How would we configure it?_
    * AWS CLI and Management Console ([here](https://docs.aws.amazon.com/cli/latest/reference/cognito-idp/index.html)), also supported by Terraform (see [here](https://www.terraform.io/docs/providers/aws/r/cognito_identity_pool.html))
* _Does it support:_
    * _2FA (from Phil and Threat model workshop)_ - Yes, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-mfa.html)
    * _Ability to style login (GDS GOV.UK styles, need some customisation)_ - Yes, see [here](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-app-ui-customization.html), need to confirm if can be customised enough for GDS styles
    * Non-javascript support (preferable, I know Azure B2C doesn't support this)
    * Ability to pre-register or invite specific users by email
    * Authorisation/Directory services (so we can identity users roles for permission checking)

## Details

## Conclusion

TODO