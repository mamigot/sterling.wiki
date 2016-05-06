# Overview

Passive replication. There's a primary RM (replica manager), through which all FEs (front-ends) communicate. The primary RM responds to user requests and propagates writes and deletes throughout the rest of the RMs in an ordered manner.

Every RM knows who the primary RM is and, if there is a failure, an implementation of the bully algorithm for elections determine the best one (the classifiers that RMs use to assert superiority over one another are their main port numbers).

