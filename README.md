<div align="center">

# 🖥️ Linux Server Health Check & System Monitor


![Bash](https://img.shields.io/badge/Bash-Scripting-green?logo=gnu-bash)
![RHEL](https://img.shields.io/badge/RHEL-7%2F8%2F9%2F10-red)
![Ubuntu](https://img.shields.io/badge/Ubuntu-20.04%2F22.04%2F24.04-orange)
![CentOS](https://img.shields.io/badge/CentOS-7%2F8%2F9%2F10-red)
![SUSE](https://img.shields.io/badge/SUSE-12%2F15%2F16-orange)
![Ansible](https://img.shields.io/badge/Ansible-2.21%2F2.22-red)

</div>

| | |
|---|---|
| **Module** | Ansible |
| **Level** | L2/L3 — Engineer |
| **Role you play** | Platform/Infrastructure Automation Engineer owning the estate's patch and compliance cycle |
| **Scope** | `Ansible-hands-on.md` — inventory, playbooks, roles, facts, `--check`, handlers, reporting |
| **Refer**| [BASE IMAGE BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/01-BASE_IMAGE_BUILD.md) -> [PYTHON RUNTIME BUILD](https://github.com/BhagyeshPV/Enterprise-Base-Image/blob/main/02-PYTHON-RUNTIME.md) |
---

## 1. Business problem
Monthly Patching & Configuration Drift Control using Ansible.
Enterprise Linux environments often contain dozens or hundreds of servers that require regular operating system patching and continuous compliance monitoring.

Traditionally, monthly patching activities are performed manually using spreadsheets, maintenance trackers, and engineer-driven validation processes. This approach creates several operational challenges:
- Critical security patches may be missed.
- Servers may be rebooted without proper approval or communication.
- Environment configurations can drift from approved baselines.
- Audit evidence collection becomes a manual and error-prone activity.
- Compliance reporting requires significant engineering effort.

The organisation requires a standardised and automated solution that can perform controlled patch deployment, validate system health, detect configuration drift, and generate machine-readable compliance reports.

## 2. Objectives

1. Build a patching playbook with pre-checks, staged waves and reboot control.
2. Only reboot hosts that **need** a reboot, during the approved window.
3. Verify service health after every patch wave; stop the cycle on failure.
4. Build a **drift-detection** play using `--check` that reports without changing anything.
5. Generate an HTML/CSV compliance report from Ansible facts.

## 3. Framework Architecture
```bash


ansible-patching-and-drift-control
      │
      ├── LICENSE
      ├── README.md
      ├── Code
          ├── screenshots
          ├── templates
          ├── docs
          ├── inventories
          ├── playbooks
          ├── reports
          ├── roles
              ├── drift_detection
              ├── patching
              ├── reporting
              └── validation

```
## Compliance Standards

The framework validates server compliance against the following baseline:

- UFW installed
- SSH service running
- NTP (Chrony) service running

Any deviation from these standards is reported as configuration drift.
