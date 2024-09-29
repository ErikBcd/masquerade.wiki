# Dependencies

 * Rust 1.80.1
 * `ip` utility ([man page](https://linux.die.net/man/8/ip))
 * TUN kernel module needs to be active ([Kernel documentation page](https://docs.kernel.org/networking/tuntap.html))
Client and server need root access for creating the TUN devices, so start with sudo.
Individual running instructions are in the [client](https://github.com/ErikBcd/masquerade/wiki/CONNECT%E2%80%90IP-Client) and [server](https://github.com/ErikBcd/masquerade/wiki/Server) wiki pages.

For the server you can also find a docker image [here](https://github.com/ErikBcd/masquerade-server-docker).