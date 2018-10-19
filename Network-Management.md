You can use the mrp-client to manage Mr-Provisioner to query the details of the network, from a given machine. 

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

Command | action  | machine | interface      |
--------|---------|---------|----------------|
net     | getip   | name    | name (def=eth1)|
net     | getmac  | name    | name (def=eth1)|
net     | getmask | name    | name (def=eth1)|