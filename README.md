# Linux Security Hardening and Automated Patching

## Project Overview

This project demonstrates Linux server security hardening and automated patch management using Bash scripting and Ansible.

The main objective is to improve Linux server security by configuring SSH access, managing sudo privileges, implementing firewall rules, configuring SELinux and automating system updates.

It also includes automated patch status reporting to monitor installed updates and pending security patches.

## Objectives

- Secure SSH configuration and remote server access.
- Configure sudo privileges and user permissions.
- Implement firewall rules using UFW.
- Configure SELinux on supported Linux distributions.
- Automate package updates and security patches.
- Generate patch status reports using Bash.
- Manage multiple Linux servers using Ansible.

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Ubuntu Server | Linux server environment |
| SSH | Secure remote access |
| sudo | Privilege management |
| UFW | Firewall management |
| SELinux | Mandatory access control |
| Bash | Automation scripts |
| Ansible | Configuration management |
| Git & GitHub | Version control |

## Project Architecture

```text
              Administrator
                    |
                    |
                   SSH
                    |
             Ansible Server
                    |
              Ansible Playbooks
                    |
          -----------------------
          |                     |
       Linux Server 1       Linux Server 2
          |                     |
     SSH Hardening         SSH Hardening
     Firewall Setup        Firewall Setup
     User & sudo           User & sudo
     Package Updates       Package Updates
          |                     |
          -----------------------
                    |
             Patch Reports
                    |
              Bash Scripts
```

## Project Structure

```text
linux-security-hardening-automation/
├── ansible/
├── scripts/
├── configs/
├── reports/
├── screenshots/
├── docs/
└── README.md
```

## Implementation

### 1. SSH Hardening

- Configure SSH authentication.
- Disable root SSH login.
- Configure key-based authentication.
- Restrict unnecessary remote access.

### 2. User and sudo Management

- Create and manage Linux users.
- Configure sudo privileges.
- Apply the principle of least privilege.

### 3. Firewall Configuration

- Configure UFW firewall.
- Allow SSH access.
- Restrict unnecessary incoming connections.
- Verify active firewall rules.

### 4. SELinux Configuration

- Check SELinux status.
- Configure enforcing mode where supported.
- Review security policies and access controls.

### 5. Automated Patching

Use Ansible to automate package management across multiple Linux servers.

Tasks include:

- Update package repositories.
- Install available security updates.
- Upgrade installed packages.
- Check system update status.

### 6. Patch Status Reporting

Use Bash scripts to generate reports containing:

- Hostname
- Current date and time
- Installed package information
- Available updates
- Pending security updates

## How to Run

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/linux-security-hardening-automation.git

cd linux-security-hardening-automation
```

### Run Bash Scripts

```bash
chmod +x scripts/*.sh

./scripts/system-update.sh

./scripts/patch-status.sh
```

### Run Ansible Playbooks

```bash
cd ansible

ansible all -i inventory/hosts -m ping

ansible-playbook -i inventory/hosts playbooks/ssh-hardening.yml

ansible-playbook -i inventory/hosts playbooks/firewall-setup.yml

ansible-playbook -i inventory/hosts playbooks/automated-patching.yml
```

## Expected Results

- Improved Linux server security.
- Secure SSH remote access.
- Controlled sudo privileges.
- Configured firewall rules.
- Automated package updates.
- Centralized patch management.
- Generated patch status reports.

## Learning Outcomes

Through this project, I practised:

- Linux server administration.
- Linux security hardening.
- SSH security configuration.
- Firewall and access management.
- Bash scripting.
- Ansible automation.
- Linux patch management and reporting.

## Author

**Mahesh Arde**

GitHub: https://github.com/MaheshArde2002

LinkedIn: https://linkedin.com/in/mahesh-arde-75b0bb31a
