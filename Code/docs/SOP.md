# Standard Operating Procedure (SOP)

# Monthly Patching and Configuration Drift Control Framework

## Purpose

This SOP provides a standardized process for:

- Linux server health validation
- Configuration drift detection
- Monthly patch deployment
- Post-patch validation
- Compliance reporting
- Service recovery

The objective is to ensure secure, compliant, and consistent Linux server management using Ansible automation.

---

# Environment

## Control Node

| Hostname | Role |
|-----------|------|
| infra-jat | Ansible Control Node |

## Managed Nodes

| Hostname | Patch Wave |
|-----------|------------|
| infra-mon | Wave-1 |
| infra-k8s | Wave-2 |

---

# Execution Sequence

The activities must be executed in the following order.

```text
Prechecks
    ↓
Drift Detection
    ↓
Wave-1 Patching
    ↓
Validation
    ↓
Wave-2 Patching
    ↓
Post Validation
    ↓
HTML Report
    ↓
CSV Report
    ↓
Service Recovery (If Required)
```

---

# Step 1 - Infrastructure Prechecks

Purpose:

Validate basic connectivity and server readiness.

Playbook:

```bash
ansible-playbook \
Code/playbooks/01-prechecks.yml
```

Validation Items:

- Reachability
- SSH access
- Uptime
- Disk utilization
- Basic health checks

Expected Result:

```text
failed=0
unreachable=0
```

---

# Step 2 - Configuration Drift Detection

Purpose:

Identify deviations from approved standards.

Playbook:

```bash
ansible-playbook \
Code/playbooks/02-drift-check.yml
```

Validation Items:

- UFW installed
- SSH service running
- Chrony service running

Expected Result:

```text
ufw compliant
SSH service compliant
Service running
```

Failure Example:

```text
ufw missing
SSH service not running
NTP service is not running
```

---

# Step 3 - Wave-1 Patching

Purpose:

Deploy monthly updates to pilot systems.

Target Group:

```text
wave1
```

Target Server:

```text
infra-mon
```

Playbook:

```bash
ansible-playbook \
Code/playbooks/03-patch-wave1.yml
```

Activities:

- Update package metadata
- Install updates
- Reboot if required
- Validate server access

Expected Result:

```text
infra-mon updated successfully
```

---

# Step 4 - Wave-1 Validation

Purpose:

Verify wave-1 deployment stability before proceeding.

Validation Commands:

```bash
ssh bpv@infra-mon
```

```bash
hostname
```

```bash
uptime
```

```bash
systemctl status ssh
```

```bash
systemctl status chrony
```

Observation Window:

```text
15 Minutes
```

Proceed only if:

```text
No issues detected
```

---

# Step 5 - Wave-2 Patching

Purpose:

Deploy updates to remaining servers.

Target Group:

```text
wave2
```

Target Server:

```text
infra-k8s
```

Playbook:

```bash
ansible-playbook \
Code/playbooks/04-patch-wave2.yml
```

Activities:

- Package updates
- Reboot if required
- Host validation

Expected Result:

```text
infra-k8s updated successfully
```

---

# Step 6 - Post-Patch Validation

Purpose:

Validate infrastructure health after patch deployment.

Playbook:

```bash
ansible-playbook \
Code/playbooks/05-post-validation.yml
```

Validation Items:

- Host connectivity
- SSH status
- Chrony status
- Kernel version

Expected Result:

```text
SSH service healthy
Chrony service healthy
```

---

# Step 7 - Generate HTML Compliance Report

Purpose:

Generate browser-friendly compliance report.

Playbook:

```bash
ansible-playbook \
Code/playbooks/06-generate-html-report.yml
```

Output:

```text
Code/reports/compliance-report.html
```

Validation:

```bash
cat Code/reports/compliance-report.html
```

Contains:

- Hostname
- Operating System
- Kernel Version
- Compliance Status

---

# Step 8 - Generate CSV Compliance Report

Purpose:

Generate audit-friendly CSV report.

Playbook:

```bash
ansible-playbook \
Code/playbooks/07-generate-csv-report.yml
```

Output:

```text
Code/reports/compliance.csv
```

Validation:

```bash
cat Code/reports/compliance.csv
```

Expected Columns:

```text
Hostname
Wave
OS
Kernel
Status
```

---

# Step 9 - Service Recovery

Purpose:

Recover critical services if validation fails.

Playbook:

```bash
ansible-playbook \
Code/playbooks/08-service-recovery.yml
```

Services Recovered:

- SSH
- Chrony

Validation:

```bash
systemctl status ssh
```

```bash
systemctl status chrony
```

---

# Rollback Strategy

This framework uses controlled deployment waves rather than immediate full-environment patching.

Recovery options include:

- Service Recovery Playbook
- VMware Snapshot Restore
- VM Backup Restore
- Package Downgrade (if applicable)
- Infrastructure Recovery Procedure

---

# Success Criteria

The patch cycle is considered successful when:

✅ All hosts reachable

✅ Drift checks pass

✅ Wave-1 validation successful

✅ Wave-2 validation successful

✅ SSH healthy

✅ Chrony healthy

✅ HTML report generated

✅ CSV report generated

✅ No critical incidents detected

---

# Artifacts Generated

```text
Code/reports/compliance-report.html

Code/reports/compliance.csv
```

---

# Related Playbooks

```text
01-prechecks.yml

02-drift-check.yml

03-patch-wave1.yml

04-patch-wave2.yml

05-post-validation.yml

06-generate-html-report.yml

07-generate-csv-report.yml

08-service-recovery.yml
```

---

# End of SOP
