CALDERA's configuration file - located at conf/local.yml - contains all the configuration CALDERA requires to boot up. An example local.yml file is below:
```
host: 127.0.0.1
port: 8888
planner: plugins.stockpile.app.sequential
payloads:
  - plugins/stockpile/payloads
exfil_dir: /tmp
plugins:
  - stockpile
  - sandcat
  - gui
  - chain
users:
  admin: admin
```

A few key things to note:

* **Host**: the IP address CALDERA is available at. You may need to change this to 0.0.0.0 to serve CALDERA on all interfaces, if you anticipate remote machines directly connecting to it.
* **Port**: the port you serve CALDERA on
* **Planner**: the module used to make decisions during a running operation. If you write your own [planner](https://github.com/mitre/caldera/wiki/What-is-a-planner%3F), you should update this field to point to it, instead of our default planner.
* **Payloads**: a list of directories on the computer running CALDERA where calls to the [/file/download endpoint](https://github.com/mitre/caldera/wiki/File-upload-&-download) will look for files
* **Exfil_dir**: the directory to use when an ability exfiltrates files from the agent, sending them back to CALDERA. Any file(s) posted to the /file/upload endpoint will end up in this directory.
* **Plugins**: the list of all loaded [plugins]((https://github.com/mitre/caldera/wiki/What-is-a-plugin%3F)). A plugin must be in this list to be available when CALDERA is running. Adding a plugin to this list will result in that plugin's hook.py file getting called when CALDERA boots up.
* **Users**: the username/password credentials of all accounts you want to access the CALDERA login page

***

[File upload & download](https://github.com/mitre/caldera/wiki/File-upload-&-download)