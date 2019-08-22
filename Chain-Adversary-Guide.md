## Chain Adversary Guide
This guide focuses on the steps involved in creating a custom adversary for use in CALDERA's Chain mode. All Chain 
mode adversaries can be loaded from a yaml file during startup, or created and edited directly in the Chain mode web 
UI. Adversaries within Chain mode utilize Chain mode [Abilities](https://github.com/mitre/caldera/wiki/Chain-Ability-Guide) in order to accomplish goals in phases, and are limited only by the available techniques contained with those Abilities. 

### Key Framework
Every adversary within Chain mode has a basic template that allows them to be properly utilized by the chosen planner.
In general, the information required is as follows:

| entry     | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
|name       | the given name for this adversary                                                 |
|description| a description for this adversary                                                  |
|phases     | a break down of each ability to run for each operational phase                    |

In order for a adversary to be loaded via the template file, it must be listed within a template file referenced by 
Caldera, such as `adversaries.yml`, located within the stockpile plugin as `stockpile/adversaries.yml`. 
Alternatively, adversaries can be introduced into Caldera's Chain mode using the web ui, though this method will not 
persist between database rebuilds.

### Example Adversaries
#### Via GUI
Building an adversary through Chain mode's UI is very straightforward. First, open up the Chain mode module within 
the Caldera web UI. Form here, click on the Adversaries button on the control bar, which will open up the 'Manage 
adversaries' module. Any existing adversaries can be selected from the drop down menu, but for the purposes of this 
guide, toggle the 'VIEW' slider over to 'ADD'. Enter any desired name, such as 'Demo1', and an associated description. 
At this point, all that remains is linking the actual abilities to given phases. This is accomplished by selecting the
target phase from the 'select phase' dropdown, and entering the ability ID into the box below it. Ability IDs can be
obtained by looking up the appropriate Ability within the Abilities module, or by using the value specified in the 
source ability file. In this case, the demonstration Adversary will use `2dece965-37a0-4f70-a391-0f30e3331aba` 
(Discover antivirus programs) and `5c4dd985-89e3-4590-9b57-71fed66ff4e2` (Permission Groups Discovery) in phase 1, and 
`3aad5312-d48b-4206-9de4-39866c12e60f` (Credentials in Registry) in phase 2. Once added, hitting 'Save adversary' 
will complete the creation process, and provide a usable adversary for Chain mode, similar to the one shown here. 
![alt text](https://github.com/mitre/caldera-docs/blob/master/images/chain_adv_gui.PNG "New Adversary Demo1, built via GUI")
#### Via File
Alternatively, adversaries can be built through the `adversaries.yml` files loaded during the initialization of a 
plugin. In this case, the guide will demonstrate the creation of the `Demo2` adversary using the stockpile plugin's 
adversaries file (`stockpile/adversaries.yml`). Specifically, the following entry should be added to the end of the 
file:
```yaml
- name: Demo2 
  description: Demonstrates loading from the adversaries file
  phases:
    1:
      - ac22dcfd-33aa-42cd-89ef-cfd3aea78933 #psexec
    2:
      - baac2c6d-4652-4b7e-ab0a-f1bf246edd12 #mimikatz
      - aaf34d82-aea9-4278-8ec4-789653e4f5d9 #users
      - 6131397e-7765-424e-a594-3d7fb2d93a6a #network domain
      - 85341c8c-4ecb-4579-8f53-43e3e91d7617 #arp
```
Demo2 is a very simple adversary that tries to gather information about it's environment. Each individual ability 
involved in this adversary is commented on in the template, so this guide will not dig any deeper. The next time 
Caldera is started, the updated `adversaries.yml` file will be loaded, resulting in the adversary appearing within 
Chain mode, ready for use, as shown here. ![alt text](https://github.com/mitre/caldera-docs/blob/master/images/chain_adv_file.PNG "New Adversary Demo2, built via File")

Between the ability to create custom Abilities and Adversaries within Caldera, Chain mode provides the framework to 
create simple automation for all kinds of testing actions.