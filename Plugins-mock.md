The Mock plugin adds a set of simulated agents to CALDERA and allows you to run complete operations without hooking any other computers up to your server. 

These agents are created inside the conf/config.yml file. They can be edited and you can create as many as you'd like. A sample agent looks like:
```
- paw: deathstar$darthvader
  group: simulation
  os: windows
  location: C:\Users\Public
  executors:
    - pwsh
    - psh
```

After you load the mock plugin and restart CALDERA, all simulated agents will appear as normal agents in the Chain plugin GUI and can be used in any operation.

To simulate an operation, you can add simulated responses for each agent by filling out the conf/responses.yml. A sample mock ability response looks like:
```
- ability_id: c0da588f-79f0-4263-8998-7496b1a40596
  paws:
    - paw: deathstar$darthvader
      status: 0
      response: |
        darthvader
    - paw: xwing$redleader
      status: 0
      response: |
        redleader
    - paw: millenniumfalcon$hansolo
      status: 0
      response: |
        hansolo
```

If you run an operation with simulated agents and you have not mocked out the responses, the mock plugin will treat the response as empty. 