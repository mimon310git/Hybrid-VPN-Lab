# Verification Results Template

## VM1

### `ip a`

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet 10.20.20.1/32 scope global lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host noprefixroute
valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:6f:59:38 brd ff:ff:ff:ff:ff:ff
inet 192.168.100.10/24 brd 192.168.100.255 scope global enp0s3
valid_lft forever preferred_lft forever
inet6 fe80::a00:27ff:fe6f:5938/64 scope link
valid_lft forever preferred_lft forever
3: enp0s9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:26:a5:43 brd ff:ff:ff:ff:ff:ff
inet 10.0.4.15/24 metric 100 brd 10.0.4.255 scope global dynamic enp0s9
valid_lft 74471sec preferred_lft 74471sec
inet6 fd17:625c:f037:4:a00:27ff:fe26:a543/64 scope global dynamic mngtmpaddr noprefixroute
valid_lft 86298sec preferred_lft 14298sec
inet6 fe80::a00:27ff:fe26:a543/64 scope link
valid_lft forever preferred_lft forever
4: wg0: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1420 qdisc noqueue state UNKNOWN group default qlen 1000
link/none
inet 10.10.10.1/24 scope global wg0
valid_lft forever preferred_lft forever

### `ip route`

default via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100
8.8.4.4 via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100
8.8.8.8 via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100
10.0.4.0/24 dev enp0s9 proto kernel scope link src 10.0.4.15 metric 100
10.0.4.2 dev enp0s9 proto dhcp scope link src 10.0.4.15 metric 100
10.10.10.0/24 dev wg0 proto kernel scope link src 10.10.10.1
192.168.100.0/24 dev enp0s3 proto kernel scope link src 192.168.100.10
192.168.200.0/24 via 192.168.100.20 dev enp0s3

### `sudo wg`

interface: wg0
public key: D/kxECZO0zCY/Gms42eOFNeHYIB6rIIr8QHcMISyhAU=
private key: (hidden)
listening port: 51820

peer: T5SGlOjh7JIIbRU4Vn66PR9O9RVvL0i6cyl/xy9vvw8=
endpoint: 192.168.200.30:51820
allowed ips: 10.10.10.2/32
latest handshake: 52 seconds ago
transfer: 13.68 KiB received, 28.05 KiB sent
persistent keepalive: every 25 seconds

### `sudo ipsec statusall`

Status of IKE charon daemon (strongSwan 5.9.13, Linux 6.8.0-106-generic, x86_64):
uptime: 2 hours, since Mar 19 13:27:20 2026
malloc: sbrk 1802240, mmap 0, used 993888, free 808352
worker threads: 11 of 16 idle, 5/0/0/0 working, job queue: 0/0/0/0, scheduled: 2
loaded plugins: charon aesni aes rc2 sha2 sha1 md5 mgf1 random nonce x509 revocation constraints pubkey pkcs1 pkcs7 pkcs12 pgp dnskey sshkey pem openssl pkcs8 fips-prf gmp agent xcbc hmac kdf gcm drbg attr kernel-netlink resolve socket-default connmark stroke updown eap-mschapv2 xauth-generic counters
Listening IP addresses:
192.168.100.10
10.0.4.15
fd17:625c:f037:4:a00:27ff:fe26:a543
10.10.10.1
Connections:
mytunnel: 192.168.100.10...192.168.100.20 IKEv2
mytunnel: local: [192.168.100.10] uses pre-shared key authentication
mytunnel: remote: [192.168.100.20] uses pre-shared key authentication
mytunnel: child: 10.20.20.1/32 === 10.20.20.2/32 TUNNEL
Security Associations (1 up, 0 connecting):
mytunnel[2]: ESTABLISHED 2 hours ago, 192.168.100.10[192.168.100.10]...192.168.100.20[192.168.100.20]
mytunnel[2]: IKEv2 SPIs: a9bb5d69e3c6ec79_i 241c936ed7be7b5a_r\*, pre-shared key reauthentication in 19 minutes
mytunnel[2]: IKE proposal: AES_CBC_128/HMAC_SHA2_256_128/PRF_HMAC_SHA2_256/ECP_256
mytunnel{4}: INSTALLED, TUNNEL, reqid 1, ESP SPIs: ce1cbedc_i ca2cba01_o
mytunnel{4}: AES_CBC_128/HMAC_SHA2_256_128, 672 bytes_i (8 pkts, 4s ago), 672 bytes_o (8 pkts, 4s ago), rekeying in 28 minutes
mytunnel{4}: 10.20.20.1/32 === 10.20.20.2/32

## VM2

### `ip a`

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet 10.20.20.2/32 scope global lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host noprefixroute
valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:44:29:f3 brd ff:ff:ff:ff:ff:ff
inet 192.168.100.20/24 brd 192.168.100.255 scope global enp0s3
valid_lft forever preferred_lft forever
inet6 fe80::a00:27ff:fe44:29f3/64 scope link
valid_lft forever preferred_lft forever
3: enp0s8: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:53:26:95 brd ff:ff:ff:ff:ff:ff
inet 192.168.200.20/24 brd 192.168.200.255 scope global enp0s8
valid_lft forever preferred_lft forever
inet6 fe80::a00:27ff:fe53:2695/64 scope link
valid_lft forever preferred_lft forever
4: enp0s9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:7b:b0:aa brd ff:ff:ff:ff:ff:ff
inet 10.0.4.15/24 metric 100 brd 10.0.4.255 scope global dynamic enp0s9
valid_lft 68179sec preferred_lft 68179sec
inet6 fd17:625c:f037:4:a00:27ff:fe7b:b0aa/64 scope global dynamic mngtmpaddr noprefixroute
valid_lft 85961sec preferred_lft 13961sec
inet6 fe80::a00:27ff:fe7b:b0aa/64 scope link
valid_lft forever preferred_lft forever

### `sudo ipsec statusall`

Status of IKE charon daemon (strongSwan 5.9.13, Linux 6.8.0-106-generic, x86_64):
uptime: 2 hours, since Mar 19 13:27:24 2026
malloc: sbrk 1880064, mmap 0, used 1000208, free 879856
worker threads: 11 of 16 idle, 5/0/0/0 working, job queue: 0/0/0/0, scheduled: 2
loaded plugins: charon aesni aes rc2 sha2 sha1 md5 mgf1 random nonce x509 revocation constraints pubkey pkcs1 pkcs7 pkcs12 pgp dnskey sshkey pem openssl pkcs8 fips-prf gmp agent xcbc hmac kdf gcm drbg attr kernel-netlink resolve socket-default connmark stroke updown eap-mschapv2 xauth-generic counters
Listening IP addresses:
192.168.100.20
192.168.200.20
10.0.4.15
fd17:625c:f037:4:a00:27ff:fe7b:b0aa
Connections:
mytunnel: 192.168.100.20...192.168.100.10 IKEv2
mytunnel: local: [192.168.100.20] uses pre-shared key authentication
mytunnel: remote: [192.168.100.10] uses pre-shared key authentication
mytunnel: child: 10.20.20.2/32 === 10.20.20.1/32 TUNNEL
Security Associations (1 up, 0 connecting):
mytunnel[1]: ESTABLISHED 2 hours ago, 192.168.100.20[192.168.100.20]...192.168.100.10[192.168.100.10]
mytunnel[1]: IKEv2 SPIs: a9bb5d69e3c6ec79_i\* 241c936ed7be7b5a_r, pre-shared key reauthentication in 20 minutes
mytunnel[1]: IKE proposal: AES_CBC_128/HMAC_SHA2_256_128/PRF_HMAC_SHA2_256/ECP_256
mytunnel{4}: INSTALLED, TUNNEL, reqid 1, ESP SPIs: ca2cba01_i ce1cbedc_o
mytunnel{4}: AES_CBC_128/HMAC_SHA2_256_128, 1512 bytes_i (18 pkts, 5s ago), 1512 bytes_o (18 pkts, 5s ago), rekeying in 22 minutes
mytunnel{4}: 10.20.20.2/32 === 10.20.20.1/32

## VM3

### `ip a`

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
inet 127.0.0.1/8 scope host lo
valid_lft forever preferred_lft forever
inet6 ::1/128 scope host noprefixroute
valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:c8:3d:4e brd ff:ff:ff:ff:ff:ff
inet 192.168.200.30/24 brd 192.168.200.255 scope global enp0s3
valid_lft forever preferred_lft forever
inet6 fe80::a00:27ff:fec8:3d4e/64 scope link
valid_lft forever preferred_lft forever
3: enp0s9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
link/ether 08:00:27:77:5c:3d brd ff:ff:ff:ff:ff:ff
inet 10.0.4.15/24 metric 100 brd 10.0.4.255 scope global dynamic enp0s9
valid_lft 77399sec preferred_lft 77399sec
inet6 fd17:625c:f037:4:a00:27ff:fe77:5c3d/64 scope global dynamic mngtmpaddr noprefixroute
valid_lft 86332sec preferred_lft 14332sec
inet6 fe80::a00:27ff:fe77:5c3d/64 scope link
valid_lft forever preferred_lft forever
4: wg0: <POINTOPOINT,NOARP,UP,LOWER_UP> mtu 1420 qdisc noqueue state UNKNOWN group default qlen 1000
link/none
inet 10.10.10.2/24 scope global wg0
valid_lft forever preferred_lft forever

### `ip route`

default via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100
8.8.4.4 via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100
8.8.8.8 via 10.0.4.2 dev enp0s9 proto dhcp src 10.0.4.15 metric 100
10.0.4.0/24 dev enp0s9 proto kernel scope link src 10.0.4.15 metric 100
10.0.4.2 dev enp0s9 proto dhcp scope link src 10.0.4.15 metric 100
10.10.10.0/24 dev wg0 proto kernel scope link src 10.10.10.2
192.168.100.0/24 via 192.168.200.20 dev enp0s3
192.168.200.0/24 dev enp0s3 proto kernel scope link src 192.168.200.30

### `sudo wg`

wg0
public key: T5SGlOjh7JIIbRU4Vn66PR9O9RVvL0i6cyl/xy9vvw8=
private key: (hidden)
listening port: 51820

peer: D/kxECZO0zCY/Gms42eOFNeHYIB6rIIr8QHcMISyhAU=
endpoint: 192.168.100.10:51820
allowed ips: 10.10.10.1/32
latest handshake: 19 seconds ago
transfer: 9.00 KiB received, 33.36 KiB sent
persistent keepalive: every 25 seconds

## Ping Evidence

### WireGuard

VM1:
ping 10.10.10.2
PING 10.10.10.2 (10.10.10.2) 56(84) bytes of data.
64 bytes from 10.10.10.2: icmp_seq=1 ttl=64 time=3.89 ms
64 bytes from 10.10.10.2: icmp_seq=2 ttl=64 time=3.03 ms
64 bytes from 10.10.10.2: icmp_seq=3 ttl=64 time=3.31 ms
64 bytes from 10.10.10.2: icmp_seq=4 ttl=64 time=2.84 ms
64 bytes from 10.10.10.2: icmp_seq=5 ttl=64 time=3.30 ms
64 bytes from 10.10.10.2: icmp_seq=6 ttl=64 time=3.37 ms
^C
--- 10.10.10.2 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5006ms
rtt min/avg/max/mdev = 2.840/3.290/3.888/0.325 ms

VM3:

ping 10.10.10.1
PING 10.10.10.1 (10.10.10.1) 56(84) bytes of data.
64 bytes from 10.10.10.1: icmp_seq=1 ttl=64 time=3.02 ms
64 bytes from 10.10.10.1: icmp_seq=2 ttl=64 time=3.39 ms
64 bytes from 10.10.10.1: icmp_seq=3 ttl=64 time=3.17 ms
64 bytes from 10.10.10.1: icmp_seq=4 ttl=64 time=2.97 ms
64 bytes from 10.10.10.1: icmp_seq=5 ttl=64 time=3.18 ms
64 bytes from 10.10.10.1: icmp_seq=6 ttl=64 time=3.31 ms
^C
--- 10.10.10.1 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5006ms
rtt min/avg/max/mdev = 2.969/3.171/3.394/0.148 ms

### IPsec

VM1:

ping -I 10.20.20.1 10.20.20.2
PING 10.20.20.2 (10.20.20.2) from 10.20.20.1 : 56(84) bytes of data.
64 bytes from 10.20.20.2: icmp_seq=1 ttl=64 time=3.01 ms
64 bytes from 10.20.20.2: icmp_seq=2 ttl=64 time=1.49 ms
64 bytes from 10.20.20.2: icmp_seq=3 ttl=64 time=1.67 ms
64 bytes from 10.20.20.2: icmp_seq=4 ttl=64 time=1.90 ms
64 bytes from 10.20.20.2: icmp_seq=5 ttl=64 time=1.50 ms
64 bytes from 10.20.20.2: icmp_seq=6 ttl=64 time=1.90 ms
^C
--- 10.20.20.2 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5008ms
rtt min/avg/max/mdev = 1.486/1.910/3.008/0.518 ms

VM2:

ping -I 10.20.20.2 10.20.20.1
PING 10.20.20.1 (10.20.20.1) from 10.20.20.2 : 56(84) bytes of data.
64 bytes from 10.20.20.1: icmp_seq=1 ttl=64 time=2.23 ms
64 bytes from 10.20.20.1: icmp_seq=2 ttl=64 time=1.53 ms
64 bytes from 10.20.20.1: icmp_seq=3 ttl=64 time=1.90 ms
64 bytes from 10.20.20.1: icmp_seq=4 ttl=64 time=1.91 ms
64 bytes from 10.20.20.1: icmp_seq=5 ttl=64 time=1.35 ms
64 bytes from 10.20.20.1: icmp_seq=6 ttl=64 time=1.51 ms
^C
--- 10.20.20.1 ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5007ms
rtt min/avg/max/mdev = 1.353/1.737/2.233/0.301 ms
