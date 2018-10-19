You can use the mrp-client to manage Mr-Provisioner to query provisioning state, for a given machine. 

The command is `state` and the actions are:
* `getparams`: Print the parameters of a machine by name
* `setparams`: Set the parameters of a machine by name
* `provision`: PXE boot a machine, forcing the netboot flag

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

action  | machine | initrd-desc | kernel-desc | preseed-name | kernel-opts | arch | subarch | netboot|
-----------|---------|-------------|-------------|--------------|-------------|------|---------|--------|
getparams | name    |   |   |    |   | | |  |
setparams | name    | initrd name | kernel name | preseed name | kernel-opts | arch | subarch | bool |
provision | name    | initrd name | kernel name | preseed name | kernel-opts | arch | subarch |  |

**_NOTE: If netboot flag is not supplied, its current state in MrP will be used_**