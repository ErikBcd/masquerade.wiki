# Running

The server can be run using the default configuration, just rename the `default_server_config.toml` inside the config directory of the repo to `server_config.toml`. 
The only thing that has to be changed is the `local_uplink_device_name`, which should be the name of your default outgoing IP interface.
All parameters of the server can also be given as command line arguments and take precedence over the config file. 
The default config file also provides you with descriptions for all configuration parameters.

You can build and run the server like this:

```
$ cargo build --release && sudo ./target/release/server --local_uplink_device_name eth0
```

# Server Architecture

The server is started by creating a ServerConfig, binding the UDP socket and then running the server:

```rust
    let conf = match read_config() {
        Ok(v) => v,
        Err(e) => {
            panic!("Error when reading config: {e}");
        }
    };

    println!("Starting server with config: \n{}", conf);
    let mut server = Server::default();
    server.bind(conf.server_address.as_ref().unwrap()).await?;
    server.run(conf).await
```

It will then read in the file containing known clients, reserve their IP addresses and set up QUIC. Afterwards, it will wait for new QUIC events coming in at the UDP socket.

When a new client connects, the server will create a new mpsc channel for sending QUIC messages, and start a new client handler thread that listens to messages on that channel receiver. The sender side will be stored in a map together with the connection ID.

When a regular QUIC message is received, the server will look up the connection ID for that message in the client map and send the message to the client using its mpsc channel.

## Clients

Each client consists of one `client_handler` thread for QUIC handling and two threads for the IP handling in `connect_ip_handler`.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/server_full_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/server_full_light.svg">
  <img alt="Server Overview" src="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/server_full_dark.svg">
</picture>

The IP handler will be started as soon as the QUIC side has established the CONNECT-IP session. 
Once the session is active, the QUIC handler will also send all HTTP/3 datagram and data frames towards the IP handler write task. This task sends IP messages from datagrams to the TUN device or handles capsules inside of data frames.

The IP handler read task waits for messages from the TUN device, encapsulates them inside of a HTTP/3 datagram and sends them to the QUIC handler.

## Address Handling

Since all clients need IP addresses on the servers subnet, the server has to have some functionality for retrieving IPs. Additionally, addresses can reserved for registered clients.

For that, the server has an additional thread that manages IP requests.
Clients can send IP requests as `IpRegisterRequest` structs to the `client_register_handler` using a mpsc channel. The thread will then try to free that address, and potentially register the address as static & update the client configuration file on disk.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/ip_registration_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/ip_registration_light.svg">
  <img alt="IP Registration flow" src="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/ip_registration_dark.svg">
</picture>

Clients can ask for static addresses by using the CLIENT_HELLO capsule, documented in [the capsule page](https://github.com/ErikBcd/masquerade/wiki/Capsule-Handling).
