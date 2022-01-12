Prerequisites:
* VSCode with remote SSH plugin
* IntelliJ
* accessible SSH connection to desired server

Assumptions:
* There is an instance of iSanteplus running with debugging enabled on port 1044 (see here for instructions TBC)

1. Open VSCode
2. Connect to desired server through remote SSH plugin
* download the SSH plugin if not already
* bring up command pallet (command/ctrl+shift+p)
* write 'SSH config' and open SSH configuration file
* add entry for your ssh connection if it doesn't exist 
```
Host alias
  User ubuntu
  HostName <ip-config>
```

