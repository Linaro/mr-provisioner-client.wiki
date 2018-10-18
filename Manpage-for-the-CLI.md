# Command Line Interface - manpage

mrp_client.py --mrp-url [MRP_URL] --mrp-token [MRP_TOKEN] --verbose [SUBCOMMAND] --action [ACTION] ...
### Image management
mrp_client.py --mrp-url [MRP_URL] --mrp-token [MRP_TOKEN] --verbose image --action {check, upload} --image_type {Initrd, Kernel, bootloader} --description [DESCRIPTION] --arch [ARCH] --image-path [REQUIRED IF UPLOAD] --public --knowngood (flags that switch those to True, default is False)
### Preseed Management
mrp_client.py --mrp-url [MRP_URL] --mrp-token [MRP_TOKEN] --verbose preseed --action {check, upload} --preseed-type {preseed, kickstart} --description [DESCRIPTION] --preseed-name [PRESEED_NAME] --preseed-path [REQUIRED IF UPLOAD] --public --knowngood (flags that switch those to True, default is False)
### Machine State Management
mrp_client.py --mrp-url [MRP_URL] --mrp-token [MRP_TOKEN] --verbose state --action {setparams, getparams, provision} --machine [MACHINE_NAME] --preseed-name [PRESEED_NAME] --kernel-desc [KERNEL_DESCRIPTION] --initrd-desc [INTRD_DESCRIPTION] --kernel-opts (kernel options) --arch [ARCH] --subarch [SUBARCH] --netboot (True or False, default is not changing current state)

While using the provision action the netboot flag is implicitly set to True (MrP's API does that).
### Querying Network Information
mrp_client.py --mrp-url [MRP_URL] --mrp-token [MRP_TOKEN] --verbose net --action {getip, getmac, getnetmask} --machine [MACHINE_NAME] --interface (the name of the machine's interface to query, default is eth1)

## Base
mrp_client.py is the CLI's point of entry in the client.
There are _3_ basic parameters to give to mrp_client.py irrespective of the query, which are:
- --mrp-url [MRP_URL]: the URL (including eventual port number) of the server (e.g. 'http://mr-provisioner:8080')
- --mrp-token [MRP_TOKEN]: the authentication token corresponding to your user account on this instance of MrP.
- --verbose : a flag to pass, each occurence of the flag increasing the level of verbosity.

## Querying a Machine's network state
To query a machine's interface state, one has to use the 'net' positional subcommand and then either query for the IP, the MAC or the netmask of the interface with the actions 'getip', 'getmac', 'getnetmask' respectively.
The machine name is a required argument. The interface name defaults to eth1.

## Image Management
To manage images on MrP (the ones your account has access to, beware of the public flag), you use the 'image' subcommand and then you either choose the action 'check' to verify that a certain image is present on MrP.
You can also choose the action 'upload' to upload an image to MrP. Internally the client will first check if it is already present, if it is, it will do nothing.
The two flags ; --public and --knowngood activate, when present on the command line, the corresponding settings in MrP.

## Preseed Management
To manage preseed on MrP (the ones your account has access to, beware of the public flag), you use the 'preseed' subcommand and then you either choose the action 'check' to verify that a certain preseed is present on MrP.
You can also choose the action 'upload' to upload a preseed to MrP. Internally the client will first check if it is already present, if it is, it will do override the existing preseed.
The two flags ; --public and --knowngood activate, when present on the command line, the corresponding settings in MrP.

## Machine State Management
To manage a machine's state in MrP (at least the state of the machines you have acces to), you use the 'state' subcommand and then you can choose the action to 'getparams' to get the current provisioning state of the machine. This entails a printed out list of the current subarchitecture, kernel image, kernel options, initrd image and preseed that are affected to this machine. This state implies that the machine as either been provisioned or will be provisioned with this state. Note that MrP's API does not allow one to determine if the state of the last provisioning of a machine.
You can also choose the action 'setparams' to define the provisioning state of the machine. If you provide the flag '--netboot' followed by a boolean value ('True', 'true', 'yes', 'y', 't' or 'False', 'false', 'no', 'n', 'f') this will set the 'Netboot Enabled' setting to the corresponding value in MrP. Without this flag, the 'Netboot Enabled' setting is not changed from its previous state.
You can also choose the action 'provision', which will set the provisioning state of the machine to the supplied one, and ask MrP to provision the machine.