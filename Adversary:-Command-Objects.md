# Command Objects
This page lists the signatures of the available Adversary mode command modules. These are not fully documented 
here, and should be examined in `plugins/adversary/app/commands` prior to use, due to the interactions between them. 
Creating new commands is a simple as following the process used by the other commands within this collection.
 
### at.py
``` 
def at(remote_host: str=None, args: List[str]=None) -> CommandLine:
def enum(remote_host: str=None) -> CommandLine:
def create(time: str=None, command_line: str=None, remote_host: str=None) -> CommandLine:
```

### cmd.py
```
def copy(src_file_path: str, dst_file_path: str) -> Tuple[CommandLine, Callable[[str], None]]:
def shutdown(reboot: bool, delay: int, force: bool) -> Tuple[CommandLine, Callable[[str], None]]:
def move(src_file_path: str, dst_file_path: str, suppress_overwrite: bool) -> Tuple[CommandLine, Callable[[str], None]]:
def delete(path: str) -> Tuple[CommandLine, Callable[[str], None]]:
def dir_list(search: Union[str, list], b: bool, s: bool, a: str) -> Tuple[CommandLine, Callable[[str], None]]:
def powershell(command: str,parser=parsers.cmd.powershell_file) -> Tuple[CommandLine, Callable[[str], None]]:
```

### command.py
This module provides a basic CommandLine object, used by the other command modules.

### errors.py
This module implements generic error classes for the other command modules.

### footprint.py
``` 
def files() -> Tuple[CommandLine, Callable[[str], None]]:
def password(user: str, password: str) -> Tuple[CommandLine, Callable[[str], None]]:
```

### makecab.py
``` 
def makecab(path: str=None, args: List[str]=None) -> CommandLine:
```

### mimikatz.py
``` 
def sekurlsa_pth(user, domain, ntlm, run) -> MimikatzSubcommand:
def privilege_debug() -> MimikatzSubcommand:
def sekurlsa_logonpasswords() -> MimikatzSubcommand:
def mimi_exit() -> MimikatzSubcommand:
```

### nbtstat.py
``` 
def nbtstat(args: List[str]=None) -> CommandLine:
def n() -> Tuple[CommandLine, Callable[[str], str]]:
```
### net.py
```
def net(args: List[str]=None) -> CommandLine:
def use(remote_host: str, remote_share: str, device: str=None, remote_volume: str=None, user: str=None,
        user_domain: str=None, password: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def time(remote_host: str=None) -> Tuple[CommandLine, Callable[[str], datetime.datetime]]:
def use_delete(remote_host: str, remote_share: str) -> Tuple[CommandLine, Callable[[str], None]]:
def user_add(user_acc: str, user_pw: str) -> Tuple[CommandLine, Callable[[str], None]]:
def user_delete(user_acc: str) -> Tuple[CommandLine, Callable[[str], None]]:
```

### netstat.py
``` 
def netstat(args: List[str]=None) -> CommandLine:
def ano() -> Tuple[CommandLine, Callable[[str], None]]:
def anob() -> Tuple[CommandLine, Callable[[str], None]]:
```

### parsers.py
This module is not explored here, as the methods within are used to parse the return from the other command modules, 
as store the output in the database. 

### powershell.py
``` 
def escape_string(text: str, escape_dollarsign=True):
def escape_string_literally(text: str):
```

### psexec.py
``` 
def copy(ps_file_path: str, rat_file_path: str, user_domain: str, username: str, password: str, target: str,
         elevated: bool = True) -> Tuple[CommandLine, Callable[[str], None]]:
```

### reg.py
``` 
from plugins.adversary.app.commands.command import CommandLine
from typing import List, Callable, Tuple
from plugins.adversary.app.commands import parsers


def reg(remote_host: str=None, args: List[str]=None) -> CommandLine:
def query(remote_host: str=None, key: str=None, value: str=None, switches: List[str]=None) 
        -> Tuple[CommandLine, Callable[[str], List[str]]]:
def add(remote_host: str=None, key: str=None, value: str=None, data: str=None, type:str=None, force: bool=False) 
        -> Tuple[CommandLine, Callable[[str], None]]:
def load(remote_host: str=None, key: str=None, file: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def unload(remote_host: str=None, key: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def delete(remote_host: str=None, key: str=None, value: str=None, force: bool=False) 
        -> Tuple[CommandLine, Callable[[str], None]]:
```

### runas.py
``` 
def runas(user: str, program: str, args: List[str]=None) -> CommandLine:
```

### sc.py
``` 
def sc(args: List[str]=None, remote_host: str=None) -> CommandLine:
def create(path: str=None, name: str=None, remote_host: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def start(name: str=None, remote_host: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def stop(name: str=None, remote_host: str=None) -> Tuple[CommandLine, Callable[[str],None]]:
def query(name: str=None, remote_host: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def delete(name: str=None, remote_host: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
def config(name: str=None, remote_host: str=None, bin_path: str=None, start_name: str=None, password: str=None) -> Tuple[CommandLine, Callable[[str],None]]:
```

### schtasks.py
``` 
def schtasks(args: List[str]=None) -> CommandLine:
def create(task_name: str, exe_path: str, arguments: Union[str, List[str]]=None, remote_host: str=None,
           remote_user: str=None, remote_password: str=None, user: str=None, user_domain: str=None,
           password: str=None, start_time: datetime_mod.datetime=None, schedule_type: str=None) 
        -> Tuple[CommandLine, Callable[[str], None]]:
def delete(task_name: str, remote_host: str=None, user: str=None, user_domain: str=None, password: str=None,
           force: bool=False) -> Tuple[CommandLine, Callable[[str], None]]:
```
### static.py
``` 
def accessFeatA(key_id: int) -> Tuple [CommandLine, Callable[[str], None]]:
def accessFeatB(key_id: int) -> Tuple [CommandLine, Callable[[str], None]]:
def bypassA() -> Tuple [CommandLine, Callable[[str], None]]:
def bypassB() -> Tuple [CommandLine, Callable[[str], None]]:
def logonScriptA() -> Tuple [CommandLine, Callable[[str], None]]:
def logonScriptB() -> Tuple [CommandLine, Callable[[str], None]]:
def shortcutmodify(target_path: str, rat_path: str) -> Tuple[CommandLine, Callable[[str], None]]:
def cleanupCMD(CleanCmd: str) -> Tuple [CommandLine, Callable[[str], None]]:
```

### systeminfo.py
``` 
def systeminfo(args: List[str]=None) -> CommandLine:
def csv(remote_host: str=None, user_domain: str=None, user: str=None, password: str=None) 
        -> Tuple[CommandLine, Callable[[str], Dict]]:
```

### taskkill.py
``` 
def taskkill(args: List[str]=None) -> CommandLine:
def by_image(exe_name) -> Tuple[CommandLine, Callable[[str], None]]:
def by_pid(pid: int) -> Tuple[CommandLine, Callable[[str], None]]:
```

### tasklist.py
``` 
def tasklist(args: List[str]=None) -> CommandLine:
def main(verbose: bool=False, services: bool=False, modules: bool=False, remote_host: Union[None, str]=None,
         user: Union[None, str]=None, password: Union[None, str]=None, user_domain: Union[None, str]=None) 
         -> Tuple[CommandLine, Callable[[str], List[NamedTuple]]]:
```

### winrm.py
``` 
def lateral_movement(ip: str, password: str, domain: str, user: str, file_loc: str) 
    -> Tuple[CommandLine, Callable[[str], None]]:
```

### wmic.py
``` 
def wmic(args: List[str]=None) -> CommandLine:
def create(exe_path: str, arguments: str=None, remote_host: str=None, user: str=None, user_domain: str=None,
           password: str=None) -> Tuple[CommandLine, Callable[[str], None]]:
```

### xcopy.py
``` 
def xcopy(args: List[str], overwrite_destination: bool) -> CommandLine:
def file(source: str, destination: str, overwrite_destination: bool=False) -> Tuple[CommandLine, None]:
def folder(source: str, destination: str, overwrite_destination: bool=False) -> Tuple[CommandLine, None]:
```