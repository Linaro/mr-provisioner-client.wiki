You can use the mrp-client to manage Mr-Provisioner to query provisioning state, for a given machine. 

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

Command | action    | machine | interface      |
--------|-----------|---------|----------------|
state   | getparams | name    | name (def=eth1)|
state   | setparams | name    | name (def=eth1)|
state   | provision | name    | name (def=eth1)|