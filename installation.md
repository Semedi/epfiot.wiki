### check kvm module is installed
```
$ lsmod | grep kvm

kvm_intel             200704  0
kvm                   606208  1 kvm_intel
irqbypass              16384  1 kvm

```

### install dependencies:

```
sudo apt install qemu libvirt0 libvirt-clients libvirt-daemon ovmf
```