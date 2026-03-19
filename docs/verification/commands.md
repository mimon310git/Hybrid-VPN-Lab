# Verification Commands

Run and save the following outputs as part of the final lab evidence.

## All VMs

```bash
hostname
ip a
ip route
```

## VM1 and VM3

```bash
sudo wg
ping 10.10.10.2
ping 10.10.10.1
```

## VM1 and VM2

```bash
sudo ipsec statusall
ping -I 10.20.20.1 10.20.20.2
ping -I 10.20.20.2 10.20.20.1
```
