# Capsules

Masquerade uses the capsule protocol, as defined in [RFC 9484](https://www.rfc-editor.org/rfc/rfc9484.html#name-capsules).
Capsules can be created using the Capsule struct.

```rust
    let mut buffer = [0; 128];

    {
        let mut addr_assign = OctetsMut::with_slice(&mut buffer);

        assert!(addr_assign.put_varint(ADDRESS_ASSIGN_ID).is_ok()); // Type
        assert!(addr_assign.put_varint(9).is_ok());// Length
        assert!(addr_assign.put_varint(0).is_ok()); // Request ID
        assert!(addr_assign.put_u8(4).is_ok()); // IP Version 4
        assert!(addr_assign.put_u32(Ipv4Addr::new(192, 168, 0, 45).into()).is_ok()); // IP 192.168.0.45
        assert!(addr_assign.put_u8(24).is_ok()); // ip prefix
    }
    let cap = Capsule::new(&buffer)
        .map_err(|e| error!("Could not parse capsule! {:?}", e));
    let ass_addr = AssignedAddress {
        request_id: 0,
        ip_version: 4,
        ip_address: IpLength::V4(Ipv4Addr::new(192, 168, 0, 45).into()),
        ip_prefix_len: 24
    };
    let addr_assign_real = AddressAssign {
        length: 9,
        assigned_address: vec![ass_addr]
    };

    assert_eq!(cap.as_ref().unwrap().as_address_assign().unwrap(), &addr_assign_real, 
        "Testing Addr Assign Parsing. Parsed={:?} | Original={:?}", 
        cap.as_ref().unwrap().as_address_assign().unwrap(),
        &addr_assign_real
    );
```

There are also shorthand constructors:
```rust
    AddressAssign::create_sendable(Ipv4Addr::new(192, 168, 0, 45), Some(addr_prefix), Some(request_id);
```

The capsules are used for assigning IP addresses to clients. 
*Note:* The ROUTE_ADVERTISEMENT capsule is not used by client or server, but implemented as a possible capsule type.

## CLIENT_HELLO

In addition to the capsules defined in [RFC 9484](https://www.rfc-editor.org/rfc/rfc9484.html#name-capsules), we also define a new capsule type, the CLIENT_HELLO capsule.
Its main use is for clients to identify themselves to the server. That way, client and server can persist connection information (currently only the reserved client IP).
```
CLIENT_HELLO Capsule {
  Type (i) = 0x04,
  Length (i),
  id_length (u8),
  id ([u8]),
}
```

The basic way to use this capsule is shown here:
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_hello_dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_hello_light.svg">
  <img alt="IP Registration flow" src="https://github.com/ErikBcd/masquerade/blob/stable/doc/wiki/client_hello_dark.svg">
</picture>

