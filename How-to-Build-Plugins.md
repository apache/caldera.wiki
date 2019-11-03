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

Core services can be found in the app/services directory.

## Plugin examples

Before we write our own plugin, let's look at a few initialize examples from existing plugins:

### Stockpile
```python 
async def initialize(app, services):
    file_svc = services.get('file_svc')
    await file_svc.add_special_payload('mission.go', StockpileService(file_svc).dynamically_compile)

    stockpile_api = StockpileApi(services)
    data_svc = services.get('data_svc')
    app.router.add_route('POST', '/stockpile/ability', stockpile_api.load_ability)
    await data_svc.load_data(directory='plugins/stockpile/data')
```

The Stockpile plugin uses the data service to call load_database, passing a directory containing data to load.

### 54ndc47
```python
async def initialize(app, services):
    file_svc = services.get('file_svc')
    await file_svc.add_special_payload('sandcat.go', SandService(file_svc).dynamically_compile)

    cat_api = SandApi(services=services)
    cat_gui_api = SandGuiApi(services=services)
    app.router.add_static('/sandcat', 'plugins/sandcat/static/', append_version=True)
    app.router.add_static('/malicious', 'plugins/sandcat/static/malicious', append_version=True)
    # cat
    app.router.add_route('POST', '/sand/ping', cat_api.ping)
    app.router.add_route('POST', '/sand/instructions', cat_api.instructions)
    app.router.add_route('POST', '/sand/results', cat_api.results)
    # gui
    app.router.add_route('GET', '/plugin/sandcat/gui', cat_gui_api.splash)
    app.router.add_route('GET', '/plugin/sandcat/clone', cat_gui_api.clone_new_site)
    app.router.add_route('GET', '/plugin/sandcat/malicious', cat_gui_api.malicious)

```

The 54ndc47 plugin creates a new instance of a SandApi class (which is defined elsewhere in the plugin). It then attaches new REST API endpoints to the app parameter. These are the two endpoints that the agent itself uses to interact with CALDERA, the first one to beacon in on schedule, the second one to post results after running an ability. 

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
        abilities = await self.services.get('data_svc').locate('abilities')
        return web.json_response(dict(abilities=[a.display for a in abilities]))
```

Now that our initialize function is filled in, let's add the plugin to the default.yml file and restart CALDERA. Once running, in a browser or via cURL, navigate to 127.0.0.1:8888/get/abilities. If all worked, you should get a JSON response back, with all the abilities within CALDERA. 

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
        abilities = await self.services.get('data_svc').locate('abilities')
        return web.json_response(dict(abilities=[a.display for a in abilities]))
``` 

Restart CALDERA and navigate to the home page. You should see a new "abilities" tab at the top, clicking on this should navigate you to the new abilities.html page you created. 