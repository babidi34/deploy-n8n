# my_n8n — V2

Déploiement **n8n + Nginx reverse proxy** avec Ansible, pensé pour un usage simple sur VPS Debian/Ubuntu.

## Ce que fait le playbook
- installe Docker + plugin Compose
- installe Nginx
- déploie n8n via `docker compose`
- configure Nginx en reverse proxy
- optionnel: active TLS Let's Encrypt (Certbot)
- vérifie que le service répond

## Prérequis
- VPS Debian/Ubuntu accessible en SSH
- nom de domaine pointant vers le VPS (si TLS activé)
- Ansible sur la machine de contrôle

## Fichiers
- `deploy_n8n.yml` : playbook principal
- `templates/docker-compose.yml.j2` : compose n8n
- `templates/env.j2` : variables d'environnement n8n
- `templates/nginx-n8n.conf.j2` : vhost nginx
- `.env.example` : variables à personnaliser
- `inventory.ini.example` : exemple inventaire

## Démarrage rapide
1. Copier les exemples:
```bash
cp .env.example .env
cp inventory.ini.example inventory.ini
```

2. Ajuster les variables dans `.env` et/ou via `-e` Ansible.

3. Lancer:
```bash
ansible-playbook -i inventory.ini deploy_n8n.yml \
  -e n8n_domain=n8n.example.com \
  -e n8n_timezone=Europe/Paris \
  -e n8n_enable_tls=false
```

4. Ouvrir:
- HTTP: `http://<domaine>`
- HTTPS: `https://<domaine>` si `n8n_enable_tls=true`

## Variables principales
- `n8n_domain` (obligatoire)
- `n8n_email` (recommandé pour TLS)
- `n8n_enable_tls` (`true` / `false`)
- `n8n_port_internal` (défaut `5678`)
- `n8n_data_dir` (défaut `/opt/n8n/data`)
- `n8n_basic_auth_active` (`true`/`false`)
- `n8n_basic_auth_user` / `n8n_basic_auth_password`
- `n8n_encryption_key` (à définir en prod)

## Tests (Molecule)
```bash
pip install ansible-core ansible-lint yamllint molecule
molecule test
```

Le scénario Molecule valide au minimum :
- rendu des fichiers (`docker-compose.yml`, `.env`, conf nginx)
- syntaxe Ansible
- lint YAML/Ansible en CI GitLab

## Notes sécurité
- Ne commit jamais de secrets.
- Mets une vraie `n8n_encryption_key` en production.
- Active TLS en production (`n8n_enable_tls=true`).
- Limite l'accès SSH + firewall.
