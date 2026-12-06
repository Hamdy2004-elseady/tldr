# virt-pki-validate

> Validate that the `libvirt` PKI files are configured correctly.
> Reports any missing certificate or key files on the host.
> More information: <https://libvirt.org/manpages/virt-pki-validate.html>.

- Validate the trusted CA, server and client configuration:

`sudo virt-pki-validate`

- Validate only the trusted CA configuration:

`sudo virt-pki-validate {{trust}}`

- Validate only the server configuration:

`sudo virt-pki-validate {{server}}`

- Validate only the client configuration:

`sudo virt-pki-validate {{client}}`