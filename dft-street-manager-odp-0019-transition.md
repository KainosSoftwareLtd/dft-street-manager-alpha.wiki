# Transition

## Definition

In arranging street works, promoters co-operate with many authorities who co-operate with many promoters.

Authorities and promoters will not all be able to cut over from legacy EToN to Street Manager (SM) at the same time: the risk of something going wrong for some organisation is just too high.

However, as soon as one organisation moves, it impacts many organisations that it co-operates with. This impact continues until all organisations have moved.

This is what we mean by the transition problem.

This ODP describes the challenges of staggered transition and engineering options for Street Manager to ease those problems.

A reduced set of problems apply as organisations move between successive versions of the Street Manager API as DfT tightens the data contract on organisations. These are dealt with using [API Versioning](???).

## Problems for organisations during a staggered Transition

Start with the assumption of no support for a staggered transition, where production Street Manager supports EToN processes (permitting, noticing) only if _both_ interlocutors are using it as a system of record.

1. Routing. Each organisation needs to know whether its interlocutor has moved over to Street Manager or not. Promoters instigate the EToN process; authorities just need to continue each case in the system it started in.
2. Fragmented view. Each authority that has moved over will deal with a mix of promoters that have moved over (case managed in Street Manager) and those that have not (case managed in legacy EToN tools). The authorities somehow have to bring these two data sets together, e.g. to check occupancy of the highway. Utilities may also need to maintain a single view.
3. Differing data standards. We have assumed that EToN 6 will still be used alongside Street Manager, but Street Manager will have stricter data contracts. Each organisation will have to support both data contracts.

## SM support Options

In the following, by "legacy EToN package", we mean EToN packages as they currently function, with no SM API integration.

### Routing

SM can act as a message switch and as a protocl translator between SM and EToN messages.

* Where neither party to a case uses SM API/UI, SM forwards messages.
* Where one party (X) to a case uses SM API/UI (Y) and the other uses legacy EToN package, SM acts as an EToN package for Y, delivering messages to X based on Y's SM API calls, and updating the state of works in SM based on X's messages.
* Where both parties to a case use SM API/UI), no special behaviour.

Where SM is a forwarder, it introduces an extra hop, whose unavailability and delay would have to be managed. Moreover, SM would need to deal with failures in receiving EToN systems, by retrying.

This option requires SM to support differing data standards, as discussed  [below](#accommodating-differing-data-standards).

### Unified view

If organisation X uses SM API/UI, SM can consolidate a view of all EToN messages for X. There are two ways to achieve this.

1. Online. SM is a copy recipient for all messages from X and to X.
2. Inline. SM acts as a message switch (as above) and updates its view whenever it successfully delivers a message.

The disadvanages of the "online" option are:

1. Need to co-ordinate copy recipient configuration across organisations.
2. The risk of inconsistency. Copies may not always be delivered. (Additionally, it appears from spec as though copies may be delivered before originals are delivered.)

Set against that, the cost of meeting non-functionals is lower for "online" than "inline".

Both options require SM to support differing data standards, as discussed  [below](#accommodating-differing-data-standards).

### Accommodating differing data standards

There are three possible kinds of differences between EToN data and SM data:

1. Different format with same rules, including renamings. These are trivial and are not discussed further, here.
2. New rules are tighter than old rules. Variants include making a message field mandatory, making a free text field into an enumeration.
3. New rules are looser than old rules. E.g. dispensing with a field altogether. (We have no instances so far, but it could happen.)

Note that a new version of the SM API will introduce issues 2 and 3, and they cannot be avoided.

For supporting theory, see [Liskov Substitution Principle](https://en.wikipedia.org/wiki/Liskov_substitution_principle).

During the staggered transition, there are some unavoidable constraints:

* Recipients of messages cannot _rely_ on tighter rules until everybody is able to send according to those rules. Example: accept free text rather than enumerated values. (Strictly speaking, a recipient can "flip" when it knows all its possible senders are sending according to the new rules. For example, a water company deals with a subset of authorities.)
* Senders cannot _rely_ on looser rules until all receivers are able to accommodate those rules. Example: continue to send some value for an old mandatory field. (Strictly speaking, a sender can "flip" when it knows all its possible receivers can cope.)

According to these contraints, then, let U be the data schema that "just" permits both old rules and new rules (e.g. includes all fields in either). If SM is to act as a message switch, it must be able to store data that conforms to U and to reformat as needed.

|Sender|Receiver|SM translation|
|-------------|------------|-------------|
|Old|Old|None|
|Old|New(U)|Formatting only|
|New(U)|Old|Formatting only|
|New|New|None|

When organisations have all "flipped" then SM can enforce the new model on them all. Note that SM will retain history, so that its internal schema will still be U.

### Technical Design

This design gives routing and interoperation.

The Hub stores all works where one or both participants organisation is using Street Manager, in Street Manager. Where both participants organisations are using EToN, the Hub just forwards EToN messages.

Note that all production EToN instances sending messages to the Hub, regardless of their _real_ destination.

It's a design with two pipelines: one for incoming EToN messages, and one subscribing to events in Street Manager.
