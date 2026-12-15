# Changelog Network

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# 14/12/2026

- Les commandes *Adresse IP* et *Adresse MAC* des nouveaux équipements portent un nom lisible (au lieu de *addresseIP* / *addresseMAC*) ; les équipements existants ne sont pas modifiés

# 05/01/2026

- Amélioration des logs

# 08/12/2024

- Ajout de la possibilité de configurer le timeout des requêtes

# 29/11/2024

- Ajout de log en mode DEBUG lors des tentatives de ping
- Ajout d'une configuration pour choisir le nombre maximum d'essai en cas d'échec
- Jeedom 4.4 requis

# 08/01/2024

- Préparation pour jeedom 4.4
- Correction de bugs
- Optimisation de la gestion des unités

# 17/10/2022

- Ajout présentation mode tableau des équipements
- Mise à jour liste des commandes pour Jeedom v4.3

# 09/06/2021

- Correction d'un souci sur la répétition des commandes

# 16/11/2020

- Nouvelle présentation de la liste des objets
- Ajout du tag "Compatibilité V4"
- Mise à jour de l'icône du plugin

# 08/04/2020

- bugfix arp ping considère le device absent si plus d'une tentative a été nécessaire

# 04/04/2020

- Suppression du panel

# 11/09/2019

- Adaptation pour jeedom v4

# 13/08/2019

- Support de PHP 7.3

# 06/02/2018

- Optimisation du calcul des dépendances

# 05/07/2018

- Séparation du cron de refresh dans une tache dédié pour ne pas impacter le cron global des plugins

# 02/07/2018

- Correction de bugs sur le ping ARP

# 09/06/2018

- Correction de bugs sur le panel
- Ajout du bouton dupliquer

# 08/05/2018

- Support du ping ARP (nécessite de forcer l'installation des dépendances)
- Support du ping sur un port (socket)
- Amélioration du panel

# 16/04/2018

- Possibilité de configurer le TTL

