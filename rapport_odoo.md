# Rapport de Projet — Déploiement Odoo Haute Disponibilité

---

| Champ        | Détail                                                        |
|--------------|---------------------------------------------------------------|
| **Auteur**   | Coralie                                                       |
| **Technologies** | Docker Swarm · PostgreSQL (Replication) · NFS · Ansible · Odoo |
| **Version**  | 1.0                                                           |
| **Statut**   | Final                                                         |

---

## Résumé Exécutif

Ce rapport documente le déploiement d'une infrastructure **Odoo en haute disponibilité** basée sur Docker Swarm. L'objectif est d'assurer la continuité de service en cas de défaillance d'un nœud, grâce à la réplication PostgreSQL, au stockage partagé NFS et à l'orchestration automatisée par Swarm.

L'infrastructure repose sur quatre machines virtuelles Ubuntu formant un cluster Swarm avec un nœud Manager et trois Workers. Ansible est utilisé pour l'automatisation des tâches d'administration.

---

## Table des Matières

1. [Architecture du Cluster](#1-architecture-du-cluster)
2. [Installation de Docker](#2-étape-1--préparation-et-installation-de-docker)
3. [Configuration du Stockage Partagé (NFS)](#3-étape-2--configuration-du-stockage-partagé-nfs)
4. [Gestion du Cluster avec Ansible](#4-étape-3--gestion-du-cluster-avec-ansible)
5. [Stratégie de Déploiement Hors-Ligne](#5-étape-4--stratégie-de-déploiement-hors-ligne)
6. [Fichier de Configuration Docker Compose](#6-étape-5--fichier-de-configuration-docker-compose)
7. [Lancement et Tests de Haute Disponibilité](#7-étape-6--lancement-et-tests-de-haute-disponibilité)
8. [Conclusion](#conclusion)

---

## 1. Architecture du Cluster

Le projet repose sur **4 machines virtuelles sous Ubuntu**, organisées en cluster Docker Swarm :

| Rôle       | Nom   | Adresse IP      | Description                        |
|------------|-------|-----------------|------------------------------------|
| Manager    | node1 | 192.168.1.110   | Serveur NFS + Gestionnaire Swarm   |
| Worker 1   | node2 | 192.168.1.111   | Nœud de travail                    |
| Worker 2   | node3 | 192.168.1.112   | Nœud de travail                    |
| Worker 3   | node4 | 192.168.1.113   | Nœud de travail                    |

> **Note :** Le nœud Manager (node1) assure également le rôle de serveur NFS, centralisant le stockage partagé pour l'ensemble des conteneurs Odoo répartis sur les Workers.

---

## 2. Étape 1 — Préparation et Installation de Docker

Exécutez les commandes suivantes **sur chaque machine** du cluster pour installer et activer Docker :

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
# Déconnectez-vous et reconnectez-vous pour appliquer les droits
```

Initialisez ensuite le cluster Swarm **sur le nœud Manager uniquement** :

```bash
docker swarm init --advertise-addr 192.168.1.110
```

> La commande génère un token de jointure. Copiez-le et exécutez-le sur chaque Worker pour les intégrer au cluster.

---

## 3. Étape 2 — Configuration du Stockage Partagé (NFS)

Pour qu'Odoo fonctionne sur plusieurs nœuds, les fichiers (images, sessions, pièces jointes) doivent être accessibles depuis un point de montage commun.

### 3.1 Sur le Manager — Serveur NFS

```bash
sudo apt install -y nfs-kernel-server
sudo mkdir -p /mnt/odoo_shared/odoo
sudo chmod -R 777 /mnt/odoo_shared/odoo
echo "/mnt/odoo_shared/odoo 192.168.1.0/24(rw,sync,no_subtree_check)" | sudo tee -a /etc/exports
sudo exportfs -ra
```

### 3.2 Sur les Workers — Clients NFS

```bash
sudo apt install -y nfs-common
```

---

## 4. Étape 3 — Gestion du Cluster avec Ansible

Ansible permet de piloter les trois Workers depuis le Manager via SSH. Créez d'abord un fichier d'inventaire `hosts` :

```ini
[workers]
192.168.1.111
192.168.1.112
192.168.1.113
```

Vérifiez la connectivité SSH vers tous les Workers :

```bash
ansible workers -i hosts -m ping
```

---

## 5. Étape 4 — Stratégie de Déploiement Hors-Ligne

En cas de réseau instable ou restreint, les images Docker peuvent être téléchargées sur un poste externe puis transférées manuellement sur le cluster.

### 5.1 Sur le PC externe (Windows / WSL)

```bash
docker pull bitnami/postgresql:15
docker save bitnami/postgresql:15 > postgres_img.tar
scp postgres_img.tar coralie@192.168.1.110:~/
```

### 5.2 Distribution aux Workers via Ansible

```bash
# Copier l'archive vers tous les Workers
ansible workers -i hosts -m copy -a "src=~/postgres_img.tar dest=/tmp/postgres_img.tar"

# Charger l'image Docker sur chaque Worker
ansible workers -i hosts -m shell -a "docker load < /tmp/postgres_img.tar"
```

---

## 6. Étape 5 — Fichier de Configuration Docker Compose

Créez le fichier `docker-compose.yml` sur le Manager. Ce fichier définit trois services : la base de données maître, le réplica esclave, et les instances Odoo.

```yaml
version: '3.8'

services:

  db-master:
    image: bitnami/postgresql:15
    environment:
      - POSTGRESQL_USERNAME=odoo
      - POSTGRESQL_PASSWORD=odoo
      - POSTGRESQL_DATABASE=postgres
      - POSTGRESQL_REPLICATION_MODE=master
      - POSTGRESQL_REPLICATION_USER=repl_user
      - POSTGRESQL_REPLICATION_PASSWORD=repl_password
    deploy:
      placement:
        constraints: [node.role == worker]

  db-slave:
    image: bitnami/postgresql:15
    environment:
      - POSTGRESQL_PASSWORD=odoo
      - POSTGRESQL_MASTER_HOST=db-master
      - POSTGRESQL_REPLICATION_MODE=slave
      - POSTGRESQL_MASTER_USER=odoo
      - POSTGRESQL_MASTER_PASSWORD=odoo
    deploy:
      placement:
        constraints: [node.role == worker]

  odoo:
    image: odoo:16
    ports:
      - "8069:8069"
    environment:
      - HOST=db-master
      - USER=odoo
      - PASSWORD=odoo
    volumes:
      - odoo_shared_data:/var/lib/odoo
    deploy:
      replicas: 4

volumes:
  odoo_shared_data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=192.168.1.110,rw,nfsvers=4,nolock,soft
      device: ":/mnt/odoo_shared/odoo"
```

### Points clés de la configuration

| Service        | Rôle                                                               |
|----------------|--------------------------------------------------------------------|
| `db-master`    | Instance PostgreSQL principale avec réplication activée en mode maître |
| `db-slave`     | Réplica en lecture seule, synchronisé en continu depuis le maître  |
| `odoo`         | 4 réplicas du service applicatif montant le volume NFS partagé     |
| Volume NFS     | Garantit la cohérence des fichiers entre tous les réplicas Odoo    |

---

## 7. Étape 6 — Lancement et Tests de Haute Disponibilité

### 7.1 Déploiement de la Stack

```bash
docker stack deploy -c docker-compose.yml odoo_stack
```

### 7.2 Vérification de la Haute Disponibilité

Suivez la procédure de test ci-dessous pour valider le comportement du cluster en cas de panne :

1. Accédez à l'interface Odoo via **http://192.168.1.110:8069** et vérifiez le bon fonctionnement.
2. Simulez une panne en éteignant l'un des Workers :
   ```bash
   sudo shutdown now
   ```
3. Surveillez le redémarrage automatique des conteneurs :
   ```bash
   docker stack ps odoo_stack
   ```
4. Vérifiez que Swarm redistribue les services sur les nœuds restants **sans interruption de service**.

---

## Conclusion

Cette infrastructure met en œuvre une architecture robuste et scalable pour le déploiement d'Odoo en production. La combinaison de **Docker Swarm**, **PostgreSQL en réplication maître/esclave** et **NFS** assure une haute disponibilité avec basculement automatique.

L'utilisation d'Ansible simplifie l'administration du cluster, et la stratégie de déploiement hors-ligne garantit la résilience face aux contraintes réseau. Cette solution est prête à être étendue avec un load balancer (HAProxy ou Traefik) pour une distribution de charge avancée.

---

*Document rédigé par Coralie — Confidentiel*
