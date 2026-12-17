# Plugin UniFi Protect

Jeedom se connecte directement à la console UniFi Protect via son [API d’intégration officielle](https://developer.ui.com/protect). Le plugin découvre le NVR, les caméras et les carillons. Il reçoit les événements des caméras par WebSocket et actualise l’état des équipements par HTTPS.

## Mise à jour depuis l’ancienne version

L’utilisateur et le mot de passe enregistrés dans le plugin sont supprimés à la mise à jour. Préparez une clé API et vérifiez les scénarios qui utilisent les commandes retirées avant de lancer la recherche des équipements. Les équipements existants ne sont migrés que par cette recherche lancée manuellement : la synchronisation automatique quotidienne crée les nouveaux équipements mais ne modifie pas ceux de l’ancienne version.

Lors de la découverte, Jeedom réutilise les équipements existants et conserve les identifiants des commandes compatibles. Les commandes suivantes ne sont plus disponibles dans l’API officielle vérifiée avec Protect 7.4.119 et sont retirées des profils.

- **Caméras** — état d’enregistrement, lecture et changement du mode d’enregistrement, score du dernier événement et dernière communication avec Protect.
- **Carillons** — dernière communication avec Protect.
- **NVR** — durée de fonctionnement, dernière communication, état SSH, code erreur et mesures du processeur, de la mémoire et du stockage.

Le réglage des notifications par utilisateur n’est plus disponible.

## Configuration

1. Sur la console UniFi, ouvrez **Protect → Intégrations** ou **Paramètres → Control Plane → Intégrations** selon la version. Créez une clé API ayant accès à Protect et copiez-la.
2. Dans la configuration du plugin, saisissez l’adresse IP locale ou le nom d’hôte de la console, le port HTTPS (443 par défaut) et la clé API.
3. Enregistrez, cliquez sur **Rechercher les équipements UniFi Protect**, puis redémarrez le démon du plugin. Une modification ultérieure de l’adresse ou de la clé API est prise en compte par le démon sans redémarrage.
4. Si nécessaire, ajustez la **fréquence de rafraîchissement** des états (3 secondes par défaut). Le flux d’événements est indépendant de cet intervalle.

## Informations disponibles

- **NVR** — accessibilité de l’API et version de Protect.
- **Caméras et carillons** — état de connexion. Le modèle et l’adresse MAC sont affichés lorsqu’ils sont fournis par la console.
- **Plugin Caméra** — si ce plugin est installé, les caméras sont créées automatiquement et les instantanés JPEG sont accessibles depuis Jeedom.

## Événements en direct

Le démon reçoit les nouveaux événements, leur date, le dernier mouvement et la dernière sonnerie. Lors d’une détection intelligente de zone, la commande **Événement** reprend le premier type détecté, par exemple `person` ou `vehicle`. La commande de sonnerie est visible par défaut sur les modèles de sonnette reconnus.

La connexion WebSocket est locale. Après une interruption, le démon se reconnecte automatiquement. Les événements survenus pendant la coupure ne sont pas récupérés. Un rafraîchissement manuel actualise uniquement les états.
