The chain plugin adds two big pieces to CALDERA:

1. A REST API which allows you to start and view operations programmatically
2. A GUI, built on top of the API, which allows you to start and view operations from a browser

Once this plugin is loaded, a new link will appear from the home page allowing you to click into the GUI. From there, you can work left-to-right to view and start operational tasks.

## HTTP REST API

> Send all requests to /plugin/chain/rest. You will need to pass in an API key via the API_KEY header. This key should match the value in the default.yml file.

