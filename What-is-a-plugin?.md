CALDERA is built using a plugin architecture on top of the core system. Plugins are separate git repositories that plug new features into the core system. Each plugin resides in the plugins directory and is loaded into CALDERA by adding it to the conf/local.yml file.

Each plugin contains a single hook.py file in its root directory. The file should contain an initialize function.