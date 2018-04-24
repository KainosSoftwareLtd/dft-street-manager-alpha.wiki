# Subscriptions

## The problem

Organisations (promoters, authorities) will use APIs to integrate their systems with Street Manager. Those organisations will need to react to events created in Street Manager, just as they reacted to EToN messages that they received. We need to set up some kind of notification protocol, therefore.

## Options

Logically, each notification is a push. But we identified several ways to implement this, physically.

1. SM makes long-running connections, SM pushes notification. SM connects over web-sockets to deliver a notification, and keeps that socket alive.
2. Organisation makes long-running connections, SM pushes notification. For example, Companies House have used open-ended HTTP requests. CH does not terminate the request for each notification, but terminates the JSON notification with a line-end and leaves it open for the next notification. (There is keep-alive, too. Details omitted.)
3. Organisation long polls. This is similar to (2) except organisation makes a fresh request after it receives each notification.
4. SM connects as needed, and pushes. Organisation exposes HTTP endpoint, SM POSTs to the endpoint when there is notification for that organisation.
5. Organisation polls an endpoint for notifications.
6. Organisation polls all REST resources it cares about for changes. (Added for completeness. Not considered further.)

## Requirements and constraints

Latency of delivering notification. In this case, 10s of seconds are certainly acceptable. This is because SM relies on human processes to find about decisions and to learn about changes in works. Therefore, notification delays between systems of a minute or less are just not material.

Volumes. Estimating high, once fully in use street manager will deal with 20 notifications for each of 5M works every year, so will have to deliver 500K notifications per day. No organisation would have to receive more than 50K per day. Many SM users work full-time on street works activities. However, we anticipate some clustering at certain times of day.
