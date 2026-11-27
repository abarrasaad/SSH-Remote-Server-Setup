# SSH-Remote-Server-Setup

A step-by-step guide for setting up secure, key-based SSH access from a **Windows** client machine to an **Ubuntu 26.04.1 LTS** virtual machine.

## Environment

* **Server:** Ubuntu 26.04.1 LTS (VM)
* **Client:** Windows (PowerShell / Windows Terminal with OpenSSH Client)

## 1. Update the Server & Install OpenSSH

On your Ubuntu VM, start by updating the package index and upgrading existing packages:

```bash
sudo apt update && sudo apt upgrade -y
```

Next, install the OpenSSH server package:

```bash
sudo apt install openssh-server -y
```

Verify that the SSH service is active and enabled to start on boot:

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

## 2. Prepare the `.ssh` Directory on the Server

Before copying your public key over, make sure the `.ssh` directory exists in your Ubuntu user's home folder with the right permissions:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

## 3. Generate an SSH Key Pair on Windows

On your Windows machine, open **PowerShell** (from your user home directory, e.g., `C:\Users\<YourUsername>`) and generate a new SSH key pair:

```powershell
ssh-keygen
```

* Press **Enter** to accept the default file location (`.\.ssh\id_ed25519`).
* Enter a strong passphrase (or press **Enter** to leave it empty).

This creates two files inside your `.ssh` folder:

* `id_ed25519` — Your **private key** (keep this secret and never share it).
* `id_ed25519.pub` — Your **public key** (safe to copy to remote servers).

## 4. Copy the Public Key to the Ubuntu Server

From your Windows home directory in PowerShell, use `scp` to copy your public key to the Ubuntu VM's `authorized_keys` file:

```powershell
scp .\.ssh\id_ed25519.pub user@host:./.ssh/authorized_keys
```

> [!NOTE]
> Replace `user` with your Ubuntu username and `host` with your VM's IP address or hostname. You will be prompted for your Ubuntu account password one last time to complete the transfer.

> [!WARNING]
> Using `scp` directly to `authorized_keys` will **overwrite** the file if it already exists. This is ideal for a fresh server setup, but be cautious if other keys are already configured on the server.

*(Optional)* Back on the Ubuntu server, ensure the `authorized_keys` file has strict permissions:

```bash
chmod 600 ~/.ssh/authorized_keys
```

## 5. Test the Connection

From your Windows machine, connect to your Ubuntu VM using SSH:

```powershell
ssh user@host
```

If everything is configured properly, you will log in using your SSH key without being prompted for your Ubuntu account password.

## Future Improvements

- [ ] **Harden SSH Configuration:** Disable password authentication (`PasswordAuthentication no`) and root login (`PermitRootLogin no`) in `/etc/ssh/sshd_config` once key-based access is confirmed.
- [ ] **Configure UFW Firewall:** Enable Ubuntu's Uncomplicated Firewall (`ufw`), allow SSH traffic, and block unnecessary incoming ports.
- [ ] **Set Up Fail2Ban:** Install and configure `fail2ban` to automatically block IP addresses after repeated failed login attempts.
- [ ] **Create a Windows SSH Config Alias:** Configure `~/.ssh/config` on the Windows client to allow quick connections using a short alias (e.g., `ssh ubuntu-vm`).
- [ ] **Enable Windows SSH Agent:** Set up the OpenSSH Authentication Agent service on Windows to manage passphrase-protected keys seamlessly.
- [ ] **Automate Security Updates:** Enable `unattended-upgrades` on Ubuntu to keep the server patched automatically.
