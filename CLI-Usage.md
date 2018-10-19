## Base
mrp_client.py is the CLI's point of entry in the client.
There are _3_ basic parameters to give to mrp_client.py irrespective of the query, which are:
- **mrp-url**: the URL (including eventual port number) of the server (e.g. 'http://mr-provisioner:8080')
- **mrp-token**: the authentication token corresponding to your user account on this instance of MrP.
- **verbose**: each occurrence of the flag increasing the level of verbosity.

### Important Notes

* The token you use must have the required permissions
  * User tokens cannot see the machines they're not associated with, for example
* The **capitalisation** of some fields is important
* Some arguments with a bool type (--flag or --flag=True) are _ternary_:
  * No flag: no change
  * Flag or Flag=True|Yes|1: change to true
  * Flag=False|No|0: False change it to false

This will be noted on the respective pages.

## Commands and actions

The following commands (and actions) are implemented:

* [Network Management](https://github.com/Linaro/mr-provisioner-client/wiki/Network-Management)
* [Image Management](https://github.com/Linaro/mr-provisioner-client/wiki/Image-Management)
* [Preseed Management](https://github.com/Linaro/mr-provisioner-client/wiki/Preseed-Management)
* [Machine State Management](https://github.com/Linaro/mr-provisioner-client/wiki/State-Management)
