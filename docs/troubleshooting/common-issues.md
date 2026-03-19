# Common Issues

## IPsec is `ESTABLISHED` but ping does not work

In a policy-based setup, the `/32` selectors are not automatically assigned to an interface. Add the test IPs to `lo` on both peers before testing traffic.

## `0 bytes_i, 0 bytes_o` in `ipsec statusall`

The tunnel exists, but no matching traffic has crossed the policy yet. Generate traffic with the correct source and destination addresses.

## `ping: bind: Cannot assign requested address`

The source IP used with `ping -I` does not exist on that VM. Use the matching local loopback IP for the peer you are testing from.

## Ping still fails after adding loopback IPs

Disable reverse path filtering during the test:

```bash
sudo sysctl -w net.ipv4.conf.all.rp_filter=0
sudo sysctl -w net.ipv4.conf.default.rp_filter=0
```

## WireGuard handshake does not appear

Check private/public keys, endpoint IP and port, firewall rules, and `AllowedIPs`.

## Cross-subnet routing does not work

Check static routes on VM1 and VM3 and verify that IPv4 forwarding is enabled on VM2.
