An ability is a specific ATT&CK technique implementation (procedure). Abilities are stored in YML format and are loaded into CALDERA each time it starts. 

All abilities are stored inside the [Stockpile plugin](https://github.com/mitre/caldera/wiki/Plugins-stockpile), along with [adversary](https://github.com/mitre/caldera/wiki/What-is-an-adversary) profiles which use them. 

Here is a sample ability:
```
- id: 9a30740d-3aa8-4c23-8efa-d51215e8a5b9
  name: Scan WIFI networks
  description: View all potential WIFI networks on host
  tactic: discovery
  technique:
    attack_id: T1016
    name: System Network Configuration Discovery
  platforms:
    darwin:
      sh:
        command: |
          #{files}/wifi.sh scan
        payload: wifi.sh
    linux:
      sh:
        command: |
          #{files}/wifi.sh scan
        payload: wifi.sh
    windows:
      psh,pwsh:
        command: |
          #{files}\wifi.ps1 -Scan
        payload: wifi.ps1
```

Things to note:
* Each ability has a random UUID id
* Each ability requires a name, description, ATT&CK tactic and technique information
* Each ability requires a platforms list, which should contain at least 1 block for a supported operating system (platform). Currently, abilities can be created for darwin, linux or windows. 

For each platform, there should be a list of executors. Currently Darwin and Linux platforms can use sh and Windows can use psh (PowerShell), cmd (command prompt) or pwsh (open-source PowerShell core).

Each platform block consists of a:
* command (required)
* payload (optional)
* cleanup (optional)
* parser (optional)

**Command**: A command can be 1-line or many and should contain the code you would like the ability to execute. The command can (optionally) contain variables, which are identified as #{variable}. In the example above, there is one variable used, #{files}. A variable means that you are letting CALDERA fill in the actual contents. CALDERA has 3 global variables: 

* #{server} references the FQDN of the CALDERA server itself. Because every agent may know the location of CALDERA differently, using the #{server} variable allows you to let the system determine the correct location of the server.
* #{group} is the group a particular agent is a part of. This variable is mainly useful for lateral movement, where your command can start an agent within the context of the agent starting it. 
* #{files} is the location where CALDERA should download files, when requested. When an agent is started on a computer, it records the #{files} variable for itself, which is typically a writable temporary directory. Then, anytime you reference #{files}, the agent knows to reference that directory. All files downloaded from CALDERA during an operation are stored, by default, in that location.

Global variables can be identified quickly because they will be single words.

You can use these global variables freely and they will be filled in before the ability is used. Alternatively, you can write in your own variables and supply CALDERA with facts to fill them in. 

**Payload**: A file which the ability requires in order to run. In the windows executor above, the payload is wifi.ps1. This means, before the ability is used, the agent will download wifi.ps1 from CALDERA (storing it in the location #{files}). If the file already exists in #{files}, it will not re-download it. You can store any type of file in the payload directories of any plugin.

**Cleanup**: An instruction that will reverse the result of the command. This is intended to put the computer back into the state it was before the ability was used. For example, you if your command creates a file, you can use the cleanup to remove the file. Cleanup commands run after an operation, in the reverse order they were created. Cleaning up an operation is also optional, which means you can start an operation and instruct it to skip all cleanup instructions. 

Cleanup is not needed for abilities, like above, which download files through the payload block. Upon an operation completing, all payload files will be removed from the client (agent) computers.

**Parser**: An instruction to parse the output of the command into a new fact. Let's look at an example ability that uses a parser:
```
- id: 0360ede1-3c28-48d3-a6ef-6e98f562c5af
  name: GetComputers (Alice)
  description: Get a list of all computers in a domain
  tactic: discovery
  technique:
    attack_id: T1003
    name: discovery
  executors:
    windows:
      command: |
        Import-Module #{files}\PowerView.ps1 -Verbose -Force;
        Get-NetComputer;
      payload: PowerView.ps1
      parser:
        name: regex
        property: host.host.fqdn
        script: '[\S]+'
```

A parser block requires a name, property and script. Here's how you can read this: the command will be passed through the regex script, resulting in a list of host.host.fqdn facts. The resulting list of facts can then be used inside other abilities via variables.

There are currently 3 named parsers:

1. **regex**: the script should contain a Python regex expression
2. **json**: the script should contain a key you want to parse the value out of. If the JSON is nested, use comma-separated keys (level1,level2,level3)
3. **line**: the script should be an empty string. Using this parser, CALDERA will ignore the script field and "parse" each line of the output as a separate fact.

Abilities can also make use of two CALDERA REST API endpoints, [file upload and file download](https://github.com/mitre/caldera/wiki/File-upload-and-download).

***

[What is a fact?](https://github.com/mitre/caldera/wiki/What-is-a-fact)