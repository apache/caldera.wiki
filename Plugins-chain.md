The chain plugin adds two big pieces to CALDERA:

1. A REST API which allows you to start and view operations programmatically
2. A GUI, built on top of the API, which allows you to start and view operations from a browser

Once this plugin is loaded, a new link will appear from the home page allowing you to click into the GUI. From there, you can work left-to-right to view and start operational tasks.

You can find more information about how to create your own Chain mode abilities [here](https://github.com/mitre/caldera/wiki/Chain-Ability-Guide), as well as custom Chain mode adversaries [here](https://github.com/mitre/caldera/wiki/Chain-Adversary-Guide).

## HTTP REST API options

### DELETE

Any row(s) can be deleted from the CALDERA database by sending an HTTP/DELETE request with the table name as the index and the matching criteria to delete as another key pair. 

Example of deleting the row ID 5 from the core_agent table:
```
{"index": "core_agent", "id": 5}
```

### PUT
### POST

***

[Plugin: adversary](https://github.com/mitre/caldera/wiki/Plugins-adversary)