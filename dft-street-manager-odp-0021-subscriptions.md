# Subscriptions

## The problem

Organisations (promoters, authorities) will use APIs to integrate their systems with Street Manager. Those organisations will need to react to events created in Street Manager, just as they reacted to EToN messages that they received. We need to set up some kind of notification protocol, therefore.

## Options

Logically, each notification is a push. But we identified several ways to implement this, physically.

1. SM makes long-running connections, SM pushes notification. SM connects over web-sockets to deliver a notification, and keeps that socket alive.
2. Organisation makes long-running connections, SM pushes notifications. For example, Companies House have used open-ended HTTP requests. CH does not terminate the request for each notification, but terminates the JSON notification with a line-end and leaves it open for the next notification. (There is keep-alive, too. Details omitted.)
3. Organisation long polls for notifications. This is similar to (2) except organisation makes a fresh request after it receives each notification.
4. SM connects as needed, and pushes. Organisation exposes HTTP endpoint, SM POSTs to the endpoint when there is notification for that organisation.
5. Organisation polls a notifications endpoint. There is an established pattern for doing this with Atom over HTTP, where each item in the feed is a notification.
6. Organisation polls **all** REST resources it cares about for changes. (Added for completeness.)

## Requirements and constraints

**Latency of delivering notification.** In this case, 10s of seconds are certainly acceptable. This is because SM relies on human processes to find about decisions and to learn about changes in works. Therefore, notification delays between systems of a minute or less are just not material.

**Notification volumes.** Estimating high, once fully in use street manager will deal with 20 notifications for each of 5M works every year. The work is spread through working days, so we estimate SM will have to deliver 500K notifications per day. No organisation would have to receive more than 50K per day. Many SM users work full-time on street works activities. However, we anticipate some clustering of work at certain times of day.

**Subscribers.** Around 200 organisations will subscribe for notifications.

**Connection constraints** As a matter of policy, many street works organisations do not open up endpoints with any connectivity to their line of business systems. Others may will be willing in theory, but do not have IT resources to set up an available and secure endpoint in practice.

## Evaluation

On grounds of connection constraints, we eliminate options 1 and 4 that call for organisation endpoints.

Street works are long-running business processes, and works have a tree of sub-resources. Option 6 would lead to organisations polling millions of resources. The latency target would mean polling order of 10-100 times per hour. On grounds of operational efficiency, we eliminate option 6.

Owing to moderate subscriber numbers, options 2 and 3 with long-running connections are acceptable. However, keeping connections open (re-opening on failure) adds complexity. Furthermore, option 2 requires organisations to use non-blocking readers than can process partial HTTP responses. (Long polling is simpler in this regard.) 5 just requires connecting on a schedule, and is therefore simpler for the organisations

The main benefit of options 2 and 3 over option 5 is sub-second latency. But SM does not have that requirement.

Therefore, we choose option 5 over 3 and 2.

Atom is just one way to implement polling for notifications. It has advantages of both library support and the possible of humans using feed readers to check what is going on. Unfortunately, it adds XML to what is otherwise a JSON API. We have not been able to find a (standard) JSON equivalent of Atom. We prefer to introduce XML via a supported standard, rather than do something bespoke.

## Chosen option

SM will support notifications by offering Atom feeds to organisations.

## Details to be decided

The design choices to make are:

**Subscription filters.** What "query strings" should organisations be able to apply when polling for Atom items? Most organisations have rights to see only "their" changes, so SM needs to support filter by organisation (in promoter or LHA role). The other two candidates are subscription to a work (and all its sub-resources) and to all works identified as part of the same Promoter project.

**Atom item contents.** Atom items are usually just a summary, and contain a link for the underlying resource. On grounds of load, SM needs to adopt the same approach. But the summary needs to say enough for the subscriber to decide what to do next, e.g. forward the event internally. The Atom item should certainly include a work ID and the type of event that has happened. It may be necessary to add more attributes, such as organisation and district IDs.
