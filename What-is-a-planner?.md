A planner is a module within CALDERA which contains logic for how a running operation should make decisions about which abilities to use and in what order.

Specifically, a planner's logic contains the decision making to execute a single phase of an operation. The core service, operation_svc, calls the planner for each phase of an adversary during an operation. 

A planner must have a class named "LogicalPlanner" with a function "execute", which is the function called by the operation_svc.