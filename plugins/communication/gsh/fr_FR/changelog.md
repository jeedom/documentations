# Changelog Google Smarthome

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# 15/12/2026

- Mise à jour de la librairie JWT (correctif de sécurité)
- Compatibilité avec la nouvelle API du Market pour la configuration de Google Home
- Authentification sécurisée auprès du Cloud Jeedom via la session du Core

# 24/08/2026

- Mise a jour des traductions
- Correction de bugs

# 11/06/2025

- Ajout du type décodeur
- Ajout de la prise en compte des différents modes sur un équipement de type Thermostat
- Correction de bug pour PHP8
- Correction de la gestion du MFA

# 06/11/2024

- Correction de bug pour PHP8
- Meilleure gestion des modes

# 24/10/2024

- Correction d'un bug sur les équipements de type mode
- Correction sur les équipements de type Thermostat
- Correction d'un bug sur la remonté de valeur d'humidité

# 11/08/2024

- Support des toggles

# 09/05/2024

- Correction de bugs

# 29/04/2024

- Correction d'un bug avec Jeedom 4.4
- Version uniquement compatible avec Jeedom 4.4 ou plus

# 03/01/2024

- Préparation pour jeedom 4.4
- Amélioration du support des lumieres
- Correction de bugs
- Affichage des équipements actifs seulement

# 14/10/2023

- Ajout du type Barre de son
- Correction d'un bug sur l'authentification en mode standalone (merci @bad)
- Amélioration de la gestion des température de couleur (merci @apern)
- Correction de bugs

# 12/09/2022

- Correction d'un bug sur le retour d'information des Sensors (attention toujours pas d'affichage dans Google Home ou de retour vocal, il faut attendre que Google finisse l'implementation)
- Ajout du gestion du mode Eco pour les thermostat, merci @Corentin3011

# 02/06/2022

- Optimisation du processus de rotation de la clef api

# 17/05/2022

- Mise à jour de la doc

# 12/05/2022

- Meilleur gestion des graphique de lien lorsqu'un équipement/commande/scénario est utilisé dans Google Smarthome
- Mise à jour de la doc

# 27/09/2021

- Possibilité d'interdir toute requete de Google en fonction d'une condition
- Possibilité de ne pas avoir de code lors d'une demande de déverouillage d'une serrure

# 05/04/2021

- Passage a nodejs 14

# 02/03/2021

- Ajout de nouveay type d'équipement
- Possibilité d'activer la rotation automatique de la clef api
- Correction de bugs

# 25/09/2020

- Correction de bugs sur le retour d'activation de l'alarme

# 21/09/2020

- Amélioration du support des thermostats (ne venant pas du plugin thermostat)
- Amélioration de la fenetre de configuration des équipements Google Smarthome
- Correction de bugs

# 02/08/2020

- Correction de bugs

# 07/07/2020

>**IMPORTANT**
>
>Il faut ABSOLUMENT redemander une synchronisation des équipements et renvoyer la configuration au market depuis Jeedom pour que le plugin marche

>**IMPORTANT**
>
>Cette mise à jour est majeur et peux avoir des bugs malgrès les nombreux test effectués. Nous ferons tout pour les corriger le plus rapidement possible

- Refonte du plugin pour supporté plus de type (attention il peut y avoir des regressions non vues lors de la phase de test)
- Ajout de nombreux type
- Ajout de nombreuses actions/infos

# 25/05/2020

- Correction d'un soucis de retour si il y a un code pour la commande et que celui-ci est mauvais
- Ajout d'une option pour demander à google une confirmation lors d'une commande.
- Suppression d'un faux message d'erreur lors de la sauvegarde

# 15/05/2020

- Activation par défaut du local home execution

# 15/05/2020

- Passage sur les nouveaux serveurs (mise à jour obligatoire pour pouvoir ajouter/supprimer de nouveaux équipements)

# 07/05/2020

- Amélioration de l'installation des dependances

# 04/05/2020

- Optimisations

# 30/04/2020

- Correction d'un bug sur la synchronisation des équipements

# 29/04/2020

- Correction de bugs

# 28/04/2020

- Correction de bugs
- Optimisation diverse

# 23/01/2020

- Amélioration du support des thermostats (possibilité de choisir n'importe quelle commande chauf/froid/off)
- Support de la température de couleur
- Préparation du support de la synchronisation sans cache

# 11/12/2019

- Amélioration du support des ventilateur (on/off maintenant seulement)
- Ajout du support des hottes
- Mise à jour de la doc

# 15/10/2019

- Envoi automatique de la configuration au market lors de l'installation

# 26/08/2019

- Correction de bugs

# 23/08/2019

- Mise à jour de la doc

# 08/06/2019

- Mise à jour de la doc

# 03/06/2019

- Correction de bugs
- Mise à jour de la doc
- Ajout d'information sur le status de l'abonnement aux services vocaux

# 31/05/2019

- Mise à jour de la doc
- Correction de bugs
- Ajout de type
- Possibilité d'avoir les informations sur les type générique necessaire lors du click sur le label NOK
- IMPORTANT : a partir du 01/06/2019 les services vocaux deviennent payant, vous pouvez voir votre status sur votre page profils sur le market, onglet mes services

# 13/05/2019

- Mise à jour de la doc

# 09/05/2019

- Inversion de l'inversion des volets (pour s'accorder avec google)
- correction de bugs
- support de nouveau type d'équipements
- améliorations diverse

# 24/04/2019

- Correction de bugs

# 08/02/2019

- Support des modes sur l'alarme coté Jeedom (ne marche pas encore coté Google...)
- Ajout de l'inversion sur les volets et store
- Ajout des TV (nécessite jeedom 3.3.x ou plus)
- Ajout du control de volumes et commande media (stop,pause,lecture,suivant,précedent) pour le type enceinte (nécessite jeedom 3.3.x ou plus)
- Correction d'un soucis de non désactivation de la transmission lors de la désactivation d'un équipement

# 07/01/2018

- Mise à jour de la documentation
- Ajout d'une option pour inverser l'ouverture/fermeture des volets
- Ajout d'options pour le thermostat
- Support du report state
- Support d'une confirmation lors d'une action (attention le mode validation est bugué coté Google, le mode code marche)
- Ajout des capteurs (ne marche pas encore, aucune doc coté Google)
- Ajout des stores
- Ajout des fenêtres (ne marche pas encore, aucune doc coté Google)
- Ajout des portes (ne marche pas encore, aucune doc coté Google)

# 25/11/2018

- Mise à jour de la doc

# 04/10/2018

- Support des volets (attention c'est non officiel coté Google)

# 31/07/2018

- Correction de bugs

# 17/07/2018

- Mise à jour de la doc

# 10/07/2018

- Correction de bugs

# 06/07/2018

- Correction de bugs
