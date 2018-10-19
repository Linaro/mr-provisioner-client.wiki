# Command Line Interface - manpage
## Base
mrp_client.py is the CLI's point of entry in the client.
There are _3_ basic parameters to give to mrp_client.py irrespective of the query, which are:
- --mrp-url [MRP_URL]: the URL (including eventual port number) of the server (e.g. 'http://mr-provisioner:8080')
- --mrp-token [MRP_TOKEN]: the authentication token corresponding to your user account on this instance of MrP.
- --verbose : a flag to pass, each occurence of the flag increasing the level of verbosity.

**WARNING: Assume _everyhting_ is case-sensitive**

## Querying a Machine's network state
To query a machine's interface state, one has to use the 'net' positional subcommand and then either query for the IP, the MAC or the netmask of the interface with the actions 'getip', 'getmac', 'getnetmask' respectively.
The **machine name is a required argument**. The **interface** name **is a required argument** as well.

## Image Management
To manage images on MrP (the ones your account has access to, beware of the public flag), you use the 'image' subcommand and then you can choose the action: 
- 'check' to verify that a certain image is present on MrP.
- 'upload' to upload an image to MrP. Internally the client will first check if it is already present, if it is, it will do nothing.
The two flags ; --public and --knowngood activate, when present on the command line, set to True the corresponding settings in MrP (else they are False)

## Preseed Management
To manage preseeds (and kickstarts) on MrP (the ones your account has access to, beware of the public flag), you use the 'preseed' subcommand and then you can choose the action: 
- 'check' to verify that a certain preseed is present on MrP.
- 'upload' to upload a preseed to MrP. Internally the client will first check if it is already present, if it is, it will **override the existing preseed.**
The two flags ; --public and --knowngood activate, when present on the command line, set to True the corresponding settings in MrP (else they are False)

## Machine State Management
To manage a machine's state in MrP (at least the state of the machines you have acces to), you use the 'state' subcommand and then you choose the action to do:
- 'getparams' to get the current provisioning state of the machine. This entails a printed out list of the current subarchitecture, kernel image, kernel options, initrd image and preseed that are affected to this machine. This "state" implies that the machine as either been provisioned or will be provisioned with this state. _Note that MrP's API does not allow one to determine the state a machine was last provisioned with.
- 'setparams' to define the provisioning state of the machine. If you provide the flag '--netboot' followed by a boolean value ('True', 'true', 'yes', 'y', 't' or 'False', 'false', 'no', 'n', 'f') this will set the 'Netboot Enabled' setting to the corresponding value in MrP. _Without this flag, the 'Netboot Enabled' setting is not changed from its previous state._
- 'provision', which will set the provisioning state of the machine to the supplied one, and ask MrP to provision the machine.