To manage images on MrP (the ones your account has access to, beware of the public flag), you use the 'image' command and then you can choose the action:

The command is `image` and the available actions are:
* `check`: Given a name and a type, check to see if the image exists in MrP.
* `upload`: Given all the necessary information below, upload the local file into MrP.

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

action  | image-type | description | arch          | public | knowngood | image-path
---------|-----------|-------------|---------------|--------|-----------|----------------------------------
`check`   | type | name        |    |        |           |
`upload`  | type | name        | arch-name | _bool_   | _bool_      | local path to upload

Notes:
* The image types are: `Kernel` | `Initrd` | `bootloader`
* The architecture types are created in Mr-Provisioner, ex: `Intel` | `AArch64`
* The path is relative to the first python file called, here mrp_client.py (absolute paths are highly recommended)
* The capitalisation of both fields are **important**
* The boolean here is **not** ternary. If used, sets true, if not, remains false
* Arguments in _italics_ are possible but not mandatory

