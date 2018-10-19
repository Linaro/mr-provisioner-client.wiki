You can use the mrp-client to manage Mr-Provisioner to query provisioning state, for a given machine. 

The command is `state` and the actions are:
* `getparams`: Print the parameters of a machine by name
* `setparams`: Set the parameters of a machine by name
* `provision`: PXE boot a machine, forcing the netboot flag

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

action  | machine | initrd-desc | kernel-desc | preseed-name | kernel-opts | arch | subarch | netboot|
-----------|---------|-------------|-------------|--------------|-------------|------|---------|--------|
`getparams` | name    |   |   |    |   | | |  |
`setparams` | name    | initrd | kernel | preseed | kernel-opts | arch | subarch | _bool_ |
`provision` | name    | initrd | kernel | preseed | kernel-opts | arch | subarch |  |

Notes:
* The architecture types are created in Mr-Provisioner, ex: `Intel` | `AArch64`
* The sub-architecture is the bootloaders' type, created in Mr-Provisioner, ex: `Grub`
* The `netboot` option is ternary, ie, if not provided on update, the existing value remains.
* The `initrd`, `kernel` and `preseed` names must exist in the provisioner. Use `image` and `preseed` controls to upload them.
* `setparams` will overwrite the existing options on the machine. For temporary changes, use `getstate` to restore the original state later.
* `provisioning` will **not** overwrite the existing options but will provision with the provided options. This is preferred for provisioning, instead of `getstate`+ `pxeboot` + `setstate`. It also assumes `netboot` is True.
* Mr-Provisioner's API mandates all fields for `setparams`, so the only current way to altering some (but not all) of them is to use `getparams` first, update, then `setparams`