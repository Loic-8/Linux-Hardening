# Durcissement d'un Serveur Linux (Rocky Linux 9)

Ce projet documente les étapes de sécurisation ("hardening") du service SSH sur un serveur Linux d'entreprise.

## 🎯 Objectif

Réduire la surface d'attaque du service SSH en appliquant les meilleures pratiques de sécurité.

## 👣 Étapes de Durcissement

Le fichier de configuration `/etc/ssh/sshd_config` a été modifié pour appliquer les règles suivantes :

1.  **Changement du port par défaut :** Le port d'écoute a été changé de `22` à `2222` pour éviter les scans automatisés.
2.  **Désactivation du login `root` :** La directive `PermitRootLogin` a été positionnée sur `no` pour interdire toute connexion directe de l'utilisateur `root`.

## 🛠️ Dépannage et Résolution de Problèmes

L'application de ces changements a nécessité le dépannage de plusieurs couches de sécurité :

-   **SELinux :** Le service SSH ne pouvait pas démarrer à cause d'une politique SELinux. Le problème a été diagnostiqué avec `journalctl` et résolu en ajoutant une nouvelle règle avec `semanage` pour autoriser le port `2222`.
-   **Pare-feu (`firewalld`) :** La connexion était bloquée par le pare-feu du serveur. Une règle a été ajoutée avec `firewall-cmd` pour autoriser le trafic entrant sur le port TCP `2222`.
-   **Réseau Virtuel VMware :** Une panne de connectivité persistante entre l'hôte et la VM a été résolue en réinitialisant les paramètres réseau par défaut de VMware Workstation.

## 🧠 Compétences acquises

-   Configuration et sécurisation du service SSH.
-   Diagnostic de pannes de service avec `systemctl status` et `journalctl`.
-   Gestion des politiques de sécurité **SELinux** avec `semanage`.
-   Gestion du pare-feu **`firewalld`** en ligne de commande.
-   Dépannage avancé de la couche réseau de VMware.
