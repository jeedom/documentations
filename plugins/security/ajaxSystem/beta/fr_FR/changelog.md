# Changelog Ajax Systems

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# 16/12/2026

- Suppression de la commande « Mode nuit » des groupes : Ajax ne gère pas de mode nuit par groupe (il s'applique à toute la centrale), cette commande échouait systématiquement. Utilisez la commande « Mode nuit » du hub. Pensez à mettre à jour vos scénarios qui l'utilisaient ([#58](https://github.com/jeedom/plugin-ajaxSystem/issues/58))

# 10/12/2026

- Prise en charge de la double authentification (2FA) des comptes Ajax lors de la connexion
- Le mot de passe Ajax n'est plus transmis en clair (empreinte SHA-256, comme l'exige l'API Ajax)
- Message dans le centre de messages quand la session Ajax expire (7 jours sans double authentification, 1 an avec)
- Correction du niveau de batterie du hub affiché à 1 % après un rafraîchissement
- Meilleure gestion des groupes en multi-hub
- Correction des mises à jour en temps réel des groupes et de leur migration sur les installations multi-hubs
- La synchronisation continue malgré un équipement ou un hub illisible, et la réponse invalide est tracée dans le log
- La synchronisation s'exécute en tâche de fond et attend 60 secondes quand le cloud Jeedom limite le nombre de requêtes, au lieu d'échouer
- Correction du renouvellement des sessions Ajax lors de requêtes simultanées et après un refus du jeton de session
- Meilleur diagnostic des erreurs de connexion, sans afficher les jetons dans les logs

# 15/04/2026

- Gestion des équipements double (type interrupteur double)

# 12/01/2026

- Correction de bug
- Amélioration de la synchronisation des équipements

# 25/11/2025

- Ajout du Fire Protect 2
- Ajout du Fire Protect 2 plus

# 02/07/2025

- Ajout du hub Superior Hub Hybrid (4G)

# 17/06/2025

- Ajout du waterstop
- Meilleur gestion des requetes au cloud
- Ajout des codes évènements sur la télécommande (space control)
- Ajout de FireProtect2PlusSb
- Ajout de KeypadTouchscreen

# 07/09/2024

- Version minimal du core 4.4
- Correction de bug sur certaine configuration d'équipement

# 01/09/2024

- Meilleur nettoyage des commandes SIA
- Meilleur gestion des evénements (les évenements de type alarm sont maintenant remonté sur le hub)

# 10/08/2024

- Correction d'un soucis avec la fenetre de connexion à Ajax qui pouvait desfois apparaitre en dessous de la fenetre de configuration du plugin

# 07/08/2024

- Meilleurs gestion des evenements (si la source est l'utilisateur et non le hub)
- Suppression de la partie SIA (trop compliqué a maintenir et marche que trop rarement)
- Ajout support du module MotionCamPhod

# 06/01/2024

- Correction d'un soucis sur l'installation des dépendances

# 03/01/2024

- Préparation pour jeedom 4.4
- Amélioration de la gestion du SIA
- Correction de bug

# 06/06/2023

- Ajout hub fibra

# 23/08/2022

- Ajout de la gestion des groupes
- Amélioration du support du multi transmitter

# 09/06/2022

- Suppression du refresh automatique des informations toute les heures pour limiter le nombre d'appels à Ajax et prevenir du dépassement de quota

# 21/02/2021

- Correction d'un bug avec le protocole SIA

# 05/01/2021

- Correction d'un soucis pour Socket

# 04/01/2022

- Optimisation de l'installation des dépendances
- Correction de la gestion des couleurs de l'équipements
- Ajout du Dual Curtain Outdoor
- Ajout Wall Switch

# 11/12/2021

- Gestion de la couleur des modules pour afficher la bonne image (necessite de refaire une synchronisation)
- Correction d'un soucis sur les entrées externe des DoorProtect (une supression des équipements et resynchronisation est necessaire)
- Correction d'un soucis sur le démon SIA
- Mise à jour de la documentation

# 02/12/2021

- Ajout des commandes on/off pour les relais
- Ajout d'un démon SIA pour la recuperation local de certaine informations (bien lire la documentation pour la configuration)
- Ajout d'équipements compatibles

# 19/08/2021

- Decalage aléatoire du cron de refresh pour essayer de corriger le soucis "You have exceeded the limit in 100 requests per minute"

