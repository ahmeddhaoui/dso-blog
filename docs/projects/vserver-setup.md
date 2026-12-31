# V-Server Setup

This page documents how I configured and secured my first virtual
private server (VPS) as part of the Developer Akademie DevSecOps course.

## Table of Contents

- [SSH Key Setup](#ssh-key-setup)
  - [Generate an SSH Key](#generate-an-ssh-key)
  - [Copy the SSH Key to the Server](#copy-the-ssh-key-to-the-server)
  - [Verify SSH Key Authentication](#verify-ssh-key-authentication)
  - [Disable Password Authentication](#disable-password-authentication)
  - [Verify the SSH Configuration](#verify-the-ssh-configuration)

## SSH Key Setup

SSH key authentication provides a secure alternative to
password-based authentication.

### Generate an SSH Key

Generate a new Ed25519 SSH key pair on your local machine:

```bash
ssh-keygen -t ed25519 -a 100 -C "your_email@example.com"
```

- `-t ed25519`: Specifies the key algorithm.
- `-a 100`: Increases the number of key derivation rounds.
- `-C`: Adds a comment to identify the key.

It is recommended to protect the private key with a strong passphrase.

### Copy the SSH Key to the Server

Copy your public SSH key to the remote server:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@<server-ip>
```

Replace `user` and `<server-ip>` with your server credentials.

### Verify SSH Key Authentication

Before disabling password authentication, verify that you can
successfully connect to the server using your SSH key:

```bash
ssh -i ~/.ssh/id_ed25519 user@<server-ip>
```
you should see your Public Key in the File `~/.ssh/authorized_key`

### Disable Password Authentication

Open the SSH server configuration file using the Nano editor:

```bash
sudo nano /etc/ssh/sshd_config
```

Find or add the following configuration options:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Save and close the file.

Validate the SSH configuration before restarting the service:

```bash
sudo sshd -t
```

If no errors are reported, restart the SSH service:

```bash
sudo systemctl restart ssh
```

:::warning
Keep your current SSH session open until you have verified that
you can establish a new connection using your SSH key.
This prevents you from accidentally locking yourself out.
:::

### Verify the SSH Configuration

Test SSH key authentication from your local machine:

```bash
ssh -i ~/.ssh/id_ed25519 user@<server-ip>
```

Next, attempt to connect using password authentication only:

```bash
ssh -o PubkeyAuthentication=no \
    -o PreferredAuthentications=password \
    user@<server-ip>
```

The connection should be rejected with the following error:

```text
Permission denied (publickey).
```

Password authentication is now disabled, and SSH access is
secured using public key authentication.