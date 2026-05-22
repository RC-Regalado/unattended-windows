# Libvirt + Windows + Guacamole Ansible Lab

This project provisions:
- A libvirt NAT network with outbound internet access.
- Two Windows VMs on that network.
- Apache Guacamole (containerized) on `winvm1`.

## Project tree

- `playbooks/site.yml`: End-to-end orchestration.
- `inventories/lab/hosts.yml`: Hypervisor + Windows inventory.
- `inventories/lab/group_vars/all.yml`: Network, VM, and Guacamole variables.
- `roles/libvirt_nat`: Creates and enables libvirt NAT network.
- `roles/windows_unattend`: Builds per-VM unattended install ISO.
- `roles/windows_vm`: Creates qcow2 disks and libvirt domains for Windows VMs.
- `roles/guacamole_windows`: Installs Docker Desktop and runs Guacamole stack on `winvm1`.

## Prerequisites

1. Ansible on the hypervisor host.
2. KVM/libvirt installed and running.
3. Windows ISO and VirtIO ISO paths updated in `inventories/lab/group_vars/all.yml`.
4. `xorriso`, `genisoimage`, or `mkisofs` installed (for unattended ISO build).
5. WinRM reachable on VM1 after install (configured through unattended setup).
6. Nested virtualization support if running Docker Desktop inside Windows VM.

## Install collections

```bash
ansible-galaxy collection install -r requirements.yml
```

## Run

```bash
mkdir -p .ansible/tmp
ANSIBLE_LOCAL_TEMP=.ansible/tmp ANSIBLE_REMOTE_TEMP=.ansible/tmp \
ansible-playbook -i inventories/lab/hosts.yml playbooks/site.yml
```

## Notes

- Change default passwords in `inventories/lab/group_vars/all.yml` before real use.
- If Windows image metadata name differs from `Windows 11 Pro`, adjust it in `roles/windows_unattend/templates/Autounattend.xml.j2`.
- Guacamole will be available on `http://winvm1_ip:8080/guacamole`.
