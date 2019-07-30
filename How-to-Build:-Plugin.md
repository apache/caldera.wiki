Building your own plugin allows you to add custom functionality to CALDERA. 

A plugin can be nearly anything, from a RAT/agent (like 54ndc47) to a new GUI or a collection of abilities that you want to keep in "closed-source". 

Plugins are stored in the plugins directory. If a plugin is also listed in the local.yml file, it will be loaded into CALDERA each time the server starts. A plugin is loaded through its hook.py file, which is "hooked" into the core system via the server.py (main) module.

## Creating the structure

Start by creating a new directory called "abilities" in CALDERA's plugins directory. In this directory, create a hook.py file and ensure it looks like this:
```python
name = 'Abilities'
description = 'A sample plugin for demonstration purposes'
address = None


async def initialize(app, services):
    pass
```

The name should always be a single word, the description a phrase, and the address should be None, unless your plugin exposes new GUI pages. Our example plugin will be called "abilities".

## The _initialize_ function

The initialize function is what gets hooked into CALDERA at boot time. This function accepts two parameters:

1. **app**: the AIOHTTP application object. Modifying this object allows you to add new REST API endpoints, new GUI pages and other HTTP-related functionality.  
2. **services**: a list of core services that CALDERA creates at boot time, which allow you to interact with the core system in a safe manner. 

Core services are defined as follows:

* **data_svc**: the data service is the most common core service. This service allows you to connect to the database through the CALDERA interface (core_dao, or data access object). You should use this service whenever you want to perform CRUD (create-read-update-delete) operations against the database.
* **utility_svc**: the utility service contains generic, all purpose functions (like encoding/decoding) that are useful to lots of plugins. This service allows us to cut down on duplicate code for commonly executed code.
* **operation_svc**: the operation service contains the logic to start, resume and stop an operation. 
* **file_svc**: the file service allows file-system based operations on the server running CALDERA. The most common functions in here are the /file/upload and /file/download API endpoints. The server.py defines these endpoints and passes requests into the file service to execute the desired upload/download.
* **auth_svc**: the authentication service has the logic for logging in, logging out and creating new users. 
* **planning_svc**: the planning service is the shared logic that all planners would likely want. 
* **parsing_svc**: the parsing service contains logic for parsing text blobs. This is mainly used by planners in order to parse results that agents send in.
* **plugins**: this isn't a service per-say, but it is a list of all the currently loaded plugins. This would allow you to directly hook into any other plugin to adjust (monkey-patch?) the functionality it exposes.

## Plugin examples

Before we write our own plugin, let's look at a few initialize examples from existing plugins:

### Stockpile
```python 
async def initialize(app, services):
    data_svc = services.get('data_svc')
    await data_svc.reload_database(adversaries='plugins/stockpile/adversaries.yml',
                                   abilities='plugins/stockpile/abilities',
                                   facts='plugins/stockpile/facts.yml',
                                   planner=dict(name='sequential', module='plugins.stockpile.app.sequential'))
```

The Stockpile plugin uses the data service to call reload_database, passing in an adversary profile file, a directory of abilities, a fact file and a planner definition. This has the effect of adding the aforementioned data into the database, making it available after CALDERA starts.

### 54ndc47
```python
async def initialize(app, services):
    cat_api = SandApi(services=services)
    app.router.add_route('POST', '/sand/beacon', cat_api.beacon)
    app.router.add_route('POST', '/sand/results', cat_api.results)
```

The 54ndc47 plugin creates a new instance of a SandApi class (which is defined elsewhere in the plugin). It then attaches two new REST API endpoints to the app parameter. These are the two endpoints that the agent itself uses to interact with CALDERA, the first one to beacon in on schedule, the second one to post results after running an ability. 

## Writing the code

Now it's time to fill in your own initialize function. Let's start by appending a new REST API endpoint to the server. When this endpoint is hit, we will direct the request to a new class (AbilityFetcher) and function (get_abilities). The full hook.py file now looks like:
```python
from aiohttp import web

name = 'Abilities'
description = 'A sample plugin for demonstration purposes'
address = None


async def initialize(app, services):
    fetcher = AbilityFetcher(services)
    app.router.add_route('*', '/get/abilities', fetcher.get_abilities)


class AbilityFetcher:

    def __init__(self, services):
        self.services = services

    async def get_abilities(self, request):
        return web.json_response(dict(abilities=await self.services.get('data_svc').explode_abilities()))
```

Now that our initialize function is filled in, let's add the plugin to the local.yml file and restart CALDERA. Once running, in a browser or via cURL, navigate to 127.0.0.1:8888/get/abilities. If all worked, you should get a JSON response back, with all the abilities within CALDERA. 

## Making it visual

Now we have a usable plugin, but we want to make it more visually appealing. 

Start by creating a "templates" directory inside your plugin directory (abilities). Inside the templates directory, create a new file called abilities.html. Ensure the content looks like:
```html
<html>
<head>
  <title>Abilities | Dashboard</title>
  <link rel="shortcut icon" type="image/png" href="/gui/img/favicon.png"/>
  <link rel="stylesheet" href="/gui/css/shared.css">
  <link rel="stylesheet" href="/gui/css/navbar.css">
</head>
<body>
    <div class="topnav">
      <a href="/">Home</a>
      <a class="active" href="/get/abilities">Abilities</a>
      <div class="topnav-right">
        <a href="/logout">Logout</a>
      </div>
    </div>
    <div>
        {% for a in abilities %}
            <pre style="color:white">{{ a }}</pre>
            <hr>
        {% endfor %}
    </div>
</body>
</html>
```

Note how the header includes the shared CSS files from the GUI plugin. 

Then, back in your hook.py file, let's fill in the address variable and ensure we return the new abilities.html page when a user requests 127.0.0.1/get/abilities. Here is the full hook.py:
```python
from aiohttp_jinja2 import template


name = 'Abilities'
description = 'A sample plugin for demonstration purposes'
address = 'get/abilities'


async def initialize(app, services):
    fetcher = AbilityFetcher(services)
    app.router.add_route('*', '/get/abilities', fetcher.get_abilities)


class AbilityFetcher:

    def __init__(self, services):
        self.services = services

    @template('abilities.html')
    async def get_abilities(self, request):
        return dict(abilities=await self.services.get('data_svc').explode_abilities())
``` 

Restart CALDERA and navigate to the home page. You should see a new "abilities" tab at the top, clicking on this should navigate you to the new abilities.html page you created. 