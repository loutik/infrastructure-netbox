# Infrastructure - NetBox

![Bannière Loutik](https://raw.githubusercontent.com/loutik/design-assets/main/banniere_loutik.png)

## Ressources

- [Procédure de déploiement NetBox (Documentation Loutik)](https://docs.loutik.fr/infrastructure/ipma/procedures/deploiement-netbox-docker-compose/)
- [Dépôt officiel (`netbox-community/netbox-docker`)](https://github.com/netbox-community/netbox-docker)
- [Wiki officiel de Netbox](https://github.com/netbox-community/netbox-docker/wiki)

-----

## Sommaire

- [Ressources](#ressources)
- [Contexte](#contexte)
- [Structure du dépôt](#structure-du-dépôt)
- [Utilisation de NetBox](#utilisation-de-netbox)
- [Bonnes pratiques et sécurité](#bonnes-pratiques-et-sécurité)
- [Mainteneurs](#-mainteneurs)

-----

## Contexte

Ce dépôt centralise la configuration et le déploiement de **NetBox** en tant que *Source of Truth* (IPAM / DCIM) pour l'infrastructure Loutik.

Il repose sur une stack **Docker Compose** composée de NetBox, de son worker RQ, de deux instances **Valkey** (file de tâches et cache) et d'un reverse proxy **Caddy** (terminaison TLS via l'ACME interne). La persistance repose sur une base de données **PostgreSQL** externe et l'authentification est déléguée à **Authentik** via OIDC.

-----

## Structure du dépôt

L’organisation du dépôt suit la logique suivante :

```text
infrastructure-netbox/
├── .github/
│   ├── pull_request_template.md
│   └── workflows/
│       └── fuseline.yml
├── configuration/
│   ├── ldap/
│   │   ├── extra.py
│   │   └── ldap_config.py
│   ├── configuration.py
│   ├── extra.py
│   ├── logging.py
│   └── plugins.py
├── env/
│   ├── netbox.env
│   ├── redis-cache.env
│   └── redis.env
├── caddy/
│   └── Caddyfile
├── bootstrap.sh
├── docker-compose.yml
├── LICENSE.md
└── readme.md
```

- **`.github/`** : Modèle de Pull Request et workflows CI/CD GitHub Actions.
- **`configuration/`** : Fichiers de configuration Python de NetBox (paramètres globaux, plugins, journalisation et configuration LDAP).
- **`env/`** : Modèles de variables d'environnement pour NetBox (`netbox.env`) et les deux instances Valkey (`redis.env`, `redis-cache.env`).
- **`caddy/`** : Configuration du reverse proxy Caddy (`Caddyfile`), qui obtient et renouvelle le certificat TLS auprès de l'ACME interne.
- **`bootstrap.sh`** : Script d'initialisation de l'environnement de déploiement.
- **`docker-compose.yml`** : Définition de l'ensemble des services conteneurisés, healthchecks, volumes et limites de ressources.

-----

## Utilisation de NetBox

### 1. Récupération du dépôt

#### 1.1. Méthode avec Curl (Recommandé en **production**)

```bash
sudo mkdir -p /opt/netbox
cd /opt/netbox
sudo curl -LO https://github.com/loutik/infrastructure-netbox/archive/refs/heads/main.zip
sudo unzip main.zip
sudo mv infrastructure-netbox-main/* infrastructure-netbox-main/.[!.]* . 2>/dev/null || true
sudo rm -rf infrastructure-netbox-main main.zip
```

- `curl -LO` : Télécharge l'archive en suivant les redirections HTTP de GitHub (`-L`) tout en conservant le nom de fichier `main.zip` (`-O`).
- `unzip main.zip` : Décompresse le dépôt (nécessite le paquet `unzip`).
- `mv ...` : Remonte l'ensemble des fichiers (`docker-compose.yml`, `env/`, `configuration/`, `caddy/`) directement dans `/opt/netbox`.

#### 1.2. Méthode avec Git

```bash
git clone https://github.com/loutik/infrastructure-netbox.git /opt/netbox
cd /opt/netbox
```

### 2. Configurer les variables d'environnement

Renseigner les secrets et paramètres d'infrastructure (PostgreSQL, mots de passe Valkey, `SECRET_KEY`, `API_TOKEN_PEPPER_1` et identifiants OIDC Authentik) dans les fichiers du dossier `env/` :

```bash
sudoedit env/redis.env
sudoedit env/redis-cache.env
sudoedit env/netbox.env
```

### 3. Préparer l'autorité de certification de Caddy

Le `Caddyfile` demande le certificat du site `ipam.infra.loutik.fr` à l'autorité ACME interne (`https://ca.infra.loutik.fr/acme/acme/directory`). Avant le premier démarrage, installer le certificat racine de cette autorité à l'emplacement monté par Docker Compose :

```bash
sudo install -m 644 /chemin/vers/root_ca_loutik.crt \
  /usr/local/share/ca-certificates/root_ca_loutik.crt
```

Le fichier doit être lisible par le conteneur Caddy. Vérifier également que ce dernier peut joindre l'ACME interne. Caddy obtient et renouvelle automatiquement le certificat du site ; ses données TLS sont conservées dans le volume Docker `caddy-data`.

### 4. Démarrer et valider la stack

Lancer les services en arrière-plan et vérifier que l'ensemble des conteneurs passe en état `healthy` :

```bash
sudo docker compose up -d
sudo docker compose ps
```

-----

## Bonnes pratiques

1. **Gestion des secrets** : Ne jamais commiter de mots de passe, clés privées TLS, `SECRET_KEY`, `API_TOKEN_PEPPER_1` ou `SOCIAL_AUTH_OIDC_SECRET` en clair dans le dépôt.
2. **Contrôle des flux (ACLs)** : Vérifier l'ouverture du port `5432/TCP` vers PostgreSQL (pare-feu OPNsense et `pg_hba.conf`) avant le premier lancement afin d'éviter l'échec du healthcheck NetBox.
3. **Paramétrage noyau Valkey** : Activer le *memory overcommit* sur l'hôte pour garantir la fiabilité de la persistance AOF/RDB de Valkey.
4. **Données TLS** : Préserver le volume Docker `caddy-data` lors des sauvegardes et migrations ; il contient les certificats et clés privées gérés par Caddy.

```bash
echo "vm.overcommit_memory = 1" | sudo tee /etc/sysctl.d/99-valkey.conf
sudo sysctl -p /etc/sysctl.d/99-valkey.conf
```

-----

## 👨‍💻 Mainteneurs

- **Louis MEDO** | [LinkedIn](https://www.linkedin.com/in/louismedo/) | [Portfolio](https://louis.loutik.fr/) | [GitHub](https://github.com/FireToak) | [louis.medo@loutik.fr](mailto:louis.medo@loutik.fr)

-----

<div align="center">
<br>
<small><i>Dernière mise à jour : 28 décembre 2026</i></small>
</div>
