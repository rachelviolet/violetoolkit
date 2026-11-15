# SSH connection and file permissions

**Date:** November 6, 2026
**Time:** 10:48 (GMT -03:00)

## Preparation

I installed `openssh-server` and `openssh-client`, but the client was already installed.

Both virtual machines are disconnected from the internet and use a host-only network. Installing the SSH server package on VM 2, which has no GUI, worked successfully from the ISO.

For VM 1, which has GNOME, I had to run `apt-cdrom add` for it to recognize the ISO.

Then I started and enabled SSH:

```bash
sudo systemctl start ssh
sudo systemctl enable ssh
sudo systemctl status ssh
```

I was able to connect to the server (VM 2) by running the following command on the client (VM 1):

```bash
ssh debian2@192.168.56.102
```

## Security measures

### Changed port 22 to 143

```bash
sudo nano /etc/ssh/sshd_config
```

I edited the line that said `#Port 22` to `Port 143`. Then, I restarted the network on VM 2.

```
sudo systemctl restart networking ssh
```

And on VM 1, I ran:

```bash
ssh debian2@192.168.56.102 -p 143
```

## Disabled root login

In `/etc/ssh/sshd_config`, I set `PermitRootLogin` to `no`

## Switched to key-based authentication

I ran these commands on VM1:

```bash
ssh-keygen -t rsa -b 4096 -C "vboxuser"
ssh-copy-id debian2@192.168.56.102 -p 143
```

And I changed these configuration lines in VM2's ssh configuration:

```text
PubkeyAuthentication yes
PasswordAuthentication no
```

## File operations

Once connected over SSH, I could modify files normally. I wanted to create a user on VM 1 that could modify only certain files. only modify certain files. So I ran the following commands on VM 1:

```bash
sudo useradd -M -p $(openssl passwd hello) vboxuser
sudo nano .ssh/authorized_keys
```

In authorized_keys, I commented out the existing key.

I temporarily re-enabled password authentication in `/etc/ssh/sshd_config` so I could copy the key to `vboxuser@192.168.56.102` on VM 2:

```bash
sudo nano /etc/ssh/sshd_config
```

```text
PasswordAuthentication yes
```

After realizing I could not create the SSH key without a home directory, I ran:

```bash
sudo mkdir /home/vboxuser
sudo usermod -m -d /home/vboxuser vboxuser
sudo usermod -s /bin/bash vboxuser
sudo usermod -G sudo vboxuser
```

> Note: I know usermod accepts multiple parameters. I kept forgetting details such as setting Bash and adding vboxuser to the sudoers group.

As `vboxuser`:

```bash
sudo chown vboxuser /home/vboxuser
```

After the user `vboxuser` was created, I made sure it could access `debian2`'s home folder, read and write the `file-read.txt` file but not the `secrets` file.

```bash```
sudo chmod 755 /home/debian2
sudo chmod 755 file-read.txt
sudo chmod 700 secrets
sudo usermod -rG sudo vboxuser
```

I also practiced disconnecting a user's SSH sessions:

```bash
sudo pkill -u vboxuser
```

And everything worked as intended.
