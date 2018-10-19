To manage preseeds on MrP (the ones your account has access to, beware of the public flag), you use the 'preseed' command and then you can choose the action:

The command is `preseed` and the available actions are:
* `check`: Given a name and a type, check to see if the preseed exists in MrP.
* `upload`: Given all the necessary information below, upload the local file into MrP.

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

action  | type               | preseed-name | preseed-path |_description_          | _public_ | _knowngood_ 
---------|--------------------------|-------------|---------------|--------|-----------|----------------------------------
check   | preseed (Debian) / kickstart (CentOS) | name        |               |        |           |
upload  | preseed (Debian) / kickstart (CentOS) | name      | local path to upload   | description | _bool_   | _bool_      |
