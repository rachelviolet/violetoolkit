# Installing Debian in a Home Lab

**Date:** November 3, 2026
**Time:** 21:06 (GMT -03:00)

## Project overview

I am building a home lab to demonstrate fundamental IT skills. I plan to document my progress, from basic SSH usage to a complete IAM system.

- Host computer: Ubuntu 26.04 LTS
- Guest computers: two Debian 13 Trixie VMs installed with netinstall

## First VM: unattended installation

I started with an unattended guest OS installation. It took a while, but it asked almost no questions. This was probably because unattended mode supplied user information automatically.

I used the GUI install: about 7 GB.

## Second VM: manual installation and network setup

For the second VM, I disabled the network adapter and handled the DHCP network autoconfiguration issue without re-enabling it by configuring the network manually. I used online guides to determine what to enter for "IP address." With an Internal Network adapter in VirtualBox, you can assign an arbitrary IP address.

The installation was quick.

### Network configuration

| Setting | Value |
|---|---|
| IP | 10.0.0.12 |
| Subnet mask | 255.255.255.0 |
| Gateway | blank |
| Domain | test |

### Partition configuration

| Mount point | Size |
|---|---:|
| `/boot` | 510.7 MB |
| `swap` | 2.0 GB |
| `/` root | 10.0 GB |
| `/var` | 3.6 GB |

I gave `/var` its own partition as a safeguard against log-disk exhaustion attacks.

## Sudo access

- **First VM:** I manually edited the **/etc/sudoers** file
- **Second VM:** I used **usermod -aG sudo debian2** instead of updating the sudoers file manually.

## PATH and administrative commands

Some commands don't appear to be available as they are on home distros. Commands like `poweroff` and `usermod`.

This was my first time editing `~/.bashrc` in the home folder to add:

```bash
**export PATH=$PATH:/usr/sbin:/sbin**
```

Then:

```bash
**source ~/.bashrc**
```

## Connecting the VMs

In VM 2, I assigned an address to the internal adapter:

```bash
sudo ip addr add 10.0.0.102/24 dev enp0s8
```

And enabled the Internal Network Adapter:

```bash
sudo ip link set dev enp0s8 up
```

Then, I tested connectivity from VM 1:

```bash
ping 10.0.0.102
```

It worked! Even after VM 2 was down.

...That is how I found out I had forgotten to add the Internal Network adapter to VM 2.

## Fixing ping issues

I switched both VMs to a Host-Only network adapter.

In VM 2, I edited `/etc/network/interfaces` and added:

```text
auto (adapter name)
iface (adapter name) inet static
    address 192.158.56.102
    netmask 255.255.255.0
```

Then, I restarted networking:

```bash
sudo systemctl restart networking
```

After these commands, everything ran as intended.
