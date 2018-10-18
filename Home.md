# The Client

This project is a python client to the [mr-provisioner](https://github.com/mr-provisioner/mr-provisioner) service.
As such it supports most of the features of Mr Provisioner:
- Retrieving details on machines in MrP : 
  - IP, MAC and netmask of a machine's interface
  - Provisioning State : initrd, kernel, kernel options, subarchitecture (i.e. bootloader) and preseed with which the machine will/has been provisioned
- Managing images:
  - Checking if an image (kernel, initrd, bootloader) is present on Mr Provisioner
  - Upload an image to Mr Provisioner
- Managing preseeds:
  - Checking if a preseed (or kickstart) is present on Mr Provisioner
  - Create or modify a preseed in Mr Provisioner.
- Managing a Machine's state:
  - Setting provisioning state
  - Provisioning the machine with a given state.
  - Powering on, off, rebooting to disk, bootloader shell or PXE (pending bug fix in Mr Provisioner).

The client as of now supports one way of interfacing : directly via the command line.
The man page can be found [here](https://github.com/Linaro/mr-provisioner-client/wiki/Manpage-for-the-CLI)

# Future

In the future, the client will have Ansible bindings so it can be used directly from a module (of course it supports shell calls).

Other operations that are not supported by the client will come to it as need for them arises.
If you need a feature that is supported by the API but not by the Client, feel free to open an issue... or a Pull Request ! All comments are welcome !