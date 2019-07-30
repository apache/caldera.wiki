## Planner Guide
Key to the capabilities of Chain mode, the planner translates the abilities associated with the chosen adversary for 
an operation onto the current environment in order to complete the operation. As the field of planning is quite 
large, with many algorithms, each with varying pros and cons, CALDERA strives to support a 'plugin-n-play' approach 
to planning. This allows users to create their own planners, tailed to their specific needs, and use them within 
Chain mode, selecting the appropriate one when starting an operation. This guide focuses on the requirements for a 
planner, as well as things to keep in mind while developing them. Each planner is implemented as (part of) a plugin, so it is highly recommended that the guides for [plugins](https://github.com/mitre/caldera/wiki/How-to-build-a-plugin%3F), chain [abilities](https://github.com/mitre/caldera/wiki/Chain:-Ability), and chain [adversaries](https://github.com/mitre/caldera/wiki/Chain:-Adversary) be reviewed before using this guide.

### Key Framework
##### Initialization
Initialization for planners requires handling a few mandatory parameters. These are as follows:

|Parameter|Use|
|---------|---|
|planning_svc| This represents the backbone planning service, which implements several planner helper functions.|
|data_svc| This represents the database interaction service, and can be stored to interact with it during operations.|


##### Operations
The requirements on a planner are relatively low, and only consist of implementing a landing call(as well as the 
necessary initialization). This landing function is the entry point into the planner for a phase, `execute`. `execute`
 is provided the entire database entry for a given operation, as well as the current phase.
``` 
async def execute(self, operation, phase)
```
The operation object handed to planners has the general format documented here, and is generated based on available information within Caldera's database.

|Field|Value|
|-----|-----|
|name|The name of the operation.|
|host_group|The target host group data for the operation.|
|adversary|The chosen adversary data for the operation.|
|jitter|A representation of the variance for executing commands during this operation.|
|start|A timestamp marking when the operation was started.|
|finish|A timestamp marking when the operation was completed.|
|phase|A counter of the current phase of the operation.|
|cleanup|A boolean value denoting whether or not actions should be cleaned up during this operation.|
|stealth|A boolean value denoting whether or not stealth should be used during this operation.|
|planner|The planner this operation should utilize.|
|chain|All available actions that could possibly be performed.|
|facts|All known information about the environment.|

Planners, in the course of planning, produce `links`. These links are a json objects containing the fields listed below,
 and are saved to the `core_chain` table within Caldera's database when being submitted.

|Field|Value|
|-----|-----|
|op_id| The operation's ID number, available in the operation database object.|
|host_id| The id of the target agent.|
|ability| The id of the target ability to execute, selected from the list linked in the operation database object.|
|jitter| A representation of how long to have the agent wait before checking back in after executing this command.|
|command| The command to execute (base64 encoded).|
|cleanup| Any cleanup commands to execute (base64 encoded).|
|score| The 'worth' of the chosen action.|
|decide| A timestamp of when this decision was made.|
|collect| A timestamp of when data from running this action retrieved. _(filled in by agents)_|
|finish| A timestamp of when the link was finalized. _(filled in by operation loop)_|

### Example Planner
#### Logical Planner
As an example of how a planner could potentially be implemented, a brief walk-through of the basic planner 
(sequential) follows. Keep in mind that as long as the required entry point 'execution' exists, planners can change 
their design however necessary, even re-implementing various `planning_svc` functions as desired, and may end up 
looking very different than the one documented here. This planner can be found in the `stockpile` plugin,
 as the 'LogicalPlanner' class in `stockpile\app\sequential.py`. 
```python
class LogicalPlanner:

    def __init__(self, data_svc, planning_svc):
        self.data_svc = data_svc
        self.planning_svc = planning_svc

    async def execute(self, operation, phase):
        for member in operation['host_group']['agents']:
            agent = await self.data_svc.dao.get('core_agent', dict(id=member['agent_id']))
            for l in await self.planning_svc.select_links(operation, agent[0], phase):
                l.pop('rewards', [])
                await self.data_svc.dao.create('core_chain', l)
            await self.planning_svc.wait_for_phase(operation['id'], agent[0]['id'])
```

The first method of this class, `init`, handles the initialization of the planner, and the parameters are discussed 
in more detail in the Key Framework section. 
```python
def __init__(self, operation_svc, data_svc, utility_svc, log):
    self.data_svc = data_svc
    self.planning_svc = planning_svc
```

Before going farther, it is worth documenting the general flow of logic for the planner. This takes the form of the 
diagram below. In general, the 'execution' method iterates through the total collection of available agents. For each
 agent, the planning service (`planning_svc`) function `select_links` is called, which returns a list of valid links. 
This list is broken down to be submitted to the `create` function within the data service (`data_svc`), which submits
 the action to the agents associated with an operation. Planners can have radically different flows, provided the 
starting point of 'execution' and terminating point of saving each link (`create`) exist.
```
        execution
            |
            --> per agent <-------------------------
                    |                |              |
                    |                V              |
                    --> (planning_svc).select_links ---> (data_svc).create
```

The entry point for the planner, 'execution', is very straightforward. It simply iterates through the available 
agents for the operation, retrieves the database object, and calls planning service `select_links` function on each of 
them. Everything returned gets saved within the database, and the planner waits for all saved links to be executed 
before continuing on to the next agent.
```python
async def execute(self, operation, phase):
    for member in operation['host_group']['agents']:
        agent = await self.data_svc.dao.get('core_agent', dict(id=member['agent_id']))
        for l in await self.planning_svc.select_links(operation, agent[0], phase):
            l.pop('rewards', [])
            await self.data_svc.dao.create('core_chain', l)
        await self.planning_svc.wait_for_phase(operation['id'], agent[0]['id'])
```

#### Planning Service
Although the actual planner itself is very simple and clean, the planning service gets a bit more complex. The 
functionality associated with the various functions available, each of which can be called by a planner should 
developers want to create their own custom implementations, is documented here.

The meat of the planning service functionality is the `select_links` function, which planners can call in order to 
retrieve a full listing of `links` _(actions)_ to perform.  
```python
async def select_links(self, operation, agent, phase):
    host_already_ran = [l['command'] for l in operation['chain'] if l['host_id'] == agent['id'] and l['collect']]
    phase_abilities = [i for p, v in operation['adversary']['phases'].items() if p <= phase for i in v]
    phase_abilities[:] = [p for p in phase_abilities if agent['platform'] == p['platform']]
    links = []
    for a in phase_abilities:
        links.append(
            dict(op_id=operation['id'], host_id=agent['id'], ability=a['id'], command=a['test'], score=0,
                 decide=datetime.now(), jitter=self.utility_svc.jitter(operation['jitter']), cleanup=a.get('cleanup')))
    links[:] = await self._add_test_variants(links, agent, operation)
    links[:] = [l for l in links if l['command'] not in host_already_ran]
    links[:] = [l for l in links if
                not re.findall(r'#{(.*?)}', b64decode(l['command']).decode('utf-8'), flags=re.DOTALL)]
    await self._remove_cleanup_cmds(operation, links)
    self.log.debug('Created %d links for %s' % (len(links), agent['paw']))
    return [link for link in list(reversed(sorted(links, key=lambda k: k['score'])))]
```
The first step of this involves obtaining a list of completed tests, as well all relevant abilities within the 
chosen phase (filtered by whether or not the executor for a test matches the executor for the current agent).
```python 
host_already_ran = [l['command'] for l in operation['chain'] if l['host_id'] == agent['id'] and l['collect']]
phase_abilities = [i for p, v in operation['adversary']['phases'].items() if p <= phase for i in v]
phase_abilities[:] = [p for p in phase_abilities if agent['platform'] == p['platform']]
``` 
The second stage of this involves taking the accumulated list of possible links, populating them through all 
variations based on available information (`_add_test_variants`), and filtering for ones that have not had similar 
commands run previously, or require information not yet available. 
```python 
for a in phase_abilities:
    links.append(
        dict(op_id=operation['id'], host_id=agent['id'], ability=a['id'], command=a['test'], score=0,
             decide=datetime.now(), jitter=self.utility_svc.jitter(operation['jitter']), cleanup=a.get('cleanup')))
links[:] = await self._add_test_variants(links, agent, operation)
links[:] = [l for l in links if l['command'] not in host_already_ran]
links[:] = [l for l in links if
            not re.findall(r'#{(.*?)}', b64decode(l['command']).decode('utf-8'), flags=re.DOTALL)]
```
Finally, the method filters out 'cleanup' commands if necessary (more specifically, if cleanup is disabled for a given 
operation), and returns the links in a list, sorted by score. This information can then be used by the main planner 
function to actually execute links on agents by saving the data to Caldera's database.
```python 
await self._remove_cleanup_cmds(operation, links)
self.log.debug('Created %d links for %s' % (len(links), agent['paw']))
return [link for link in list(reversed(sorted(links, key=lambda k: k['score'])))]
```

The details on how the 'wait_for_phase' helper function is implemented are not particularly important, but in general, 
the method waits for all links associated with a provided agent to be assigned a 'finish' status. 
```python 
async def wait_for_phase(self, operation):
    for member in operation['host_group']['agents']:
        op = await self.data_svc.explode_operation(dict(id=operation['id']))
        while next((lnk for lnk in op[0]['chain'] if lnk['host_id'] == member['id'] and not lnk['finish']), False):
            await asyncio.sleep(3)
            op = await self.data_svc.explode_operation(dict(id=operation['id']))
```
Another useful helper function, `decode`, decrypts the base64'd command provided, and fills in the necessary server,
 group, and file data required for operation, based on the provided parameters. 
```python 
async def decode(self, encoded_cmd, agent, group):
    decoded_cmd = self.utility_svc.decode_bytes(encoded_cmd)
    decoded_cmd = decoded_cmd.replace('#{server}', agent['server'])
    decoded_cmd = decoded_cmd.replace('#{group}', group)
    decoded_cmd = decoded_cmd.replace('#{files}', agent['files'])
    return decoded_cmd
```
