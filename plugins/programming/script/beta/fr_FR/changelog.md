# Changelog Script

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# 19/12/2026

- Correction de l’erreur `content-hash` lors de la réinstallation des dépendances de Script. Si vos commandes HTML ne fonctionnent plus, relancez les dépendances du plugin après la mise à jour, même si leur état est OK.

# 11/12/2026

- Utilisation de `python3` pour les scripts Python sans shebang (corrige `python: not found` sous Debian 13)

# 28/05/2026

- Corrections sur les conditions des commandes json

# 15/04/2026

- Correction de l'erreur d'affichage des options pour un type "HTTP" lors de la création d'une commande alors que le type "script" est sélectionné à ce moment.
- Support de la directive shebang pour les commandes scripts
- Mise à jour de la documentation

# 26/11/2025

- Support des images d'équipement personnalisées (Jeedom 4.5)

# 01/07/2024

- Correction de bug
- Isolation du système de mise à jour des équipements sur cron pour le fiabiliser

# 06/05/2024

- Changement interne pour éviter des effets de bord non désirés. La fonction "refresh" de la class *script* a été renommée "refreshAllInfo" et celle de le class *scriptCmd* a été renommée "refreshInfo". Si vous utilisiez ces méthodes dans vos scénarios bloc code vous devez les corriger.

# 11/01/2024

- Correction d'un bug sur la mise à jour des commandes info lors d'une action

# 10/01/2024

- Correction d'un bug sur les requetes de type get http

# 08/01/2024

- Préparation pour jeedom 4.4
- Suppression de l'éditeur intégré de script pour passage sur celui du core
- Prise en charge des tags dans les URLs des commandes de type xml, json & html comme ce l'était déjà sur les commandes http
- Meilleurs support du json dans les actions de type http,json et xml (bien lire la documentation pour savoir comment faire)

# 17/10/2022

- Mise à jour liste des commandes pour Jeedom v4.3

# 24/06/2020

- Correction de l'interface

# 14/05/2020

- Correction d'un bug sur la mise à jour des commandes info suite à une action
- Déplacement des scripts de core/ressources dans data (mise à jour importante à faire et si elle n'est pas faite pourra causer la perte de tous les scripts lors des futurs mises à jour du core)

# 12/05/2020

- Possibilité d'ajouter un délai de mise à jour des commandes d'information suite à une action

# 31/03/2020

- Correction de bugs

# 01/08/2019

- Support de PHP 7.3

# 05/06/2018

- Amélioration de la sécurité du répertoire ressources

# 25/05/2018

- Amélioration de l'interface
- Ajout d'un message si le json est invalide ou non décodable
- Ajout d'un champs pour configurer les commandes de type select

# 25/04/2018

- Mise à jour de la doc
- La sauvegarde du script ne ferme plus la fenêtre d'édition de celui-ci

# 30/03/2018

- Correction de la perte de l'icone

# 13/03/2018

- Correction de bugs sur le refresh automatique des commandes
