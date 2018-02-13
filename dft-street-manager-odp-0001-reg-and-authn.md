# Registration and Authentication

Street Manager has integrity and non-repudation needs, and some confidentiality needs. Therefore it needs a way to validate the identities of the people who are granted access, and to check those identities at the point of use.

Registration is the process of validating the identity of a person or organisation and securely issuing credentials to the validated person or organisation. Authentication is the process of using those credentials to check identity at the point of use by a person or by a system trusted by the organisation.

This spike will cover options for registration and authentication.

We tackle the two together because credentials are no use unless you are confident that you have issued them to the person or organisation whose real-world identity you checked.

Street Manager will be a publisher of open data. Since this introduces no ID val or authentication needs, we do not discuss this below.

## Communities of users

In all cases, direct users work for organisations, and organisations are the legally and commercially responsible parties. We care about the identity of the organisation. We care that a user works for a particular organisation, and we need to persist that identity for audit purposes and potentially to enforce authorisation policies.

Here are the communities of users and the organisation roles that they play in the street works process.

* DfT
    * Aggregator - for analysis and policy
    * Application support (possibly)
* Local authority
    * LHA
    * Promoter, e.g. for carriageway repairs
* Other public body
    * Aggregator - TfL, TfGM. (These bodies aggregate streetwork and other travel information for operational control and public information.)
    * Publisher - Highways England. (Highways works will not be mastered in Street Manager.)
* Private company
    * Promoter, for a range of utilities.
    * Contractors to promoters, doing the work. (Client may be Local Authority or a utility.)
    * Contractor to DfT providing application support.
* Developers
    * Aggregator - usually via API, e.g. journey planners

We assume that Street Manager has no responsibility to enforce policies on people or systems who are not direct users of the system. Also, we do not support dynamic delegation, as might happen with a citizen/agent model. Therefore, we only need authenticate simple identities ("fred"), not delegated identities ("joe on behalf of fred").

## Options

### GOV.UK Verify

This provides strong authentication against a real-world identity. But it provides no validation of companies and no validation that a user works for a company.

Why not use it just for authentication? Because it would require users to sign up, which is not trivial, and because it would require a matching process that would occasionally fail and require workarounds.

### Gov Gateway

This is due to be retired in 2018, and is deprecated. It does not verify organisations. It supports modelling the employee relationship. So once we had bootstrapped a single user in an organisation, we could use Gov Gateway to validate, issue credentials to the other users within that organisation.

### Organisation's own directory: DfT, LA, Private company

Each of these can address only one small user community. Within that scope, it does provide a full solution and results in no additional burden on users in terms of new credentials. It also provides for fast revocation if a user leaves employment. So it is worth considering for application support roles.

### Custom ID validation process plus social login

It is possible to combine a custom ID validation process with an existing electronic identity, if that identity is also an address. (So that validated person can verify the correct address is being used.) This is true of Outlook.com, Facebook, Google and others. There are aggregators that offer a single API over common social logins.

This is a low burden on the user. However, peoples' social logins are tempting targets for account takeover, and Street Manager would run the risk of being collateral damage in that. It might also be a barrier to take-up with some organisations.

### Custom ID validation process plus new credentials just for Street Manager

This is an additional burden on users who may already have some of the credentials listed above. However, a custom service allows us to meet our security goals with relatively low cost and relatively low risk.

New credentials can be issued and checked in the following ways:

* Authentication as a Service, available from various specialist providers (e.g. Gemalto, Onelogin), and from public cloud providers e.g. Azure B2C and AWS ???
* Deploying own instance of off-the shelf server software, e.g. CAS, OpenAM
* Custom software, using generic cloud services and pre-existing security libraries, e.g. Elasticache and Spring Security
* Combinations of the above

In all cases, the options generate credentials, capture credentials, check credentials, maintain a store of current sessions. They may addtionally support multi-factor credentials, and most services and packages can also store information that can be used in enforcing authorisation policies. Finally, some packages and services can enforce simple authorisation policies. (This is the topic of another ODP.)

We examine these options in more detail, below.

## Validating organisation identity and inviting users

Leaving aside open data, the legitimate users of Street Manager work for one of a small number of organisations: Local Highway Authorities and Statutory Undertakers.

There is already an offline process for maintaining a register of these organisations, which is used as part of the EToN protocol. It is supervised by GeoPlace. GeoPlace also maintains contact details for a responsible person in each such organisation.

We can use those people to bootstrap the registration of users within their organisations. For each organisation,

1.  DfT delivers single-use, time-limited credentials to the responsible person. (Details TBC. Security case may call for use of two factors delivered to separate contact points, or one factor but with face-to-face handover.)
2.  Responsible person authenticated using single-use credentials and creates new credentials online. (Details TBC. Security case may call for one or two factors.)
3.  Responsible person invites other users using internal e-mail containing single-use, time-limited credentials. Responsible person also grants roles to those others.
4.  Each additional logs in with single-use credentials, and creates a new password, subject to minimum complexity requirements. Their username will be the e-mail address used to invite them.
5.  Subsequently, the responsible person will be able to change permissions for users within the same organisation, up to and including revocation of all credentials. For robustness, we expect the responsible person will give user management rights to at least one other person in the same organisation.

## Authentication service features

Our mandatory requirements for the authentication service are all programmatic (API).

1.  Support e-mail address as account ID.
2.  Support basic attributes per account: a unique for all time opaque ID, current state of the account.
2.  Support generated account ID.
3.  Support creation of accounts in advance of credentials.
2.  Generate and validate single-use, time-limited credentials for initial account creation.
3.  Check password policy and register a password. (Validate and register a smartphone with a suitable app as a second factor.)
4.  Locking account after N failed authentication attempts.
5.  Locking or deleting account on admin action.
6.  Generate and validate single-use, time-limited credentials for initial account retrieval.
7.  Create audit trail of all the above, such that it is possible to protect the audit trail from tampering.
8.  Support 2FA.
9.  Support configuring mandatory 2FA per account.

The project could create its own presentation (pages, e-mails) for registration and authentication, or we could use an out-of-box implementation, subject to the following minimal conditions.

1.  Must be able to style pages according to GDS.
2.  Pages must function.
3.  Invitation and account recovery mails must support split delivery of single-use credentials (so intercepting one e-mail does not allow account take-over).
4.  Invitation and account recovery e-mails must be configurable _not_ to include links.

## Options for implementing Street Manager's own user authentication scheme

STEVEN / ALI? Add whatever you like. Feel free to delete ForgeRock.

### AaaS that Comes with Cloud

Should we let this influence our choice of cloud?

### AaaS Gemalto

### Package ForgeRock

### Package Okta

### Custom from parts

Hard to say much until chosen dev platform. Apart from using cache as a service for session.

### Node implementation

Useful links:
* [Passport](http://passportjs.org/) - node auth library
* [node-oauth2-server](https://github.com/oauthjs/node-oauth2-server) - [examples](https://github.com/oauthjs/express-oauth-server), [blog implementation](https://blog.cloudboost.io/how-to-make-an-oauth-2-server-with-node-js-a6db02dc2ce7)
* [oauth2orize](https://github.com/jaredhanson/oauth2orize) - [examples](https://github.com/gerges-beshay/oauth2orize-examples), [blog implementation](https://rwlive.wordpress.com/2014/05/26/oauth2-authorization-grant-flow-using-oauth2orize-express-4-and-mongojs/)

## Credentials for systems integration

For API integrations with e.g. works planning systems, we need to check that the server calling us does represent the organisation that it claims to.

Certs.

ALI
