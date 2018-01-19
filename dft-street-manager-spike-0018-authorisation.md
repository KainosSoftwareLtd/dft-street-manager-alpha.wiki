# Authorisation

Street Manager will contain data for each statutory undertaker and each Local Highways Authority in England. Therefore, it will need some enforcement of authorisation policy.
This spike will cover what form authorisation is required for the various parties involved.

## Organisation-level policies

Change your own stuff, etc.

## User-level policies

Users within organisations may be trusted to varying degrees by those organisations. Don't confuse this with division of labour on a co-operative basis. "Can only do names beginning A-D" is very different from "I am working on names beginning A-D (today)".

Note that we only have this problem where the user is using Street Manager directly. Where the user is using another tool that calls Street Manager, it makes sense for the organisation to apply trust limitations in that first tool, and all we care about is the organisation policy.
There is no one model of division of trust that suits all organisations, or even all local authorities. In practice, therefore, we would have to look at providing a tool-kit for setting access policies, which was expressive enough to be acceptable to organisations.

## Restrictions on the actions that a user can take

Usual RBAC

## Restrictions on the objects / cases that the user can act on

Simple DAC - the "owner" model. Not suitable for long-running processes where people may leave or be dismissed.

General row-based policies really diverse. Suggest too coomplicated for us. Organisations that need this can integrate via API.

## Implementation Options

Need agreement on requirement before suggesting package options or aaS options.
