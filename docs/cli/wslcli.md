---
icon: fontawesome/brands/linux
tags:
  - WSL
---

# Windows Subsystem for Linux (WSL) CLI Cheat Sheet

## Basic Commands

### Installation

Open PowerShell in administrator mode by right-clicking and selecting "Run as administrator", enter the wsl --install command, then restart your machine
``` pwsh
wsl --install
```

### List available Linux distributions

See a list of the Linux distributions available through the online store
``` pwsh
wsl --list --online
```

### List installed Linux distributions

List your installed Linux distributions, including state and the version of WSL running the distribution
``` pwsh
wsl --list --verbose
```

List only distributions that are currently running
``` pwsh
wsl --list --running
```


### Change the default Linux distribution installed

To change the distribution installed, enter:
``` pwsh
wsl --install <Distro>
```

Replace <Distro> with the name of the distribution you would like to install.

### Run a specific WSL distribution

To run a specific wsl distribution from within PowerShell without changing your default distribution, use the command:
``` pwsh
wsl --distribution <Distro>
```

### Set default Linux distribution

Set the default Linux distribution that WSL commands will use to run
``` pwsh
wsl --set-default <Distro>
```

### Update WSL

Update your WSL version to the latest version
``` pwsh
wsl --update
```

### Check WSL version

Check the version information about WSL and its components
``` pwsh
wsl --version
```

### Check WSL status

See general information about your WSL configuration
``` pwsh
wsl --status
```

### Shutdown

Immediately terminate all running distributions and the WSL 2 lightweigth utility virtual machine
``` pwsh
wsl --shutdown
```

### Terminate

Terminate a specified distribution
``` pwsh
wsl --terminate <Distro>
```

### Unregister or uninstall a Linux distribution

Unregister and uninstall a WSL distribution
``` pwsh
wsl --unregister <Distro>
```

### Import a distribution

Imports the specified tar file as a new distribution
``` pwsh
wsl --import <Distro> <InstallLocation> <FileName>
```

### Export a distribution

Exports a snapshot of the specified distribution as a new distribution file
``` pwsh
wsl --export <Distro> <FileName>
```

## Options and Help

```
wsl --help
```

## Additional References

[^1]: https://learn.microsoft.com/en-us/windows/wsl/
[^2]: placeholder