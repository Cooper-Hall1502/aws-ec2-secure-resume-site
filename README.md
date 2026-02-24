# AWS EC2 Secure Resume Site

Public resume website hosted on AWS EC2 (Amazon Linux 2023) using Nginx with layered security and monitoring.

## Architecture
Internet → AWS Security Group → EC2 → Nginx → index.html

## What I implemented
- Nginx web server hosting
- AWS Security Group hardening (HTTP/HTTPS public, SSH restricted/optional)
- Host firewall (firewalld)
- SSH intrusion prevention (Fail2Ban using systemd journal)
- CloudWatch alarm for CPU monitoring
- Recovery access using AWS Systems Manager Session Manager (no inbound ports)

## Operations Runbook (high level)
- Web root: `/usr/share/nginx/html/index.html`
- Check nginx: `sudo systemctl status nginx`
- Reload nginx: `sudo systemctl reload nginx`
- SSH auth logs (AL2023): `sudo journalctl -u sshd -f`
- Fail2Ban status: `sudo fail2ban-client status sshd`
- Firewall rules: `sudo firewall-cmd --list-all`

## Screenshots
(Add: live site, firewalld output, fail2ban status, CloudWatch alarm, Session Manager access)
