# V-Server Setup

This page documents how I configured and secured my first virtual
private server (VPS) as part of the Developer Akademie DevSecOps course.

The setup includes SSH hardening, Nginx installation and configuration,
and basic Git configuration.

## Table of Contents

- [SSH Key Setup](#ssh-key-setup)
  - [Generate an SSH Key](#generate-an-ssh-key)
  - [Copy the SSH Key to the Server](#copy-the-ssh-key-to-the-server)
  - [Verify SSH Key Authentication](#verify-ssh-key-authentication)
  - [Disable Password Authentication](#disable-password-authentication)
  - [Verify the SSH Configuration](#verify-the-ssh-configuration)
- [Nginx Installation and Configuration](#nginx-installation-and-configuration)
  - [Install Nginx](#install-nginx)
  - [Verify the Installation](#verify-the-installation)
  - [Create a Custom HTML Page](#create-a-custom-html-page)
  - [Configure Nginx](#configure-nginx)
  - [Enable the Site Configuration](#enable-the-site-configuration)
  - [Verify the Nginx Configuration](#verify-the-nginx-configuration)
- [Git Configuration](#git-configuration)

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

Replace `user` and `<server-ip>` with your server username
and IP address.

### Verify SSH Key Authentication

Before disabling password authentication, verify that you can
successfully connect to the server using your SSH key:

```bash
ssh -i ~/.ssh/id_ed25519 \
    -o PreferredAuthentications=publickey \
    user@<server-ip>
```

Your public SSH key should now be stored in the
`~/.ssh/authorized_keys` file on the remote server.

Verify its contents:

```bash
cat ~/.ssh/authorized_keys
```

:::tip
Never share your private SSH key. Only the public key
should be copied to remote servers.
:::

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

Check the effective SSH server configuration:

```bash
sudo sshd -T | grep -E 'passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication'
```

Expected output:

```text
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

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

The connection should be rejected with an error similar to:

```text
Permission denied (publickey).
```

Password authentication is now disabled, and SSH access
is secured using public key authentication.

## Nginx Installation and Configuration

Nginx is a high-performance web server that can also be used
as a reverse proxy, load balancer, and HTTP cache.

### Install Nginx

Update the package index:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Enable Nginx to start automatically on system boot
and start the service:

```bash
sudo systemctl enable --now nginx
```

### Verify the Installation

Check whether the Nginx service is running:

```bash
sudo systemctl status nginx
```

Test the web server locally:

```bash
curl http://localhost
```

Alternatively, open the following URL in your browser:

```text
http://<server-ip>
```

The default Nginx welcome page should be displayed.

### Create a Custom HTML Page

Create a dedicated directory for the alternative website:

```bash
sudo mkdir -p /var/www/alternatives
```

Create and edit a custom HTML file:

```bash
sudo nano /var/www/alternatives/alternate-index.html
```

Add the following HTML content:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Welcome to Nginx!</title>

    <style>
        html {
            color-scheme: light dark;
        }

        body {
            max-width: 35em;
            margin: 0 auto;
            padding: 1rem;
            font-family: Tahoma, Verdana, Arial, sans-serif;
        }
    </style>
</head>
<body>
    <h1>Welcome to Nginx!</h1>

    <p>
        The Nginx web server is successfully installed
        and configured.
    </p>

    <p>
        This alternative website is running on port 8081.
    </p>

    <p>
        For documentation and support, visit
        <a href="https://nginx.org/">nginx.org</a>.
    </p>

    <p>
        <em>Thank you for using Nginx.</em>
    </p>
</body>
</html>
```

Save and close the file.

### Configure Nginx

Create a new Nginx server block configuration:

```bash
sudo nano /etc/nginx/sites-available/alternatives
```

Add the following configuration:

```nginx
server {
    listen 8081;
    listen [::]:8081;

    root /var/www/alternatives;

    index alternate-index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Configuration overview:

- `listen 8081`: Listens for incoming IPv4 connections on port 8081.
- `listen [::]:8081`: Listens for incoming IPv6 connections on port 8081.
- `root`: Defines the document root of the website.
- `index`: Specifies the default HTML file.
- `location /`: Defines how incoming requests are handled.
- `try_files`: Returns a 404 error if the requested resource does not exist.

### Enable the Site Configuration

Create a symbolic link from `sites-available` to `sites-enabled`:

```bash
sudo ln -s /etc/nginx/sites-available/alternatives \
    /etc/nginx/sites-enabled/alternatives
```

This enables the new website configuration.

### Verify the Nginx Configuration

Validate the Nginx configuration:

```bash
sudo nginx -t
```

Expected output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

If the configuration is valid, reload Nginx:

```bash
sudo systemctl reload nginx
```

Verify that Nginx is listening on port 8081:

```bash
sudo ss -tlnp | grep :8081
```

Test the website locally:

```bash
curl http://localhost:8081
```

Access the alternative website from your browser:

```text
http://<server-ip>:8081
```

:::note
If the website is not accessible externally, check your
server firewall and cloud provider firewall settings.

If UFW is enabled and external access is required,
allow incoming TCP connections on port 8081:

```bash
sudo ufw allow 8081/tcp
```

## Git Configuration

Git is a distributed version control system used to track
source code changes and collaborate with other developers.

### Install Git

Install Git if it is not already available:

Verify the installation:

```bash
git --version
```

```bash
sudo apt install git -y
```

### Configure Git Identity

Set your global Git username and email address:

```bash
git config --global user.name "Mona Lisa"
git config --global user.email "user@domain.com"
```

These values are used to identify the author of Git commits.

### Configure the Default Branch

Set `main` as the default branch name for new repositories:

```bash
git config --global init.defaultBranch main
```

### Verify the Git Configuration

Display the global Git configuration:

```bash
git config --global --list
```

The global Git configuration is typically stored in:

```text
~/.gitconfig
```