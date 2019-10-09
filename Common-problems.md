#### I'm getting an error starting the application!

You likely have a misalignment between the core code and the plugin repositories. This is typically caused by doing a "git pull" on one of the repositories and not the others. If you see this error, you should re-clone CALDERA (recursively, of course) and ensure you pull the latest stable version.

#### I start an agent but cannot see it from the server!

Check that the firewall is open, allowing network connections, between the remote computer running the agent and the server itself. Also, ensure you are serving CALDERA on all interfaces (0.0.0.0). 
