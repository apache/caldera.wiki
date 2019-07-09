A planner is a module within CALDERA which contains logic for how a running [operation](https://github.com/mitre/caldera/wiki/What-is-an-operation%3F) should make decisions about which abilities to use and in what order.

Specifically, a planner's logic contains the decision making to execute a single phase of an operation. The core service, operation_svc, calls the planner for each phase of an adversary during an operation. 

A planner must have a class named "LogicalPlanner" with a function "execute", which is the function called by the operation_svc.

## The _Sequential_ planner

CALDERA ships with a default planner, sequential.

***

[What is an operation?](https://github.com/mitre/caldera/wiki/What-is-an-operation%3F)