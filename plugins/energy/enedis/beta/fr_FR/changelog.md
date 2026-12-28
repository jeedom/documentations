# Changelog Enedis

>**IMPORTANT**
>
>S'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte.

# 28/12/2026

- Reprogrammation automatique des requêtes en cas de dépassement du quota Enedis

# 11/12/2026

- Utilisation de la session du Core pour les requêtes Enedis via le Cloud Jeedom

# 29/10/2026

- Récupération des mesures via la nouvelle API Mesures V2 d'Enedis, en remplacement de l'ancienne dont l'arrêt est annoncé

# 26/10/2026

- Jeedom 4.4 minimum requis
- Le template de widget s'active ou se désactive désormais depuis la case **Template de widget** de la configuration avancée de l'équipement (onglet **Informations**)
- Ajout d'un champ **Description du compteur** sur la page de l'équipement
- L'ajout d'historiques des données jour, mois, année et puissance max se fait désormais par année entière, pour des cumuls mensuels et annuels justes
- Correction des cumuls mensuels et annuels lorsqu'Enedis ne fournit pas la donnée du 1er du mois
- Correction des dates affichées dans les logs lors de la récupération des données horaires
- Les historiques jour, mois, année et puissance max déjà enregistrés sont désormais corrigés lorsqu'une donnée Enedis arrive en retard ou est modifiée

# 06/11/2023

- passage en version stable

# 04/10/2023

- Mise à jour des appels pour être compatibles avec l'api V5 Enedis Data-Connect

# 24/10/2022

- Ajout d'une option pour désactiver les données horaires
- Suppression des dépendances déjà nécessaires pour le core
- Les paramètres de couleur du template de widget sont dorénavant dans la configuration de l'équipement, onglet Affichage section Widget

# 23/10/2022

- passage en version stable

# 18/10/2022

- Mise à jour de la liste des commandes pour Jeedom v4.3

# 15/08/2022

- Correction d'un bug d'affichage des données de production en cas de plusieurs widgets sur la page

# 02/08/2022

- Optimisation des appels aux serveurs Enedis

# 24/01/2022

- Suppression de la commande "Production Puissance Max"

# 05/01/2022

- Correction d'un bug sur la collecte des données le 1er janvier
- Ajout d'un voyant sur le widget pour savoir si les données sont à jour *(vert = OK, rouge = KO, orange = certaines données KO)*

# 03/06/2021

- Correction pour éviter que l'auto-programmation soit stoppée dans de rares cas

# 18/05/2021

- Mise en place d'un système d'auto-programmation
- Possibilité d'intégrer des historiques à la demande
- Meilleurs traitements et intégrations des données
- Réorganisation des paramètres de configuration, des fichiers et de la documentation

# 18/02/2021

- Ajout de la gestion des dépendances afin de confirmer la présence de `php-mbstring` absent sur certaines installations
- Nouvelle icône du plugin plus en accord avec les prérogatives Enedis

# 01/02/2021

- Réécriture complète du plugin qui utilise désormais l'api Enedis Data-Connect
- Ajout de la commande **Puissance Max/jour**
- Possibilité de récupérer la consommation, la production ou les 2 mesures en même temps
- Génération automatique des historiques sur les 3 dernières années lors de la création des commandes
- Réécriture des templates de widgets dashboard & mobile
- Ajout de la possibilité de choisir la couleur de fond du template de widget *(ou transparent)*
- Réécriture de la documentation

# 10/09/2020

- Correction d'un bug d'affichage en vue mobile sans le template de widget.

# 06/09/2020

- Ajout du template pour version dashboard.
- Ajout du template pour version mobile.
- Optimisation du nombre d'appels aux serveurs Enedis.

# 21/08/2020

- Récupération des informations à une minute aléatoire afin de ne pas surcharger les serveurs Enedis.

# 17/08/2020

- Passage en stable.

# 12/08/2020

- Mise à disposition du plugin en version beta.
