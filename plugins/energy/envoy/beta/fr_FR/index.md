# Enphase Envoy

Le plugin lit les mesures photovoltaïques sur le réseau local de la passerelle Enphase Envoy ou IQ Gateway. Les informations disponibles dépendent des micro-onduleurs, des pinces de mesure et des batteries installés.

## Configuration

1. Dans la configuration du plugin, indiquez l'adresse IP locale de la passerelle. Réservez cette adresse dans votre routeur pour éviter qu'elle change.
2. Choisissez le mode de connexion correspondant au **firmware de la passerelle**.
3. Enregistrez la configuration, puis ouvrez le plugin et cliquez sur **Synchronisation**. Jeedom crée l'équipement **Global** et les équipements individuels détectés.

### À partir de la V7, y compris la V8

La passerelle utilise un jeton JWT pour les échanges locaux en HTTPS. Deux modes sont possibles.

- **Renouvellement automatique** — Renseignez le nom d'utilisateur Enphase, le mot de passe du compte et le numéro de série de la passerelle. À la première configuration, laissez le champ **Jeton JWT** vide. Jeedom contacte les serveurs Enphase pour obtenir ou renouveler le jeton.
- **Jeton manuel** — Sur le [portail Enphase](https://entrez.enphaseenergy.com/), connectez-vous et générez un jeton pour la passerelle concernée. Copiez le jeton seul dans **Jeton JWT**. Laissez les trois champs Enphase vides. À expiration, remplacez le jeton puis enregistrez la configuration.

Si la passerelle refuse l'accès (erreur 401), Jeedom tente d'abord de rétablir la session locale avec le jeton existant. Si le jeton est refusé, le renouvellement automatique nécessite les trois champs Enphase et une connexion Internet. En cas de refus du compte ou d'authentification supplémentaire, utilisez un jeton manuel. Gardez le jeton, les cookies et les identifiants confidentiels.

### Avant la V7

Renseignez le nom d'utilisateur local de la passerelle (par défaut `envoy`) et son mot de passe local (par défaut les six derniers caractères du numéro de série). Laissez les champs réservés aux versions V7 et suivantes vides.

## Équipement Global

Jeedom interroge la passerelle chaque minute. Les puissances instantanées sont exprimées en watts (W) et les énergies en wattheures (Wh).

| Mesure | Commandes disponibles selon l'installation |
| --- | --- |
| Production solaire | Puissance instantanée, énergie du jour, des sept derniers jours et depuis la mise en service |
| Consommation totale du logement | Puissance instantanée et énergies sur les mêmes périodes |
| Consommation nette | Puissance et énergies tenant compte des échanges avec le réseau. Une valeur négative correspond à un surplus injecté |
| Import et export | Énergie soutirée et énergie injectée depuis minuit |
| Micro-onduleurs | Nombre de micro-onduleurs actifs |
| Batteries | Nombre, état, puissance et niveau de charge en % |

### Énergies du jour et des sept derniers jours

Certains firmwares, notamment D8.3.5528 et D8.3.6022, peuvent renvoyer le cumul depuis la mise en service à la place des énergies du jour et des sept derniers jours. Cette anomalie peut survenir alors que les puissances continuent de varier.

Le plugin conserve les valeurs cohérentes. Lorsqu'il détecte une anomalie, il privilégie la différence entre les index d'un même compteur physique. À défaut, il utilise les cumuls historisés par Jeedom. Les références sont prises à minuit dans le fuseau horaire de Jeedom. Les sept derniers jours comprennent la journée en cours et les six journées précédentes.

Par exemple, pour une production cumulée de 15 622 358 Wh à midi et de 15 620 358 Wh à minuit, la production du jour vaut 2 000 Wh.

- Conservez l'historisation des commandes **Production depuis le début**, **Conso totale depuis le début** et **Conso nette depuis le début** pendant au moins sept jours. Le lissage des archives peut réduire la précision des calculs.
- Après une première installation, une coupure prolongée ou une remise à zéro, une référence peut manquer. Dans ce cas, Jeedom conserve la dernière valeur connue de la commande concernée. Vérifiez sa date de collecte. La prochaine référence quotidienne est prise près de minuit. Il faut jusqu'à sept jours pour disposer de toutes les références.
- Quand les index séparés du réseau sont disponibles avec leur référence, le plugin peut mesurer directement les imports et exports du jour. Sinon il les estime à partir de la puissance nette. Une interruption de collecte de plus de cinq minutes est exclue de cette estimation.

**Après la mise à jour**, les commandes existantes conservent leurs identifiants. Les scénarios, virtuels et tableaux de bord restent reliés aux mêmes commandes. Les anciennes valeurs erronées déjà enregistrées dans Jeedom ou dans un autre plugin ne sont pas modifiées.

## Équipements individuels

La puissance et la puissance maximale des micro-onduleurs sont actualisées chaque minute. L'inventaire est interrogé toutes les 30 minutes pour les états de production, de communication et de provisionnement. Pour les batteries compatibles, il fournit aussi le niveau de charge et la température maximale des cellules en °C.

## Diagnostic

- **Aucune mesure** — Vérifiez l'adresse IP, l'accès local depuis Jeedom et le mode de connexion. Lancez une synchronisation si les équipements n'ont pas encore été créés.
- **Seule la production remonte** — Vérifiez la présence et l'activation des pinces de consommation sur la passerelle. Une installation sans ces mesures ne permet pas de calculer la consommation du logement.
- **Les énergies semblent incohérentes** — Comparez les cumuls et leurs historiques autour de minuit. Vérifiez le fuseau horaire de Jeedom et la date de collecte des commandes. Pour un signalement, indiquez le firmware, le modèle, le type de mesure (consommation totale ou nette) et la présence éventuelle de batteries. Masquez les numéros de série et les informations de connexion dans les extraits de journal.
