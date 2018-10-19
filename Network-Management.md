You can use the mrp-client to manage Mr-Provisioner to query the details of the network, from a given machine. 

The command is `net` and the actions are:
* `getip`: Get the IP address of the inteface on the machine
* `getmac`: Get the MAC address of the inteface on the machine
* `getmask`: Get the IP mask of the inteface on the machine

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

 action  | machine | interface      |
---------|---------|----------------|
getip   | machine name | name (ex. eth1)
getmac  | machine name | name (ex. eth1)
getmask | machine name | name (ex. eth1)