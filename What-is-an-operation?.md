An operation is started when you point an adversary at a group and have it run all capable abilities. 

An operation can be started with a number of optional configurations:

* **Planner**: You can select which logic library - or [planner](https://github.com/mitre/caldera/wiki/What-is-a-planner%3F) - you would like to use.
* **Cleanup**: After the operation completes, it can execute all cleanup instructions for each ran [ability](https://github.com/mitre/caldera/wiki/What-is-an-ability%3F). 
* **Fact source**: You can attach a [source of facts](https://github.com/mitre/caldera/wiki/What-is-a-fact%3F) to an operation. This means the operation will start with "pre-knowledge" of the facts, which it can use to fill in variables inside the abilities. 
* **Stealth**: An operation can either run normally or it can run in stealth. Running an operation in stealth means the operation will obfuscate each ability command so defensive measures are less likely to notice them. 
* **Jitter**: Agents normally check in with CALDERA every 60 seconds. Once they realize they are part of an active operation, agents will start checking in according to the jitter time, which is by default 2/8. This fraction tells the agents that they should pause between 2 and 8 seconds (picked at random each time an agent checks in) before using the next ability. 

When an operation runs, if it collects any new facts, a new fact source will be created automatically. This means that you can attach the [facts](https://github.com/mitre/caldera/wiki/What-is-a-fact%3F) found in one operation to bootstrap another one.

***

[The local.yml file](https://github.com/mitre/caldera/wiki/The-local.yml-file)