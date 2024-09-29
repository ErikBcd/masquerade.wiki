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
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/server_full_light.svg">
</picture>

The IP handler will be started as soon as the QUIC side has established the CONNECT-IP session. 
Once the session is active, the QUIC handler will also send all HTTP/3 datagram and data frames towards the IP handler write task. This task sends IP messages from datagrams to the TUN device or handles capsules inside of data frames.

The IP handler read task waits for messages from the TUN device, encapsulates them inside of a HTTP/3 datagram and sends them to the QUIC handler.