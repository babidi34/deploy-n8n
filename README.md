# deploy-n8n

Déploiement **n8n + Nginx reverse proxy** avec Ansible, prêt à être lancé sur un VPS Linux.

## Ce que fait le playbook
- installe Docker + plugin Compose
- installe Nginx
- déploie n8n via `docker compose`
- configure Nginx en reverse proxy
- peut activer TLS Let's Encrypt (Certbot)

---

## 1) Préparer ta machine de contrôle (là où tu lances Ansible)

### Debian / Ubuntu
```bash
sudo apt update
sudo apt install -y git python3 python3-pip python3-venv openssh-client
```

### RHEL / Rocky / AlmaLinux
```bash
sudo dnf install -y git python3 python3-pip openssh-clients
```

### Installer les dépendances Python + Ansible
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

## 2) Préparer le VPS cible
- VPS Debian/Ubuntu recommandé
- accès SSH root ou utilisateur sudo
- domaine pointant vers l'IP du VPS

---

## 3) Configurer l’inventaire
```bash
cp inventory.ini.example inventory.ini
```

Édite `inventory.ini` avec ton hôte réel, exemple :
```ini
[n8n]
mon-vps ansible_host=1.2.3.4 ansible_user=debian ansible_port=22
```

---

## 4) Lancer le déploiement (commande copier/coller)

### Sans TLS (rapide pour test)
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.mondomaine.tld \
  -e n8n_timezone=Europe/Paris \
  -e n8n_enable_tls=false \
  -e n8n_basic_auth_user=admin \
  -e n8n_basic_auth_password='ChangeMeNow!123' \
  -e n8n_encryption_key='ChangeMeToALongRandomSecret'
```

### Avec TLS Let's Encrypt (production)
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.mondomaine.tld \
  -e n8n_email=admin@mondomaine.tld \
  -e n8n_timezone=Europe/Paris \
  -e n8n_enable_tls=true \
  -e n8n_basic_auth_user=admin \
  -e n8n_basic_auth_password='ChangeMeNow!123' \
  -e n8n_encryption_key='ChangeMeToALongRandomSecret'
```

---

## 5) Vérifier
- Sans TLS : `http://n8n.mondomaine.tld`
- Avec TLS : `https://n8n.mondomaine.tld`

---

## Variables principales
- `n8n_domain` (obligatoire)
- `n8n_email` (obligatoire si TLS)
- `n8n_enable_tls` (`true` / `false`)
- `n8n_timezone` (ex: `Europe/Paris`)
- `n8n_basic_auth_user` / `n8n_basic_auth_password`
- `n8n_encryption_key` (obligatoire en production)

---

## Tests locaux
```bash
source .venv/bin/activate
yamllint .
ansible-lint deploy_n8n.yml
ansible-playbook -i 'localhost,' -c local deploy_n8n.yml --syntax-check
molecule test -s default
```

---

## CI GitLab
Le `.gitlab-ci.yml` lance automatiquement :
- lint YAML
- ansible-lint + syntax check
- Molecule

---

## Sécurité (important)
- ne commit jamais de secrets
- mets un vrai `n8n_encryption_key`
- active TLS en production
- limite SSH + firewall côté VPS
