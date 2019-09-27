CALDERA's configuration file - located at conf/local.yml - contains all the configuration CALDERA requires to boot up. An example local.yml file is below:
```yaml
host: 127.0.0.1
port: 8888
exfil_dir: /tmp
memory: True
plugins:
  - stockpile
  - sandcat
  - gui
  - chain
api_key: ADMIN123
users:
  admin: admin
```

A few key things to note:

* **Host**: the IP address CALDERA is available at. You may need to change this to 0.0.0.0 to serve CALDERA on all interfaces, if you anticipate remote machines directly connecting to it.
* **Port**: the port you serve CALDERA on
* **Exfil_dir**: the directory to use when an ability exfiltrates files from the agent, sending them back to CALDERA. Any file(s) posted to the /file/upload endpoint will end up in this directory.
* **Memory**: A boolean indicating whether CALDERA should use an in-memory (disposable) or persistent database. The former will create a database only in RAM and it will lose all data on each restart. The latter creates a core.db file at the root of the project, containing all data between restarts.
* **Plugins**: the list of all loaded [plugins]((https://github.com/mitre/caldera/wiki/What-is-a-plugin)). A plugin must be in this list to be available when CALDERA is running. Adding a plugin to this list will result in that plugin's hook.py file getting called when CALDERA boots up.
* **API_KEY**: A password to use when accessing CALDERA programmatically.
* **Users**: the username/password credentials of all accounts you want to access the CALDERA login page

***

[File upload & download](https://github.com/mitre/caldera/wiki/File-upload-and-download)