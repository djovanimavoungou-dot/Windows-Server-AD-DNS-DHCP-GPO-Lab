# Conception et exploitation d'une infrastructure Windows Server

## 1. Présentation du projet

Ce projet consiste à concevoir et déployer une infrastructure Windows Server 2022 virtualisée avec Oracle VirtualBox.

L'architecture repose sur deux contrôleurs de domaine Active Directory permettant de centraliser l'authentification, la gestion des utilisateurs et l'administration des ressources réseau.

L'infrastructure intègre également les services DNS, DHCP et les stratégies de groupe (GPO), ainsi qu'un poste client Windows 11.

## 2. Objectifs

- Déployer un domaine Active Directory.
- Mettre en place deux contrôleurs de domaine.
- Assurer la réplication des données Active Directory.
- Centraliser la gestion des utilisateurs et des groupes.
- Configurer les services DNS et DHCP.
- Appliquer des stratégies de sécurité avec les GPO.
- Intégrer et administrer un poste client Windows 11.

## 3. Environnement technique

| Technologie | Utilisation |
| Windows Server 2022 | Contrôleurs de domaine |
| Windows 11 | Poste client |
| Active Directory | Gestion des identités |
| DNS | Résolution des noms |
| DHCP | Attribution des adresses IP |
| GPO | Gestion des stratégies de sécurité |
| VirtualBox | Virtualisation |

## 4. Architecture de l'infrastructure

**Domaine :** `djolock.local`

| Machine | Système | Rôle |
| DC01 | Windows Server 2022 | Contrôleur de domaine |
| DC02 | Windows Server 2022 | Contrôleur de domaine secondaire |
| CLIENT-01 | Windows 11 | Poste client du domaine |

Les deux contrôleurs de domaine assurent la gestion de l'annuaire et participent à la réplication Active Directory.

### Schéma de l'architecture

```text
           Réseau virtualisé (VirtualBox)
                       |
             +---------+---------+
             |                   |
          +------+            +------+
          | DC01 |<---------->| DC02 |
          | AD DS| Réplication| AD DS|
          | DNS  |            | DNS  |
          +------+            +------+
             |                   |
             +---------+---------+
                       |
                  +---------+
                  | CLIENT  |
                  | Windows |
                  |   11    |
                  +---------+

              Domaine : djolock.local
```

## 5. Déploiement et configuration

### Active Directory
- Installation du rôle AD DS sur les deux serveurs.
- Création du domaine `djolock.local`.
- Promotion des deux serveurs en contrôleurs de domaine.
- Création et organisation des utilisateurs, groupes et unités d'organisation.
- Configuration de la réplication Active Directory.

### DNS
- Configuration de la zone DNS du domaine.
- Gestion des enregistrements DNS.
- Vérification de la résolution des noms internes.

### DHCP
- Création d'une étendue DHCP.
- Configuration de la plage d'adresses IP.
- Définition des paramètres réseau distribués aux clients.

### GPO
- Création de stratégies de groupe.
- Configuration des restrictions utilisateurs.
- Application des stratégies aux unités d'organisation.

### Intégration du client
- Configuration réseau du poste Windows 11.
- Intégration au domaine `djolock.local`.
- Authentification avec un compte Active Directory.

## 6. Résultats obtenus

- Mise en place d'un domaine Active Directory centralisé.
- Déploiement de deux contrôleurs de domaine.
- Synchronisation des données de l'annuaire.
- Centralisation de la gestion des utilisateurs et des groupes.
- Automatisation de la configuration réseau.
- Administration centralisée des postes clients.
- Application des stratégies de sécurité.

## 11. Auteur

**Djovani Mavoungou**

Administration systèmes, réseaux et cybersécurité.
