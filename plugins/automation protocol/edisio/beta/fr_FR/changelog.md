# Changelog Edisio

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# 14/12/2026

- Démarrage du démon : courte pause (50 ms) entre l'envoi des identifiants des modules

# 11/12/2026

- Les équipements ne sont plus sauvegardés chaque nuit si leur type de pile n'a pas changé
- Mise à jour du plugin : les équipements sans modèle connu sont ignorés (plus de warnings PHP)
- Affichage d'un équipement : seul le dossier de son modèle est parcouru pour lister les images
- Envoi au démon : les erreurs (démon arrêté) sont désormais indiquées dans les logs du plugin
- Démon : nettoyage du code (sans changement de fonctionnement)
- Un module refusé (banni ou incomplet) n'interrompt plus le traitement des autres modules reçus en même temps
- Correction de l'image des équipements sans image choisie et des images de la fenêtre Santé

# 21/03/2025

- Correction d'un bug dans le démon (`AttributeError: 'dict' object has no attribute 'has_key'`)

# 02/02/2025

- Correction d'une fuite mémmoire sous Debian 11
- Compatibilité Debian 12
- Correction de bugs mineurs
- Version minimum Jeedom 4.4
- Version minimum Debian 11

# 06/08/2020

- Correction de bugs

# 10/01/2020

- Correction d'un soucis sur l'affichage des images et de modeles

# 11/09/2019

- Adaptation pour jeedom v4

# 13/08/2019

- Support de PHP 7.3

# 15/01/2018

- Correction d'une erreur 500 lors de la remonté de valeur de batterie

# 18/10/2018

- Correction d'un bug si le niveau de log est sur aucun
- Suppression des boutons supprimer/sauvegarder en double
