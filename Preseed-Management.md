To manage preseeds on MrP (the ones your account has access to, beware of the public flag), you use the 'preseed' command and then you can choose the action:

The command is `preseed` and the available actions are:
* `check`: Given a name and a type, check to see if the preseed exists in MrP.
* `upload`: Given all the necessary information below, upload the local file into MrP.

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

action  | type               | preseed-name | preseed-path |_description_          | _public_ | _knowngood_ 
---------|--------------------------|-------------|---------------|--------|-----------|----------------------------------
check   | type | name        |               |        |           |
upload  | type | name      | local path to upload   | description | _bool_   | _bool_      |

Notes:
* The preseed types are: `preseed` | `kickstart`
* The path is relative to the first python file called, here mrp_client.py (absolute paths are highly recommended)
* The capitalisation of all fields is **important**
* The boolean here is **not** ternary. If used, sets true, if not, remains false