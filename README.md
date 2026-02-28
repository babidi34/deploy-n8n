# deploy-n8n

Déploiement **n8n + Nginx** avec Ansible, orienté débutant, avec baseline sécurité.

## Ce que fait le playbook
- installe Docker + Compose plugin
- déploie n8n en conteneur
- configure Nginx reverse proxy
- option TLS Let's Encrypt
- active un hardening de base :
  - firewall UFW (SSH + 80 + 443)
  - fail2ban (sshd + nginx-http-auth)
  - unattended-upgrades
  - backups quotidiens (`/var/backups/n8n`)
  - headers sécurité Nginx

---

## 1) Installer les prérequis sur ta machine de contrôle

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

## 2) Récupérer le repo + installer Ansible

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

## 3) Préparer l’inventaire

```bash
cp inventory.ini.example inventory.ini
```

Exemple :
```ini
[n8n]
mon-vps ansible_host=1.2.3.4 ansible_user=debian ansible_port=22
```

---

## 4) Déployer

### Option A — test rapide (HTTP)
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.mondomaine.tld \
  -e n8n_timezone=Europe/Paris \
  -e n8n_enable_tls=false \
  -e n8n_basic_auth_user=admin \
  -e n8n_basic_auth_password='ChangeMeNow!123' \
  -e n8n_encryption_key='ChangeMeToALongRandomSecret'
```

### Option B — prod recommandée (HTTPS + hardening)
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.mondomaine.tld \
  -e n8n_email=admin@mondomaine.tld \
  -e n8n_timezone=Europe/Paris \
  -e n8n_enable_tls=true \
  -e n8n_hardening_enable=true \
  -e n8n_firewall_enable=true \
  -e n8n_fail2ban_enable=true \
  -e n8n_auto_updates_enable=true \
  -e n8n_backup_enable=true \
  -e n8n_basic_auth_user=admin \
  -e n8n_basic_auth_password='ChangeMeNow!123' \
  -e n8n_encryption_key='ChangeMeToALongRandomSecret'
```

---

## 5) Vérifier
- HTTP : `http://n8n.mondomaine.tld`
- HTTPS : `https://n8n.mondomaine.tld`
- backup script : `/usr/local/bin/backup-n8n.sh`
- backup files : `/var/backups/n8n`

---

## Variables utiles
- `n8n_domain` (obligatoire)
- `n8n_email` (obligatoire si TLS)
- `n8n_enable_tls` (`true`/`false`)
- `n8n_basic_auth_user` / `n8n_basic_auth_password`
- `n8n_encryption_key` (obligatoire en prod)
- `n8n_hardening_enable` (`true`/`false`)
- `n8n_backup_retention_days` (défaut `7`)
- `n8n_backup_cron_hour` / `n8n_backup_cron_minute`

---

## Tests
```bash
source .venv/bin/activate
yamllint .
ansible-lint deploy_n8n.yml
ansible-playbook -i 'localhost,' -c local deploy_n8n.yml --syntax-check
molecule test -s default
```
