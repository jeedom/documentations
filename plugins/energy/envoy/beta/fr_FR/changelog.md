# Changelog Enphase Envoy

- Correction des énergies du jour et des sept derniers jours lorsque la passerelle renvoie des cumuls incohérents, notamment avec les firmwares D8.3.
- Correction de la consommation nette sur sept jours et du calcul des imports et exports entre deux collectes.
- Rétablissement de la session locale avant de renouveler le jeton Enphase et suppression des données d'authentification des journaux de débogage.
- Mise à jour de la configuration et de la documentation pour les passerelles V7 et suivantes.
- Support des images d'équipement personnalisées (Jeedom 4.5)
- Gestion du cookie de connexion pour les passerelles qui le demandent.

# 25/08/2024

- Mise a jour de la documentation
- Amélioration du renouvellement du token

# 08/01/2024

- Préparation pour jeedom 4.4

# 12/07/2023

- Meilleure gestion des erreurs avec le firmware v7
- Ajout d'un systeme automatique de récuperation de token pour les firmware en v7

# 07/07/2023

- Ajout de la compatibilité avec les firmwares V7

  >**IMPORTANT**
  > Il faut relancer une synchronisation depuis la page du plugin sinon vous aurez des erreurs et rien ne va marcher

# 05/05/2020

- Passage du timeout à 10s

# 26/04/2020

- Version initiale
