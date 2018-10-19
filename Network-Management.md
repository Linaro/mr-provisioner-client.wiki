You can use the mrp-client to manage Mr-Provisioner to query the details of the network, from a given machine. 

The command is `net` and the actions are:
* `getip`: Get the IP address of the inteface on the machine
* `getmac`: Get the MAC address of the inteface on the machine
* `getmask`: Get the IP mask of the inteface on the machine

In addition to the base requirements (URL/token), these are the arguments for each of the network control's actions:

 action  | machine | interface      |
---------|---------|----------------|
`getip`   | machine name | ifname
`getmac`  | machine name | ifname
`getmask` | machine name | ifname

Notes:
* The machine name can contain spaces, but needs to be quoted, ex.: "My Machine"
* The interface name is the one that is connected to the DHCP/provisioning network, ex. "eth1".