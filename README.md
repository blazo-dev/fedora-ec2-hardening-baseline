# Fedora EC2-Grade Hardening Baseline

A hardened Fedora workstation built as a local replica of a production-grade EC2 environment. The goal is not just a secure desktop, it's a controlled lab for mastering the security primitives that Amazon Linux 2023 (AL2023) enforces by default in AWS production environments.

## Why Fedora → AWS

Amazon Linux 2023 and Fedora share the same security DNA: both are RPM-based, both ship with SELinux in `Enforcing` mode, and both use `dnf` as their package manager. Every control implemented here, SELinux policy management, `auditd` rules, `firewalld` zones, rootless containers, maps directly to hardening an EC2 instance against the CIS Benchmark Level 2 baseline.

This is deliberate practice: operating exclusively in an enforcing security environment before touching AWS infrastructure.

## 🛡️ Security Pillars

Multi-layered defense strategy across kernel, network, and container layers:

* **Mandatory Access Control (MAC):** SELinux in `Enforcing` mode. Every process, including containers, runs in an isolated security context. On AWS, this is the foundation for EC2 instance hardening and ECS task isolation.
* **Zero-Trust Networking:** Default `firewalld` zone set to `drop`, making the host invisible to unsolicited traffic. AWS equivalent: Security Groups with deny-all ingress as baseline.
* **Persistent Auditing:** `auditd` with persistent rules targeting sensitive system files. AWS equivalent: CloudTrail + Amazon Linux's built-in audit daemon on EC2.
* **Rootless Runtime:** Podman for containerized workloads, no root privileges required. AWS equivalent: ECS tasks running with least-privilege IAM roles and read-only root filesystems.

## 📁 Repository Structure

* `hardening.yml`: Ansible Playbook with all IaC definitions. Idempotent: safe to re-run.
* `ADR-001-Workstation-Hardening.pdf`: Architecture Decision Record with technical context and validation proof.
* `README.md`: This file.

## 🚀 Getting Started

### Prerequisites

* Fedora Workstation 38+
* Ansible: `sudo dnf install ansible`

### Deployment

```bash
git clone https://github.com/blazo-dev/fedora-ec2-hardening-baseline.git
cd fedora-ec2-hardening-baseline
ansible-playbook hardening.yml --ask-become-pass
```

Expected result: `failed=0, unreachable=0`. The two `changed` tasks on first run are the `auditd` rule file and the `augenrules --load` reload, both idempotent on subsequent runs.

## 🧪 Validation

### Quick Checks

```bash
# SELinux enforcing
getenforce

# Firewall default zone
sudo firewall-cmd --get-default-zone

# Auditd active and rule loaded
sudo systemctl is-active auditd
sudo auditctl -l | grep selinux_changes
```

Expected: `Enforcing`, `drop`, `active`, and the rule entry for `selinux_changes`.

### Container Escape Test

The definitive end-to-end validation. SELinux must deny a containerized process from reading an unlabeled host file:

```bash
echo "secret" > ~/secret_data.txt
podman run --rm -v ~/secret_data.txt:/mnt/secret_data.txt:ro fedora cat /mnt/secret_data.txt
```

Expected: `cat: /mnt/secret_data.txt: Permission denied`

Confirm the AVC denial was captured by `auditd`:

```bash
sudo ausearch -m AVC -ts recent
```

A valid result shows a denial with `scontext=...container_t` and `tcontext=...container_file_t`, proof that MAC, rootless containers, and audit telemetry are all operational as a unified stack.

## ⚖️ License

MIT License
