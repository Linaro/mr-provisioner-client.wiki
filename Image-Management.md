To manage images on MrP (the ones your account has access to, beware of the public flag), you use the 'image' command and then you can choose the action:

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

Command | action  | image-type               | description | arch          | public | knowngood | image-path
--------|---------|--------------------------|-------------|---------------|--------|-----------|------------
image   | check   | Kernel/Initrd/bootloader | name        |               |        |           |
.       | upload  | Kernel/Initrd/bootloader | name        | Intel/AArch64 | bool   | bool      | ?

Notes:
* The capitalisation of image-type and arch are **important**
* The `bool` type is ternary:
  * _No flag_: None (no change)
  * _Flag or Flag=True|Yes|1_: True (change to true)
  * _Flag=False|No|0_: False (change it to false)

TODO: Apply ternary state to all Boolean flags