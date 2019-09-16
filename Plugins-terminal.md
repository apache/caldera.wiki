The terminal plugin adds shell-capability to CALDERA. 

When this plugin is loaded, instead of showing the logs like a normal web application, the terminal windows CALDERA is running in will swap to a shell prompt. From within this prompt, you'll be able to:

1. View all running agents
2. Start a new session on an agent
3. Enter a session

When starting a session, a reverse-shell is downloaded and started on the agent, connecting back to the server over port 5678.

When entering a session, a new "ZeroShell" is spun up (the terminal prompt should turn purple) and the operator is now "inside" the client machine with regular terminal access.

***

[Plugins: Mock](https://github.com/mitre/caldera/wiki/Plugins-mock)