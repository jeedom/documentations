# Ajax Système

## Configuration

>**IMPORTANT**
>

Pour avoir une remontée en temps réel il faut ABSOLUMENT que votre Jeedom soit accessible de l'extérieure (URL d'accès externe utilisée) en HTTPS avec un certificat valide

La configuration du plugin est très simple et se déroule en 2 étapes : 

- mise en place du lien entre votre jeedom et votre alarme,
- ajout d'un partage par mail pour la remontée des événements.

>**IMPORTANT**
>
>Un point important, Ajax ne remonte pas d'alerte globale lors d'un déclenchement d'alarme mais remonte le statut sur le détecteur qui a déclenché l'alarme (commande événements).

## Compatibilité

Vous pouvez trouver [ici](https://compatibility.jeedom.com/index.php?v=d&p=home&plugin=ajaxSystem) la liste des modules compatibles avec le plugin.

### Configuration du lien 

Pour la mise en place du lien entre votre Jeedom et votre alarme Ajax, il faut aller dans "Plugin" -> "Gestion de plugin" -> "Ajax System" puis cliquer sur "Se connecter", là vous rentrez vos identifiants Ajax et cliquez sur "Valider".

>**IMPORTANT**
>
>Si vous avez un compte pro il ne faut surtout pas l'utiliser la, il faut absolument utiliser un compte utilisateur simple.

>**NOTE**
>
> Jeedom ne sauvegarde absolument pas vos identifiants Ajax : le mot de passe n'est jamais transmis en clair (seule son empreinte SHA-256 est envoyée, comme l'exige Ajax) et les identifiants sont juste utilisés pour la première requête à Ajax et avoir les jetons d'accès (_access token_) et de rafraîchissement (_refresh token_). Le refresh token permet de récupérer un nouveau token d'accès qui a une durée de vie de quelques heures seulement.

>**NOTE**
>
> Une fois le lien fait, toutes les requêtes passent par notre cloud Jeedom mais à aucun moment le cloud ne stocke votre token d'accès, il n'est donc pas possible avec seulement le cloud jeedom d'agir sur votre alarme. Pour toute action, sur celle-ci il faut absolument la combinaison du token d'accès de votre Jeedom et d'une clef connue uniquement de notre cloud.

### Double authentification (2FA)

Si la double authentification est activée sur votre compte Ajax, renseignez en plus le champ **Code 2FA** de la fenêtre de connexion avec le code à 6 chiffres affiché par votre application d'authentification (Google Authenticator, Authy…). Saisissez-le en dernier : il change toutes les 30 secondes.

Le code n'est utilisé qu'une seule fois, au moment de la connexion. Il n'est pas conservé : Jeedom fonctionne ensuite avec le jeton de rafraîchissement fourni par Ajax. Vous n'aurez à saisir un nouveau code que si vous devez reconnecter le plugin.

### Durée de la connexion

Ajax limite la durée de chaque connexion, à partir du moment où vous cliquez sur "Se connecter" :

- **sans double authentification : 7 jours**,
- **avec double authentification (code 2FA saisi à la connexion) : 1 an**.

Jeedom ne conserve pas votre mot de passe Ajax et ne peut donc pas se reconnecter tout seul. À l'expiration, un message apparaît dans le centre de messages de Jeedom : il suffit de refaire "Se connecter" dans la configuration du plugin. Nous recommandons donc d'activer la double authentification sur le compte Ajax utilisé par Jeedom.

>**CONSEIL**
>
>Vous pouvez aussi créer dans l'application Ajax un utilisateur dédié à Jeedom (compte utilisateur simple, droits limités au strict nécessaire) et l'utiliser pour connecter le plugin. Vous gardez ainsi votre compte principal séparé de Jeedom.

>**IMPORTANT**
>
>Après plusieurs tentatives de connexion échouées, Ajax bloque temporairement le compte. Dans ce cas, patientez quelques minutes avant de réessayer.

### Configuration de la remontée d'événements

Il faut depuis l'application Ajax :

- aller sur le hub puis
- dans paramètres (petite roue crantée en haut à droite) aller sur utilisateur et
- là rajouter l'utilisateur : `ajax@jeedom.com`.

>**NOTE**
>
>L'invitation reste et restera toujours en attente c'est normal.

## Équipement 

Une fois la configuration sur "Plugin" -> "Gestion de plugin" -> "Ajax System", il vous suffit de faire synchroniser, Jeedom va automatiquement créer tous les équipements Ajax reliés à votre compte Ajax. 

La synchronisation s'exécute en tâche de fond : la page se recharge à la fin. Le cloud Jeedom limite le nombre de requêtes par minute ; sur une grosse installation, la synchronisation peut atteindre cette limite. Elle attend alors 60 secondes avant de continuer et peut donc prendre quelques minutes. Si vous quittez la page, elle se poursuit et une éventuelle erreur apparaît dans le centre de messages et le log `ajaxSystem`.

### Détecteur de mouvement

Petite spécificité pour le détecteur de mouvement, celui-ci ne remonte pas la détection de mouvement en permanence. En effet il ne le remonte que lorsque l'alarme est active et par la commande Événement.

### Détecteur d'ouverture

Pour lui pas de soucis, vous avez l'état en temps réel de l'information de fenêtre/porte ouverte/fermée.
