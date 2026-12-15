# Changelog SMS

>**IMPORTANT**
>
>Pour rappel s'il n'y a pas d'information sur la mise à jour, c'est que celle-ci concerne uniquement de la mise à jour de documentation, de traduction ou de texte

## 11/12/2026

- Le code PIN et la clé API n'apparaissent plus dans les logs au démarrage du démon
- Correction du découpage des SMS contenant des caractères accentués (UTF-8)
- Support des emojis et caractères spéciaux dans les SMS envoyés
- Les accusés de réception ne sont plus demandés (corrige une erreur sur certains modems, ex. SIM7600)
- Une valeur invalide dans **Nombre de caractères maximum par SMS** n'empêche plus l'envoi (140 est utilisé)
- Le démon ne lit plus qu'une fois par cycle la force du signal du modem
- Modems sans mémoire interne (`ME`) : l'erreur `CMS 321` au démarrage n'est plus affichée comme une erreur
- **Sécurité** : les numéros autorisés sont désormais comparés exactement (un numéro qui contenait une partie d'un numéro autorisé pouvait utiliser les interactions). Les numéros au format international (`+33…`), avec `00`, avec espaces, ou au format national (`06…`, `0470…`) restent reconnus
- Les SMS d'expéditeurs non numériques (opérateur, services) ne peuvent jamais déclencher d'interaction ; si **Autoriser les messages de numéros inconnus** est activé, ils sont maintenant transmis aux commandes **Message** et **Expéditeur**
- **Sécurité** : les paramètres de lancement du démon sont vérifiés et échappés ; le port du modem n'est plus ouvert à tous les utilisateurs (`chmod 777`)
- Les espaces et séparateurs saisis dans le code PIN et la passerelle SMS (SMSC) sont ignorés

## 08/09/2024

- Fix sur la réception des SMS

## 31/08/2024

- Compatibilité Debian 12
- Version minimum jeedom requise: 4.4.8

# 10/01/2024

- Ajout d'une nouvelle commande **Envoyer message à** permettant d'envoyer un sms à un numéro personnalisé sans devoir créer la commande du contact. Cela permet d'envoyer un sms à un numéro obtenu via une commande info d'un autre équipement sous Jeedom par exemple. Attention, aucune vérification du numéro n'est effectuée, il faut fournir les numéros au format international.
- Désactivation du flow control lors de la connexion au modem pour éviter des problèmes avec certains modem (par exemple modem lixee)
- Ajout de deux nouvelles options: **Autoriser les messages de numéros inconnus** & **Ajouter automatiquement les numéros inconnus**; voir documentation.
- Fix un problème avec certaines clés gsm renvoyant des caractères incorrectes lors du démarrage du démon.

# 18/10/2022

- Mise à jour liste des commandes pour Jeedom v4.3

# 20/07/2022

- Migration démon en python3

# 17/11/2020

- Optimisations générales
- Nouvelle présentation de la liste des objets
- Ajout du tag "Compatibilité V4"

# 25/09/2019

- Passage à l'interface jeedom v4

# 11/08/2019

- Prise en charge de PHP 7.3

# 18/10/2018

- Amélioration de la vérification du numéro d'expéditeur
- Correction d'un bug si le niveau de log est sur aucun

# 26/04/2018

- Mise à jour de la documentation

# 25/04/2018

- Correction du lien de la documentation
