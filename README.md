# ansible-homelab

Ansible configuration for my self-hosted homelab running on Proxmox VE.
It configures Ubuntu VMs from a Mac control node over SSH.

## What it does

- `ping.yml` - checks connectivity to the hosts
- `site.yml` - base configuration: apt update, base packages, timezone, qemu-guest-agent

## Structure

```
ansible.cfg            # main Ansible settings
inventory.ini.example  # inventory template (copy to inventory.ini)
ping.yml               # connectivity check
site.yml               # base configuration playbook
```

## Usage

```
cp inventory.ini.example inventory.ini
# edit inventory.ini with your hosts and connection settings

ansible-playbook ping.yml
ansible-playbook site.yml --ask-become-pass
```

The real `inventory.ini` is gitignored because it contains private host addresses.

## Part of

A larger homelab project: Proxmox -> Ansible -> K3s -> GitOps -> monitoring.
