# NAS Debian Server

## Description du projet

Ce projet consiste à mettre en place un **serveur NAS (Network Attached Storage)** en utilisant **Debian Linux** sans interface graphique afin d’optimiser les ressources du système.

Le serveur permet de **stocker, partager et accéder aux fichiers** via plusieurs protocoles réseau.

Les services configurés dans ce projet sont :

- SSH pour l'administration à distance
- SFTP pour le transfert sécurisé de fichiers
- Samba pour le partage de fichiers sur le réseau local
- WebDAV pour accéder aux fichiers via un navigateur web

---

## Technologies utilisées

- Debian Linux
- SSH
- SFTP
- Samba
- Apache WebDAV

---

## Structure du serveur NAS

L’arborescence du stockage est organisée de la manière suivante : 

/srv/nas
│
├── public
│ └── data
│
├── private
│ └── data
│
└── backup
└── data

### Description des dossiers

| Dossier | Description |
|--------|-------------|
| public | dossier partagé accessible aux utilisateurs |
| private | espace de stockage privé |
| backup | dossier destiné aux sauvegardes |

---

## Configuration des services

### SSH

Permet l’accès distant sécurisé au serveur.

Exemple de connexion : ssh laplateforme@192.168.40.128

---

### SFTP

Permet de transférer des fichiers de manière sécurisée.

Exemple : sftp laplateforme@192.168.40.128
put test.txt

---

### Samba

Samba permet le partage de fichiers sur le réseau local.

Connexion au partage : smbclient //192.168.40.128/public

Upload d’un fichier : put test.txt

---

### WebDAV

WebDAV permet d'accéder aux fichiers via un navigateur.

Accès : http://192.168.40.128/webdav

---

## Tests réalisés

Les tests suivants ont été effectués pour vérifier le bon fonctionnement du serveur :

| Test | Résultat |
|-----|----------|
| Connexion SSH | Réussie |
| Transfert SFTP | Réussi |
| Partage Samba | Fonctionnel |
| Accès WebDAV | Fonctionnel |

---

## Objectif du projet

L'objectif de ce projet est de :

- déployer un serveur Linux
- configurer des services réseau
- gérer les utilisateurs et les permissions
- mettre en place un serveur de stockage NAS fonctionnel

---

## Auteur

Meriem Chaker  
Projet NAS Debian – LaPlateforme
