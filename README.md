# NoSQL Security & Advanced Hardening Infrastructure Cluster

[![Security Paradigm](https://img.shields.io/badge/Security-DevSecOps-navyblue.svg)](#)
[![Compliance](https://img.shields.io/badge/Compliance-RBAC%20%7C%20mTLS%20%7C%20Audit-darkblue.svg)](#)
[![Infrastructure](https://img.shields.io/badge/Infrastructure-Docker%20Conteneuris%C3%A9-charcoal.svg)](#)

Ce dépôt rassemble les configurations d'industrialisation, les scripts de validation et les livrables d'ingénierie développés dans le cadre du module **NoSQL Security** (ÉCOLE D'INGÉNIERIE DIGITALE ET D'INTELLIGENCE ARTIFICIELLE - EIDIA, Université Euromed de Fès).

L'objectif de ce projet est de concevoir, déployer, auditer et durcir une infrastructure distribuée multi-technologies (MongoDB, Redis, Cassandra) entièrement conteneurisée et isolée sous Docker, répondant aux exigences strictes de production d'un Security Operations Center (SOC).

---

## 🔒 Piliers Thématiques & Mécanismes de Sécurité

### 1. Hardening & Authentification NoSQL (MongoDB)
* **Contrôle d'Accès basé sur les Rôles (RBAC) :** Bannissement des comptes génériques. Implémentation du protocole d'authentification forte `SCRAM-SHA-256` et création d'utilisateurs applicatifs restreints via le principe du moindre privilège (*Least Privilege Principle*).
* **Remédiation des Risques applicatifs :** Analyse des vecteurs d'attaque par injection NoSQL basés sur les opérateurs logiques (`$gt`, `$ne`). Mise en œuvre de schémas de validation stricts pour neutraliser le contournement d'authentification.

### 2. Atténuation de la Surface d'Attaque (Redis)
* **Protection contre le Brute-Force :** Configuration de la directive restrictive `requirepass` avec des secrets à haute entropie pour contrer les scans automatisés en mémoire.
* **Obfuscation des Commandes Critiques :** Désactivation complète ou renommage via des tokens imprévisibles des commandes d'administration système destructrices (`FLUSHALL`, `FLUSHDB`, `CONFIG`, `SHUTDOWN`).

### 3. Isolation Réseau & Cryptographie (mTLS / Chiffrement)
* **Architecture mutual TLS (mTLS) :** Déploiement d'une Autorité de Certification (CA) interne via OpenSSL. Génération de certificats X.509 pour forcer le chiffrement de bout en bout des flux en transit, restreint exclusivement au protocole **TLSv1.3**.
* **Chiffrement au Repos (*Encryption at Rest*) :** Sécurisation des volumes persistants cartographiés sur l'hôte physique via le sous-système de chiffrement de disque Linux **LUKS/dm-crypt** (algorithme standardisé **AES-XTS-256**).

### 4. Visibilité Ops & Supervision (SIEM / SOC)
* **Stratégie d'Audit Granulaire :** Activation des traces d'audit natives pour journaliser de façon non répudiable les événements d'authentification (`authCheckFailed`), les élévations de privilèges et les modifications structurelles.
* **Pipeline de Centralisation :** Acheminement en flux continu des logs structurés au format JSON par l'agent léger **Filebeat** vers un collecteur centralisé **SIEM** pour corrélation de logs et blocage automatique d'IP.

---

## 🚀 Guide de Déploiement Fast-Track

### 1. Prérequis Système
Assurez-vous que les composants d'infrastructure suivants sont opérationnels :
* **Docker Engine** v20.10+
* **Docker Compose** v2.0+
* **Python** v3.9+ (pour l'exécution des harnais de tests de sécurité)

Vérifiez ensuite l'état de santé et l'isolation des sockets des conteneurs :

docker compose ps

🧪 Simulation d'Attaques & Validation des Défenses
Certaines phases d'audit (simulation d'injections du TP4 ou scripts de vérification Redis du TP5) nécessitent un environnement d'exécution Python dédié.

Configuration de l'environnement de test

# 1. Création du wrapper virtuel isolé
python -m venv venv

# 2. Activation de l'environnement virtuel
# Sur Linux/macOS :
source venv/bin/activate
# Sur Windows (PowerShell) :
.\venv\Scripts\activate

# 3. Installation des dépendances de sécurité durcies
pip install -r requirements.txt


🛠️ Aperçu des Directives de Configuration de Production
Durcissement Réseau & Système (redis.conf)

# Restriction stricte de l'interface d'écoute au réseau local
bind 127.0.0.1 ::1

# Injection de la clé d'authentification d'infrastructure
requirepass d7b89f64e21a34c890f5d4e3b2a10987f6e5d4c3b2a1a2b3c

# Suppression des commandes critiques de la surface d'attaque
rename-command FLUSHALL ""
rename-command CONFIG "SECURE_CONFIG_NX98"

Isolation Réseau Inter-Conteneurs (docker-compose.yml)
Le réseau est marqué explicitement comme internal pour interdire toute exposition implicite de ports ou passerelle réseau non contrôlée vers le réseau public extérieur :

networks:
  nosql-secure-net:
    driver: bridge
    internal: true

### 2. Initialisation de la Plateforme Isolée
Pour instancier l'ensemble du cluster NoSQL durci au sein du réseau privé étanche, exécutez la commande suivante à la racine du projet :

```bash
docker compose up -d
