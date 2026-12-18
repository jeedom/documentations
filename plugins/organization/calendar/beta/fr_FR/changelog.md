# Changelog Agenda

>**IMPORTANT**
>
>S'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.

# 18/12/2026

- Correction des dates de l'onglet Programmation qui apparaissaient vides (jj/mm/aaaa --:--) à la modification d'un évènement sur mobile ou tablette.
- Le log Debug détaille les actions de début et de fin de chaque évènement et leur transmission au Core.
- Les erreurs interceptées pendant le traitement d'un évènement apparaissent dans le log Agenda.

# 11/12/2026

- Amélioration des performances : le calcul des occurrences est limité à la plage demandée
- Correction des jours fériés au-delà de l'année suivante
- Correction de warnings PHP 8
- Correction d'un décalage d'une heure possible sur les répétitions horaires après le passage à l'heure d'été

# 12/08/2026

- Correction de 2 erreurs fatales pouvant apparaître lors de la restauration d'une sauvegarde
- Nouvelle méthode de traduction de la documentation et du changelog

# 09/06/2026

- Mise à jour de la librairie `fullcalendar` de 6.1.9 vers 6.1.20

# 08/06/2026

- Remplacement de jQuery par du JavaScript natif dans les vues bureau
- Blocage et confirmation de fermeture de la fenêtre d'édition d'un évènement en cours de modification
- Correction de plusieurs anomalies d'affichage dans la liste des évènements
- Prise en charge des traductions sur le widget
- Version minimale du core Jeedom requise : 4.4.12

# 26/08/2024

- Correction d'un bug sur la répetition d'un evenement toute les heures
- Support des images d'équipement personnalisées (Jeedom 4.5)

# 23/01/2024

- Correction d'un bug sur la suppression d'une occurrence d'un événement récurent

# 08/01/2024

- Préparation pour jeedom 4.4
- Les utilisateurs avec des droits limités peuvent maintenant faire des modifications depuis le widget

# 01/12/2023

- Optimisation du calcul des occurrences **Inclure/Exclure par date**

# 27/11/2023

- Mise à jour de la librairie `fullcalendar` de 6.0.1 vers 6.1.9
- Ajout d'une vue **Année**
- La vue sélectionnée est enregistrée lors de la sauvegarde de l'équipement

# 17/03/2023

- Mise à disposition d'une api pour lister, ajouter, modifier et supprimer un évènement.

# 22/12/2022

- Mise à jour de la librairie `fullcalendar` de 3.10.5 vers 6.0.1
- Ajout d'une vue **Planning** listant tous les évènements de la semaine
- Version minimale du core Jeedom requise : 4.2

# 25/01/2022

- Correction d'un bug pouvant décaler les évènements répétés avec une date de début ou de fin entre 2h et 3h du matin
- Optimisations V4.2

# 02/12/2021

- Correction de bugs
- Preparation pour Jeedom 4.2
- Passage en version stable

# 08/11/2021

- Possibilité d'inclure/exclure des dates en fonction de l'ensemble des évènements d'un agenda

# 21/10/2021

- Ajout de la disposition des équipements en mode tableau

# 11/12/2020

- Mise à jour de la librairie d'affichage de l'agenda *(corrige un bug d'affichage en mode semaine)*

# 07/12/2020

- Correction d'un bug sur la couleur des événements dans l'agenda en V4

# 29/10/2020

- Correction d'un bug sur les répétitions annuelles et les OS 32bits

# 20/03/2020

- Correction de bug en espagnol

# 15/11/2019

- Correction de bugs

# 23/10/2019

- Amélioration du widget

# 14/10/2019

- Amélioration de l'interface

# 03/06/2019

- Correction de bugs

# 13/05/2019

- Correction de bugs

# 09/05/2019

- Correction de bugs

# 28/04/2019

- Correction de bugs

# 08/04/2019

- Correction de bugs
- Amélioration de l'interface

# 18/03/2019

- Lors de la suppression d'un évènement les actions de fin ne sont plus exécutées
- Amélioration de l'interface
- Correction de bugs

# 08/01/2018

- Correction d'un bug lors de l'inclusion/exclusion de dates si celles-ci sont exclues/inclues

# 14/10/2018

- Correction de bug sur les événements non répétés

# 12/10/2018

- Ajout d'une reprogrammation de tous événements tous les jours à 00h00

# 16/10/2018

- Correction mineure de l'interface
- Ajout de commande pour l'inclusion/exclusion de date depuis les scénarios

# 15/10/2018

- Correction d'un bug sur l'inclusion de date

# 29/03/2018

- Correction d'un bug sur le "jusqu'à" si la répétition n'est pas une répétition simple

# 26/03/2018

- Correction d'un bug sur les images de la page de configuration
- Correction d'un bug lors du calcul de la récurrence des événements si aucune borne n'est définie.

# 02/03/2018

- Si un événement est en cours lors de la réactivation de l'agenda, les actions de début sont lancées

# 27/02/2018

- Suppression des commandes d'activation/désactivation *(pour désactiver un agenda depuis un scénario il faut maintenant utiliser la fonction de désactivation d'équipement)*
