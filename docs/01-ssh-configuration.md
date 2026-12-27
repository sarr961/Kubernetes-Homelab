# SSH Configuration

## Objective
Configure secure SSH communication between two Ubuntu Server
machines in a K3s Kubernetes homelab.

## Infrastructure

| Node   | Role            | Operating System |
|--------|-----------------|------------------|
| alpha  | Control Plane   | Ubuntu Server    |
| charly | Worker          | Ubuntu Server    |

## 1. Hostname Resolution

Configured `/etc/hosts` on both machines to allow
communication using hostnames/alias instead of IP addresses.

Example:

```text
<ALPHA_IP> alpha
<CHARLY_IP> charly
```

## 2. SSH Server Installation

Installed OpenSSH Server on both machines:

```bash
sudo apt install openssh-server -y
sudo systemctl enable --now ssh
```

## 3. SSH Key Authentication

Generated an SSH key on alpha:

```bash
ssh-keygen -t ed25519
```

Copied the public key to charly:

```bash
ssh-copy-id USERNAME@charly
```

## 4. SSH Client Configuration

Configured `~/.ssh/config` on charly:

```sshconfig
Host alpha
    HostName alpha
    User alpha24
```

## 5. Verification

From alpha:

```bash
ssh charly
```

From charly:

```bash
ssh alpha
```

Both connections were tested successfully.

## 6. Troubleshooting

- Fixed hostname resolution errors by correcting `/etc/hosts`.
- Fixed SSH permission errors caused by incorrect usernames.
- Configured SSH aliases to simplify remote administration.

## Result

Successfully established SSH communication between
the K3s control-plane and worker nodes.