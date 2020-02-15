epfiot main appliance can run in a the libvirt default network.

I recommend to add the next rule once you have the mac address:

```
virsh net-update default add ip-dhcp-host "<host mac='$MAC_ADDRESS'     
name='epfiot' ip='192.168.122.2'/>" --live --config
```