### Importing the Module

To use the `procprotect` package, you can import the necessary module in your script and use it like this:

### Example
```python
from procprotect.main import *        #- import Package

proc_protector = procprotectClass(
    # global (time in seconds)
    loop_timeout = 0.5,               #- check intervals (loops with 0 delay causes high cpu usage)
    debug = True,
    detectionReaction = ["exit"],     #- Reaction when a Check returns True *³
    # anti debug
    anti_debug = True,                #- Enable anti debugging Checks
    anti_debug_checks =
    [
        "TracerPid",                  #- Check for debuggers using file tracks
        "WindowNames",                #- Will Check for blacklisted Process Titles if one is found it will not run
        "ProcessNames"                #- Will Check for blacklisted Processes if one is open it will not run
    ],
    anti_debug_custom_lists = {
        "windowNames": None,          #- If None: will default to standard list *²
        "ProcessNames": None,         #- If None: will default to standard list *²
    },
    # anti VM check
    anti_vm = True,                   #- Enable VM Check
    anti_vm_checks =
    [
        "KnownIps",                   #- Will check if the Computer ip is in a list with known VM ip`s
        "VMPaths",                    #- Will check for paths that usually only exist on VM`s
        "ProcessNames",               #- Will Check for Processes that usually only run on VM`s
        "ManufactureRelease",         #- Will Check if the Release (sys version) is from a VM
    ],
    anti_vm_custom_lists = {
        "knownIps": None,             #- If None: will default to standard list *²
        "ProcessNames": None,         #- If None: will default to standard list *²
    }
)

if __name__ == "__main__":
    proc_protector.run()´             #- Run Checks in a thread (start thread before anything else!)

    # Your code here ...
```

***²:**
Custom Lists can be provided with this formatting
```
# e.g
custom_ips = ["0.0.0.0", "0.0.0.0"]
custom_process_names = ["vm.exe", "Vmbox.exe"]
custom_window_names = ["x64_dbg", "debugger"]
...
        "knownIps": custom_ips,
        "ProcessNames": custom_process_names,
        ...
        "windowNames": custom_window_names,
...
```

***³:**
Actions that will call when a check Returned True: e.g. a debugger is detected   
Actions:
```
"exit" # will close the app

# e.g
...
    detectionReaction = ["exit"],
...
```