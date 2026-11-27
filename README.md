# GLAuth for TOS 7

The LDAP directory is available on the NAS at `ldap://127.0.0.1:19561`. Its initial base DN is `dc=glauth,dc=internal`, and its initial bind DN is `cn=directory,ou=service,dc=glauth,dc=internal`. Read the unique initial password from `initial-password` in `DockerAppData/glauth` on the selected volume.

The same directory contains `config.cfg`. Stop the app before changing users, groups or search capabilities, then restart it. The startup container preserves an existing configuration. After you migrate the initial account password, you can remove the initial password file. Keep the data directory accessible only to its owner and NAS administrators. Use TLS transport for clients outside the host.

[GLAuth configuration guide](https://glauth.github.io/docs/file.html) · [Privacy policy](PRIVACY.md)
