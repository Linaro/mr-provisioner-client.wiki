You can use the mrp-client to manage Mr-Provisioner to query provisioning state, for a given machine. 

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

Command |   action  | machine | initrd-desc | kernel-desc | preseed-name | kernel-opts | arch | subarch | netboot|
--------|-----------|---------|-------------|-------------|--------------|-------------|------|---------|--------|
state   | getparams | name    | Not needed  | Not needed  | Not needed   |  Not needed |NoNeed|NotNeeded| NoNeed |
state   | setparams | name    | description | description |     name     | kernel-opts | arch | subarch | boolean|
state   | provision | name    | description | description |     name     | kernel-opts | arch | subarch | NoNeed |

**_NOTE: If netboot flag is not supplied, its current state in MrP will be used_**