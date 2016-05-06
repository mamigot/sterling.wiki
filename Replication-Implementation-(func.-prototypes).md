# Overview

Passive replication. There's a primary RM (replica manager), through which all FEs (front-ends) communicate. The primary RM responds to user requests and propagates writes and deletes throughout the rest of the RMs in an ordered manner.

Every RM knows who the primary RM is and, if there is a failure, an implementation of the bully algorithm for elections determine the best one (the classifiers that RMs use to assert superiority over one another are their main port numbers).

If a secondary RM receives a request from the user/FE, it tells the user that it's not equipped to respond since it's not the leader (tells the user who the reader is). The user then resends the request to the leader.

# Elections

In order for the primary RM to let the secondary ones that it is still alive (and thus the leader), it sends them heartbeat requests _every 1.5s_. These heartbeat requests also have the effect of letting the leader know which RMs remain active, and thus capable of handling backup requests. Naturally, if a heartbeat from the leader does not get through to any secondary, the former assumes that the latter is dead.

If a secondary RM does not receive a heartbeat from the primary RM for more than 1.5s, it assumes that the primary is dead and asks all of its superiors (including the probably-dead RM) if any of them are the leaders. It then waits for _3s_ and, if it does not receive a response, proclaims itself as the leader (i.e. informs the lower-ranked RMs of the change and sets its `leaderPort` variable to its own, starts accepting user requests and sends backup directives to the other RMs).

Once an RM resurfaces, it asks its superiors who the leader is. If it does not receive a response for _3s_, it informs all of the lower-ranked RMs that it is the leader. 
