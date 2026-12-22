# Supervision Jeedom — Saint-Paër

Dashboard statique à fichier unique : `index.html` (CSS, JavaScript, configuration et logo intégrés).

## Déploiement Coolify
1. Déposer ce répertoire dans un dépôt Git et créer une ressource **Dockerfile** dans Coolify.
2. Définir le port conteneur `80`, puis déployer. Aucun build frontend ni dépendance n’est requis.
3. Le paramétrage Excel est incorporé dans `CONFIG` du script. Le mode démonstration s’active automatiquement si toutes les clés API sont vides. Actualisation : 5 min; délai par requête : 10 s; seuil d’alerte silence : 3 h.

## Sécurité et CORS
Les clés intégrées à l’HTML sont visibles dans le navigateur et dans le dépôt : ne pas exposer cette configuration publiquement. Pour la production, migrer les secrets dans des variables d’environnement d’un proxy/backend, protéger le dépôt et faire transiter les appels Jeedom par ce proxy. Un appel navigateur direct vers une autre origine exige que la box / reverse proxy autorise CORS pour le domaine du dashboard; sans cela, le navigateur masque la cause exacte et l’interface signale « Réseau ou blocage CORS ». HTTP est passé en HTTPS lorsque le dashboard est servi en HTTPS; un proxy HTTPS est préférable. Ne pas activer `Access-Control-Allow-Origin: *` avec des clés API.

## Paramétrage
Modifier l’objet central `CONFIG` en haut du script de `index.html`. Les ID absents sont `null`. Le classeur fourni ne contient pas de commande RSSI. Une modification de configuration côté navigateur n’est pas un mécanisme de gestion des secrets.
