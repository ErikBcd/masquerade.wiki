# CONNECT-IP Client
This page contains an overview over how the CONNECT-IP client works. Everything is documented in code (you can use the [Rust Docs](https://github.com/ErikBcd/masquerade/tree/stable/doc/rust_docs) as well), so this is somewhat more high level.

# Running

The client can be run using the default configuration, just rename the `default_client_config.toml` inside the config directory of the repo to `client_config.toml`. 
The only thing that has to be changed is the `server_address`.
All parameters of the client can also be given as command line arguments and take precedence over the config file.
The default config file also provides you with descriptions for all configuration parameters.

You can build and run the client like this:

```bash
cargo build --release && sudo ./target/release/connect_ip_client  --server_address 192.168.0.71:4433 
```

# Client Architecture

To run the client, create a `ClientConfig` and a `ConnectIPClient`, then use the `run()` function of the client:
```rust
    let newclient = ConnectIPClient;
    let conf = match read_config() {
        Ok(v) => v,
        Err(e) => {
            panic!("Error when reading config: {e}");
        }
    };

    println!("Starting connect-ip client with config: \n{}", conf);
    newclient.run(conf).await;
```

The client will then set up the QUIC connection, the TUN device (for reading & sending IP traffic) and the threads.
The configuration for the TUN device is located in `set_client_ip_and_route()`, the configuration for QUIC in `ConnectIPClient.create_quic_conn()`.

Threads are used to split up the IO operations, and communicate with each other using `tokio` multiple-producer single-consumer channels.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_thread_comm_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_thread_comm_light.svg">
  <img alt="Shows an illustrated sun in light mode and a moon with stars in dark mode." src="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_thread_comm_light.svg">
</picture>

The `quic_conn_handler` is one big thread that reads & writes from the UDP socket and handles the QUIC messages that arrived or are sent. In the future, this should also be split up into multiple threads, since having everything in one thread is a bad idea for IO operations.

Once the `quic_conn_handler` fully established the HTTP/3 connection, it will also set up the CONNECT-IP session by calling `handle_ip_connect_stream` as a thread. This function will try to upgrade the HTTP/3 session to CONNECT-IP, and then ask the server for an address by using a `ADDRESS_REQUEST` or `CLIENT_HELLO` capsule.
HTTP/3 messages that `handle_ip_connect_stream` sends are still handled by the `quic_conn_handler`, so several channels also connect these threads.
This is quite messy, and might be a target for refactoring in the future once the `quic_conn_handler` is rewritten.