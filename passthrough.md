Open Virtual Machine Firmware is a project to enable UEFI support for virtual machines.

Starts with Linux 3.9 and recent version of QEMU, it is possible to passthrough a graphics card ofering the VM native graphics performance.

### Prerequisites:
* CPU must shupport hardware virtualization (kvm) and IOMMU (passthrough).
* motherboard supporting IOMMU
* guest gpu must support UEFI

## enblae IOMMU
* BIOS Settings enabled (VT-d)
* For Intel CPUs (VT-d) set intel_iommu=on kernel parameter

## Libvirt
* dependencies:
   - qemu
   - libvirt
   - obvmf
* add the path to your OVMF firmware and runtime:

```
/etc/libvirt/qemu.conf
-----------------------
nvram = [
	"/usr/share/ovmf/x64/OVMF_CODE.fd:/usr/share/ovmf/x64/OVMF_VARS.fd"
]
```


### Guest configuration

* Set firmware to uefi.
example:
```
Hypervisor: KVM
Architecture: x86_64
Emulator: /usr/bin/qemu-system-x86_64
Chipset: Q35
Firmware: UEFI x86_64: /usr/share/OVMF/OVMF_CODE.fd
```

* Cpu mode: host-passthrough
* Add a SCSI controller 'VirtIO SCSi' model to minimize IO overhead, change your storage controller to scsi.
