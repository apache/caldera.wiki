## Endpoint Agent Guide
CALDERA requires an endpoint agent to be running on target machines. In Chain mode, the default agent is 54ndc47, aka Sandcat, which is a simple execution agent that communicates with the CALDERA server via base64'd json and executes simple command line blurbs. 

This guide goes into the critical requirements involved with supporting endpoint agents, with the goal of providing guidelines for the implementation of agents that properly interface with Chain mode.

### Framework
Given the current implementation for Chain mode's default Sandcat agent, which is a multi-platform Go program, more value may be found in developing alternative communication channels, such as raw-tcp or twitter communications, rather than developing a variant unique only due to its use of a different language. Although a complete walkthrough of how to implement an alternative data channel is unfortunately more complex than this guide can currently support, a general breakdown of the process and considerations involved follows.

#### Database Interactions
Agents and their handler plugins need to interact with Caldera's internal database in specific ways in order to properly interface with Chain mode, as documented here.

##### Core Agent - Registration, Liveliness
The 'core_agent' table within the database contains an active list of all known agents. The table below contains the following values per agent, and should be updated when an agent first registers and every time it checks in.

|Field | Value|
|------|------|
|id|Agent id. Automatically populated when an agent first registers.|
|paw|Representation of who this agent is. Default is Hostname$User.|
|checks|Count of how many times the agent has checked-in. It should be incremented at each beacon.|
|last_seen|Timestamp of the most recent beacon check-in.|
|platform|Platform the agent is executing on, such as windows or linux.|
|server|IP address used by the agent when contacting the server. This may be masked in some environments.|
|files|Location of a folder that the agent can safely drop files into, such as `/tmp`.|

When necessary, these fields should be provided to the data service, using a syntax similar to `data_svc.dao.create
('core_agent',__data__)` or `data_svc.dao.update('core_agent', 'paw', __paw__, data=__updated data__)`.

##### Core Group - Network
As each agent in Caldera is referenced as part of a group during operations, check-ins and registrations also need to 
update the 'core_group' table, which links agent IDs from 'core_agent' to overall groups. In either situation, this can
 be done by calling a wrapper function within the data service, `create_group`, in a similar manner to  `data_svc
 .create_group(name=__group_name__, paws=__[paws]__)`.

##### Core Chain - Links/Actions
Actual actions assigned to individual agents are indexed by the agent's id (stored in 'core_agent'), and stored in 
'core_chain'. At any point, this information can be obtained by retrieving entries from the 'core_chain' table that 
match the target agent ID and have not yet been sent to the agent (_collect_ unset). The elements of the 'core_chain' table contain the following information:
 
|Field | Value|
|------|------|
|id| Id of the saved link/action. Populated at the time of generation by the planner.|
|op_id| Associated operation id for a given link/action. Populated at time of generation by the planner.|
|host_id| Associated agent id for the saved link/action. Set at the time of generation by the planner.|
|ability| Id of the chosen ability. Set at the time of generation by the planner.|
|jitter| Jitter values for this command. Populated by the planner at creation.|
|command| Base64 encoded text containing the actual command. Populated by the planner at creation.|
|cleanup| Optional Base64 command the cleans up after the actions of 'command'. Populated by the planner at creation.|
|score| Weight associated with the link/action. Relevant only to the planner.|
|status| Return status of the link/action (success/failure). Set when results are posted.|
|decide| Timestamp of when the link/action was submitted by the planner. Set by the planner at creation time.|
|collect| Timestamp of when the link/action was picked up by the agent. Must be set manually when retrieving links/actions.|
|finish| Timestamp of when the link/action's results were posted. This should be updated manually when results are returned.|

In general, most of this information is set by the planner, and only 'id', 'jitter', 'command', and 'cleanup' will be needed when submitting links/actions to an agent, though 'collect' must be updated/set when this occurs. The necessary values can be provided to an agent in any general format, but as an example, Sandcat agents are given this data as a json dictionary with 'id'='id', 'sleep'='jitter', 'command'='command', and 'cleanup'='cleanup'.

##### Core Payload - External Requirements
Sometimes, abilities require a payload in order to properly complete execution. Payload information, specifically the
 name of the target payload for future requests, is stored in 'core_payload', and can be retrieved for a given 
 ability using a call to the data service similar to `data_svc.dao.get('core_payload', ability=__ability_id__)`. While 
 this should always be checked, the existence of a matching entry is optional.
 
##### Core Result - Output Logging
The final piece of the interface puzzle is the 'core_result' table. This table contains three fields for each 
element, documented in the table below. The appropriate table entry should be populated upon receipt of a response from
 an agent, which should be followed by an update to the associated 'core_chain' table entry's 'status' and 'finish' 
 fields. The general syntax used to perform these commands is similar to `data_svc.dao.creat('core_result), 
 [link_id=__id__, output=__returned_output__]` and `data_svc.dao.update('core_chain',key='id',value=__link_id__, 
 data=[status=__status__, finish=__timestamp.now()__])`.
 
|Field | Value|
|------|------|
|link_id| Associated id for the action that lead to this result.|
|output|Returned output of the link/action executed.|
|parsed|Field is filled in by CALDERA when it works on the returned output, and should not be written to by agent code.|

#### General Agent Outline
When developing a custom agent, the first step is to decide what communication medium should be used, as well as any 
special considerations that may be necessary given said medium, such as polling rate. Once a medium has been 
selected, the actual creation of a functional endpoint implementing the Database Interactions documented above 
should be undertaken and tested through manual interactions. Following this, development/adjustment of agent code to 
interact with the medium should complete the final component of the system. 

When all is finished, a working system might follow the following process (the medium in this example is a comment 
section on a blog that can be easily written to).

1) Server starts listening to the comments for the blog, according to pre-configured parameters.
2) A newly activated agent posts to the comments for the blog, with the necessary information encoded in the metadata of a picture via steganography.
3) The server detects the new comment, parses the picture for the appropriate registration information, and submits it to 'core_agent' and 'core_group'.
4) The server does not have any actions to perform at this time, so some time passes, and the agent beacons again by posting a new comment.
5) The server detects the beacon, and processes it. The server checks 'core_chain', and finds links/actions to run, which as submitted as a new comment to the blog.
6) The agent detects the new comment, decodes the necessary actions, and executes them. A new comment is posted with the results as a reply to the previous one.
7) The server detects the results reply, and decodes the output, storing it in 'core_result', and updating 
'core_chain' appropriately.

### Example Agent
The existing [Sandcat plugin](https://github.com/mitre/sandcat) provides examples of how to implement the interactions required for an agent to properly operate in conjunction with Chain mode. As such, the involved API interfaces are explored here. The Sandcat API contains two endpoints:

| Endpoint | Use |  Implementation  |
|------|------|-------|
| `/sand/beacon` | This endpoint handles registration and check-ins (can return actions). | [beacon](https://github.com/mitre/sandcat/blob/master/app/sand_api.py#L24) |
| `/sand/results` | This endpoint handles submission of the results of completed actions. | [results](https://github.com/mitre/sandcat/blob/master/app/sand_api.py#L32) |

##### Registration
A Sandcat agent first registers with the CALDERA server. The registration url is provided as a command line argument to the agent, which hits the `/sand/beacon` endpoint. Proper registration with the CALDERA server requires the following information in a base64'd json block (with the exception of paw, which is typically provided as the `X-PAW` header):

|Field | Value|
|------|------|
|paw| Representation of who this agent is. The usual form for this is Hostname$User.|
|platform| Current platform/OS of the box the agent is operating on.|
|files| Location of a folder that the agent can safely drop files into, such as `/tmp`.|

The code used to perform the appropriate interaction with the 'core_agents' database can be found in the [beacon](https://github.com/mitre/sandcat/blob/master/app/sand_svc.py#L25) function.

##### Liveliness 
Once registered, the agent periodically checks if actions are waiting to be performed. If an action is returned from the server, the agent executes the action, and check to see if more are waiting. Otherwise, the agent delays for a short period of time before checking again. The necessary call for this takes the form of a base64'd json block containing the following (again, with the exception of paw, which is typically provided as the `X-PAW` header):
 
|Field | Value|
|------|------|
|paw| Representation of who this agent is. The usual form for this is Hostname$User.|
|platform| Current platform/OS of the box the agent is operating on.|

The code used to perform the required interaction with the 'core_agents' database can be found in the [beacon](https://github.com/mitre/sandcat/blob/master/app/sand_svc.py#L25) function.

##### Actions 
If a check-in replies with something to do, it will come in the form of a base64 encoded json blob, containing the following fields:

|Field | Value|
|------|------|
|id| Represents specific action is being requested. This information is really only needed by the server, but is required as part of the response.|
|sleep| Field that specifies how long the agent should wait before checking back in.|
|command| Base64 encoded block containing the actual command(s) to execute.|
|cleanup| Field that could contain a cleanup command to run, encoded in base64. This field is optional.| 
|payload| Name of any linked payloads for the command, should they be necessary.|

The code used to perform the necessary interactions with the 'core_chain' and 'core_payload' databases can be found in the [instructions](https://github.com/mitre/sandcat/blob/master/app/sand_svc.py#L41) function.

##### Output
If an action request is sent to the agent, the agent executes the action and retains the output. This output is then returned to the main CALDERA server in a base64'd json block containing the following values (with the exception of paw, which is typically provided as the `X-PAW` header):

|Field | Value|
|------|------|
|link_id| Number referencing which specific action this is (used by the server for tracking purposes). This information can be acquired from the _id_ value provided in the original request.|
|paw| Representation of who this agent is. It needs to match the one used during registration.|
|output| Base64 encoded text string containing the output of the executed action.|
|status| Field contains the closing status of the action executed (typically a 0 or a 1).|

The code used to perform the appropriate interaction with the 'core_results' database can be found in the [post_results](https://github.com/mitre/sandcat/blob/master/app/sand_svc.py#L52) function.
