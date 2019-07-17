## Adversary Technique Guide
This guide focuses on the steps involved in creating a custom technique for CALDERA's Adversary mode. Unlike Chain 
mode's abilities, Adversary mode's techniques are custom python classes, and are much more heavily integrated into 
CALDERA than the yaml files used in Chain. In exchange for this, Adversary mode capabilities are significantly more 
robust, and can be used to greater effect, abet with more complexity involved. Users should create Adversary mode 
techniques if the actions they wish to perform are more complex than simple command lines, or if the output requires 
some manipulation in order to be useful.

### Key Framework
##### Step Outline
Techniques in Adversary mode are implemented as classes expanding the basic class of `Step`. The 'Copy' step, 
reproduced in part here, provides an example of how this is done. This step can be found in `adversary/app/steps/copy.py`
``` 
class Copy(Step):
    attack_mapping = [('T1105', 'Lateral Movement'), ('T1106', 'Execution')]
    display_name = "copy_file"
    summary = "Copy a file from a computer to another using a mounted network share"

    preconditions = [("rat", OPRat),
                     ("share", OPShare({"src_host": OPVar("rat.host")}))]
    postconditions = [("file_g", OPFile({'host': OPVar("share.dest_host")}))]

    preproperties = ['rat.executable', 'share.share_path']

    postproperties = ['file_g.path']

    deterministic = True

    @staticmethod
    def description(rat, share):
        return "Copying an implant from {} to {}".format(rat.host.fqdn, share.dest_host.fqdn)

    @staticmethod
    async def action(operation, rat, share, file_g):
        filepath = "\\" + operation.adversary_artifactlist.get_executable_word()
        await operation.execute_shell_command(rat, *cmd.copy(rat.executable, share.share_path + filepath))
        await file_g({'src_host': share.src_host, 'src_path': rat.executable, 'path': share.mount_point + filepath,
                      'use_case': 'rat'})
        return True

    @staticmethod
    async def cleanup(cleaner, file_g):
        for file in file_g:
            await cleaner.delete(file)

```
This example step shows the three mandatory methods to implement: `description`, `action`, and `cleanup`. Each of 
these does what you would expect them too, specifically that `description` returns a text string describing the step
 (shown in the UI when the step is run), `action` executes the actual action involved in the operation before 
 returning True to indicate success, and `cleanup` to handle cleanup. 
 
 In addition to these functions, each step needs to set a couple of values in order for it to be properly managed by 
 CALDERA's Adversary mode planner. 
```
attack_mapping = [('T1105', 'Lateral Movement'), ('T1106', 'Execution')]
```
This value configures the ATT&CK mapping for a given step. This is used in the UI for sorting purposes.
```
display_name = "copy_file"
```
This value configures the displayed name for a given step when within the UI.
```
summary = "Copy a file from a computer to another using a mounted network share"
```
This value provides a brief text description to the UI for use when selecting a given step.
```
preconditions = [("rat", OPRat), ("share", OPShare({"src_host": OPVar("rat.host")}))]
``` 
This value configures what conditions must be met prior to a step being selected by the planner. The first value in 
each pair is the name of the variable to be used elsewhere in the step, while the second is the Type of
 information needed. More information about these types can be found [here](https://github.com/mitre/caldera/wiki/Adversary:-Database-Objects).
```
postconditions = [("file_g", OPFile({'host': OPVar("share.dest_host")}))]
```
In a similar manner to 'preconditions', postconditions tells the planner what it can get out of running a given step.
```
preproperties = ['rat.executable', 'share.share_path']
```
'preproperties' are very similar to preconditions, but are not actually used by the step - they simply need to exist.
```
postproperties = ['file_g.path']
```
'postproperties' are similar to postconditions, and give the planner an idea of what it could potentially gain. This 
is used mainly to incentivize the planner to pick this step, and can easily be left empty.
```
deterministic = True
```
This is an entirely optional value that indicates to the planner that this action is deterministic, i.e. should only 
be run once per set of preconditions.

##### General Operation Loop
Although not necessary to understand in order to develop new Adversary mode techniques, it is worth knowing how 
operations interact with steps. In general, the activity flow is similar to the one seen here:
``` 
    operation loop <-------------       -----------parsing<----------------
        |                       |(2)    v                                 | 
        --> planner --> operation execution   ---> operation rat control --     
                                |(1)          |(2)
                                --> chosen step <-------------
                                        |(1)                 |
                                        --> command modules --
```
The operation loop calls the planner, requesting the next step. The planner determines which step should run next 
based on it's current knowledge of the environment, and returns this to the operation loop, which triggers execution 
of the step. This runs the step's action method, which will (often) build actions through the command modules, before 
using the operation core to execute the commands on the target rats. Anything returned from execution is passed 
through the parsing subsystem, which expands the planner's world. Once a step is completed, the execution subsystem  
returns to the main operation loop, and the entire process starts again. If something does not seem to work when you 
are implementing your own custom steps, tracing this operation flow will usually reveal where the issue lies. 
 
### Example Technique
In order to provide a more clear image of the process behind implementing an Adversary mode step/technique, this 
guide will now provide a walkthrough of making a "toy" technique. Specifically, this guide will demonstrate the steps
 involved in creating a step that identifies the current user through the use of `whoami`. The first step in this is 
 to create the new step's file, similar to the following:
``` 
plugins/
    adversary/
        app/
            steps/
                whoami.py
```
Once in place, this skeleton file needs to be update to contain the necessary code. For the purposes of this 
example, this can be achieved like so:
``` 
from plugins.adversary.app.commands import cmd
from plugins.adversary.app.operation.operation import Step, OPFile, OPRat


class WhoAmI(Step):
    attack_mapping = [('T1059', 'Execution')]
    display_name = "whoami"
    summary = "Toy example that executes whoami on an infected machine"

    preconditions = [("rat", OPRat)]
    postconditions = [("file_g", OPFile)]

    preproperties = []

    postproperties = []

    deterministic = True

    @staticmethod
    def description():
        return "Running whoami"

    @staticmethod
    async def action(operation, rat, file_g):
        filepath = "\\" + operation.adversary_artifactlist.get_file_path()
        await operation.execute_shell_command(rat, *cmd.powershell('whoami > {}'.format(filepath)))
        await file_g({'path': filepath, 'use_case': 'rat'})
        return True

    @staticmethod
    async def cleanup(cleaner, file_g):
        for file in file_g:
            await cleaner.delete(file)

```

There are a few important things in this that are worth noting:

1. The step imports objects from the rest of the Adversary plugin, specifically the cmd module and the `OPFile` and 
`OPRat` objects. The first of these, the cmd module, is one of Adversary mode's pre-existing command constructors, 
and can be found in `plugins/adversary/commands/cmd`. There are a lot of possible commands within Adversary mode, and
 a brief overview of them can be found [here](https://github.com/mitre/caldera/wiki/Adversary:-Command-Objects). The other two objects are database objects, as discussed in [OpObjects](https://github.com/mitre/caldera/wiki/Adversary:-Database-Objects).
2. The default values for this step are fairly simple. Since this is command-line execution, this step is an 
implementation of ATT&CK Technique `T1059`, which belongs to the `Execution` tactic. The display name and summary are
 relatively self-explanatory. The precondition simply requires a rat to be operating on the box, which is necessary 
 for commandline actions to be run, while the postcondition specifies that a file is created (specifically containing
  the output of `whoami`). The provided description method content is a simply blurb, but could be made more complex 
  if desired.
3. The main functionality of the step is performed within the `action` method. The first line here creates a unique
 filepath for this operation, based on the artifact list used by the currently running adversary. After this, the 
 second line requests that Adversary mode execute a shell command on the rat specified by 'rat', specifically the 
 powershell command generated by calling the 'powershell' method in the cmd command module. Once execution is complete, 
 the next line creates the internal tracker needed for the file created by this step, which will be used in cleanup 
 shortly. Finally, the last line of the function returns to let the Adversary system know the step was successful 
 (steps must always return 'True' if successful).
4. Finally, the cleanup function, which triggers if the operation is configured to run cleanup and this step was run,
 iterates through the 'file_g' files generated by this step, and deletes them using the built-in cleanup functions. 
 These functions are located in `plugins/adversary/app/operation/operation` in the `cleanup` method, should the need to 
 examine or modify them arise.
 
With all of this in place, starting the server with Adversary mode enabled will load the new technique, allowing it 
to show up and be used within Adversary mode. ![alt text](https://github.com/mitre/caldera_docs/blob/master/images/newtech.PNG "whoami Step integrated") Although this 
barely scratches the surface of what Adversary mode can do, it should serve as a brief introduction to the components
 involved in using and creating Adversary mode techniques. 