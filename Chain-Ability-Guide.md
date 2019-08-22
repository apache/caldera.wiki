## Chain Ability Guide
This guide focuses on the steps involved in creating a custom ability in CALDERA's Chain mode. All Chain mode 
abilities can be loaded from a yaml file during startup, or edited in the Chain mode web UI. Abilities 
added to Chain mode enhance the capability of Chain mode's adversaries, and are limited only by what users can script 
through a command line interface. 

### Key Framework
Every ability within Chain mode has a basic template that allows them to be properly utilized. In general, the 
information required is as follows:

| entry     | value                                                                             |
|-----------|-----------------------------------------------------------------------------------|
|id         | a randomly chosen uuid representing this ability                                  |
|name       | the given name for this ability                                                   |
|description| a description for this ability                                                    |
|tactic     | the associated ATT&CK tactic for this ability                                     |
|technique  | the associated ATT&CK technique for this ability (both ATT&CK ID and name)        |
|platforms  | the platforms this ability should run on (this requires both platform and command)|

In order for a ability to be cleanly loaded, the ability files need to be stored in a location CALDERA will check 
for, such as the Stockpile plugin's abilities directory. 
### Example Ability
As a demonstration, this guide will walk through the breakdown of an existing ability, specifically 'Bypass 
ExecutionPolicy', a defense evasion tactic included in the stockpile plugin. Reproduced here is the entire block of 
the source yaml file:
```yaml 
- id: 3864fd22-5c63-41c9-bdbc-a66b5ffa3f5e
  name: Bypass ExecutionPolicy
  description: Ensure the ExecutionPolicy is turned to Bypass
  tactic: defensive-evasion
  technique:
    attack_id: T1064
    name: Scripting
  platforms:
    windows:
      psh:
        command: |
          $shell = New-Object -ComObject Wscript.Shell
          Set-ExecutionPolicy Bypass | echo $shell.sendkeys("Y`r`n")
``` 
The first line here, `id: 3864fd22-5c63-41c9-bdbc-a66b5ffa3f5e`, is a randomly chosen unique ID (uuid) used to index 
this ability. When writing your own abilities, this value should be chosen to be unique across the others within 
CALDERA.

The second line, `name: Bypass ExecutionPolicy`, is the name for this ability. Similarly, line 3, 
`description: Ensure the ExecutionPolicy is turned to Bypass`,  describes the ability.

The next four lines document the ATT&CK association for this ability. `tactic: defensive-evasion`, line 4, states 
that this ability is part of the defense evasion category. The next three lines document the specific technique 
employed in this particular ability:
```yaml
technique:
  attack_id: T1064
  name: Scripting
```
Although this information does not have to strictly correlate with ATT&CK, the CALDERA team heavily encourages doing 
so. The corresponding ATT&CK reference for this ability, as specified by the tactic and technique data, can be found 
at https://attack.mitre.org/techniques/T1064.

Next, the ability needs to specify exactly what needs to be executed. For this ability, the design calls for the 
execution of a powershell script. This is denoted as `windows:` in the script, and the actual command is denoted as 
`command:`, both under the `platforms:` entry. CALDERA also supports bash execution, which can be configured using a 
block similar to the one shown below:
```yaml
platforms:
    linux:
      sh:
        command: whoami
```
Finally, although not included in this particular ability, it is possible to include cleanup commands that run 
automatically once a Chain mode operation completes, as well as reference scripts that perform more complex actions. 
The way users can configure this is similar to the following:
```yaml
platforms:
    linux:
      sh:
        command: testing.ps1 provided_argument_to_script
        cleanup: ls
        payload: testing.ps1
```

![alt text](https://github.com/mitre/caldera-docs/blob/master/images/ability.PNG "Integrated Bypass ExecutionPolicy ability")