The chain plugin adds two big pieces to CALDERA:

1. A REST API which allows you to start and view operations programmatically
2. A GUI, built on top of the API, which allows you to start and view operations from a browser

Once this plugin is loaded, a new link will appear from the home page allowing you to click into the GUI. From there, you can work left-to-right to view and start operational tasks.

You can find more information about how to create your own Chain mode abilities [here](https://github.com/mitre/caldera/wiki/Chain-Ability-Guide), as well as custom Chain mode adversaries [here](https://github.com/mitre/caldera/wiki/Chain-Adversary-Guide).

## HTTP REST API options

Send all requests to /plugin/chain/rest. You will need to ensure your client authenticates with the CALDERA server by sending a POST request to the /enter endpoint with a plaintext username and password. A cURL example of this looks like:
```
curl -X POST -d "username=admin&password=admin" http://localhost:8888/enter
```

### DELETE

Any row(s) can be deleted from the CALDERA database by sending an HTTP/DELETE request with the table name as the index and the matching criteria to delete as another key pair. 

Example of deleting the row ID 5 from the core_agent table:
```
{"index": "core_agent", "id": 5}
```

### PUT

You can create or edit data in the CALDERA database by sending PUT requests. 

#### Abilities

You can create or edit abilities by sending a YML text blob, as the following example shows. This will create or edit the ability YML file on disk, as well as persist the ability in the database so it will be immediately usable:
```
{"index": "core_ability", "ability_id": "b1a61349-767a-4649-93ee-2a1b231807ff", "file_contents": abilityYmlString}
```

#### Adversaries 

You can create or edit adversaries by sending a name string, description string, list of abilities and, optionally, the UUID identifier of an existing adversary (if you want to edit vs create). This will create or edit the adversary YML file on disk, as well as persist the adversary in the database so it will be immediately usable::
```
{"index":"core_adversary", "name":name,"description":description, "phases":abilities, 'i': identifier}
```

#### Operations 

You can create new operations by sending a request with the following:
```
{
   "index":"core_operation",
   "name": name,
   "group": group,
   "adversary_id": 1
   "planner": 1,
   "state": "running"
}
```
A curl example would look like:
```
curl -X PUT -H "Content-Type: application/json" -d '{"index": "core_operation", "name": "test_operation", "group": "my_group", "adversary_id": 1, "planner": 1, "state": "running"}' http://localhost:8888/plugin/chain/rest
```

#### Facts

You can create a new fact by sending a request with the following:
```
{
   "index":"core_fact",
   "property":property,
   "value":value
}
```

## POST

You can execute a POST request to get details about the following database tables:
```
core_adversary
core_ability
core_operation
core_agent
core_result
```

A request would need the following POST data, which would read all data from the given tableName:
```
{"index": tableName}
```

Optionally, you can pass a key/value pair to filter your results. A sample request to view a specific adversary, by the adversary_id column, would look like:
```
{"index": "core_adversary", "adversary_id": adversaryUUID}
```


***

[Plugin: adversary](https://github.com/mitre/caldera/wiki/Plugins-adversary)