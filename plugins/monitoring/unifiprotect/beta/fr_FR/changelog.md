# Changelog Ubiquiti Unifi protect

# Changelog Caméra

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

# 17/12/2026

- La connexion à UniFi Protect utilise désormais une clé API. Renseignez-la avant de relancer la recherche des équipements.
- Les mouvements, sonneries et détections sont reçus en direct. Après une coupure, la connexion reprend automatiquement sans rattrapage.
- L’option « Désactiver les événements en direct » est supprimée : les événements passent par l’abonnement officiel de Protect et sont toujours actifs.
- Une détection intelligente de zone indique le type détecté (`person`, `vehicle`…) même lorsque Protect ne le transmet qu’après le début de l’événement.
- Les modèles, les illustrations disponibles et les identifiants des commandes compatibles sont conservés.
- Les équipements existants ne sont migrés que lorsque vous lancez vous-même la recherche des équipements, jamais par la synchronisation automatique quotidienne. Vérifiez vos scénarios avant de la lancer. Les commandes de mode et d’état d’enregistrement, de score, de dernière communication et de télémétrie NVR ne sont plus disponibles.

# 16/12/2026

- Correction de la perte de connexion à Unifi Protect toutes les ~4 h : la session est de nouveau renouvelée à chaque expiration, et pas seulement la première fois ([#16](https://github.com/jeedom/plugin-unifiprotect/issues/16))
- En cas d'erreur de récupération des informations, le code HTTP est affiché dans le log et une nouvelle session est ouverte au prochain rafraîchissement

# 24/08/2026

- Ajout de nouvelles cameras

# 29/07/2026

- Ajout de la possibilité de modifier le **mode d'enregistrement** sur les caméras G4 & G5, les valeurs suivantes sont possibles si supporté par votre installation: *Toujours*, *Jamais*, *Planification*, *Détections*, *Adaptatif*; voir documentation Ubiquiti pour les détails. Si vous avez d'autres modèles de caméras compatibles, faites un retour.
- Correction d'un bug lors de la sauvegarde d'un équipement
- Revue de la page de configuration du plugin

# 29/06/2026

- Ajout du support de UCG Max
- Ajout du support de la G5 Turret Ultra
- Correction : la configuration affichait le port par défaut ´443´, mais utilisait en réalité le port ´8443´. Avec Protect 7.1, c’est bien le port ´443´ qui doit être utilisé. Vérifiez donc la configuration du plugin et forcez le port ´8443´ si votre installation l’exige.
- Corrections & optimisations mineures
- Revues des traductions automatiques

# 28/09/2024

- Support d'Unifi protect 4.1 et 5.0

# 05/08/2024

- Ajout du support de UVC G4 Doorbell Pro PoE et UP Chime PoE

# 15/01/2024

- Préparation pour Jeedom 4.4

# 05/06/2023

- Ajout UDM PRO SE
- Ajout UVC G5 Pro

# 26/04/2023

- Support de unifios 2.3.10
- Ajout du site (pour UDM PRO SE)

# 11/12/2021

- Support de nouvelles cameras
