# deploy-n8n

Deploy n8n on your VPS in minutes with a clean, production-oriented Ansible setup.

This repository is designed for users who want a **simple, reliable, copy/paste deployment flow** without having to build everything from scratch.

## Why this repo

- Fast setup for self-hosted n8n
- Uses a reusable public role: `ansible-role-n8n`
- Secure-by-default options (TLS, firewall, fail2ban, backups, auto-updates)
- Beginner-friendly commands and clear verification steps

---

## What you get

- `deploy_n8n.yml`: deployment playbook
- `inventory.ini.example`: host inventory example
- `requirements.yml`: installs role + required Ansible collections
- `README.md`: step-by-step user guide

Role source:
- https://gitlab.com/babidi34/ansible-role-n8n

---

## 1) Prerequisites (control machine)

### Debian / Ubuntu
```bash
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv openssh-client
```

### RHEL / Rocky / AlmaLinux
```bash
sudo dnf install -y git python3 python3-pip openssh-clients
```

---

## 2) Install project dependencies

```bash
git clone https://gitlab.com/babidi34/deploy-n8n.git
cd deploy-n8n

python3 -m venv .venv
source .venv/bin/activate

pip install --upgrade pip
pip install -r requirements.txt
ansible-galaxy install -r requirements.yml --force
```

---

## 3) Configure your target server

```bash
cp inventory.ini.example inventory.ini
```

Example:
```ini
[n8n]
my-vps ansible_host=1.2.3.4 ansible_user=debian ansible_port=22
```

---

## 4) Deploy n8n

### Quick test (HTTP)
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.yourdomain.tld \
  -e n8n_enable_tls=false \
  -e n8n_owner_email='admin@yourdomain.tld' \
  -e n8n_owner_first_name='Admin' \
  -e n8n_owner_last_name='User' \
  -e n8n_owner_password='ChangeMeNow!123' \
  -e n8n_encryption_key='ChangeMeToALongRandomSecret'
```

### Recommended production deployment (HTTPS + hardening)
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.yourdomain.tld \
  -e n8n_email=admin@yourdomain.tld \
  -e n8n_enable_tls=true \
  -e n8n_hardening_enable=true \
  -e n8n_firewall_enable=true \
  -e n8n_fail2ban_enable=true \
  -e n8n_auto_updates_enable=true \
  -e n8n_backup_enable=true \
  -e n8n_owner_email='admin@yourdomain.tld' \
  -e n8n_owner_first_name='Admin' \
  -e n8n_owner_last_name='User' \
  -e n8n_owner_password='ChangeMeNow!123' \
  -e n8n_encryption_key='ChangeMeToALongRandomSecret'
```

---

## 5) Post-deployment checks

```bash
curl -I -H 'Host: n8n.yourdomain.tld' http://127.0.0.1
sudo docker ps
sudo ufw status || sudo firewall-cmd --list-all
sudo fail2ban-client status
sudo crontab -l | grep backup-n8n
```

---

## Security notes

- Use a strong `n8n_owner_password`
- Always set a strong `n8n_encryption_key`
- Keep `n8n_enable_tls=true` in production
- Never commit secrets into Git
