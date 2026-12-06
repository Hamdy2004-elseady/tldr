# virt-host-validate

> Validate that the host is configured to run `libvirt` hypervisor drivers.
> Checks every hypervisor driver it knows about, or only a specific virtualization technology.
> More information: <https://libvirt.org/manpages/virt-host-validate.html>.

- Validate the host for all hypervisor drivers:

`virt-host-validate`

- Validate the host for a specific hypervisor:

`virt-host-validate {{qemu}}`

- Only display the checks that do not pass:

`virt-host-validate {{--quiet}}`