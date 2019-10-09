### I'm getting an error starting the application!

You likely have a misalignment between the core code and the plugin repositories. This is typically caused by doing a "git pull" on one of the repositories and not the others. If you see this error, you should re-clone CALDERA (recursively, of course) and ensure you pull the latest stable version.

Another common reason for this is running CALDERA from < Python 3.5.3.

### I start an agent but cannot see it from the server!

Check that the firewall is open, allowing network connections, between the remote computer running the agent and the server itself. Also, ensure you are serving CALDERA on all interfaces (0.0.0.0). 

### I'm seeing issues in the browser - things don't seem right!

Are you using Google Chrome? This is our only supported/tested browser. All other ones are use-at-your-own-risk.

### I see a 404 when I try to download conf.yml!

The conf.yml file is only relevant to pre-CALDERA 2.0. You should go to the README page and follow the instructions to run one of the missions. 