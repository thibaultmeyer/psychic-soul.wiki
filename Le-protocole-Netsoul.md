## A propos du protocole
Le protocole de communication Netsoul est basé sur un format texte. Toutes les commandes envoyées ou reçues sont terminées par un simple saut à la ligne (\n). De plus, les différents arguments d’une commande sont obligatoirement séparés par un espace.

## Authentification

Dès la connexion établie, le serveur doit envoyer une chaine de caractères respectant le format suivant :

    salut <fd_client> <hash_md5_aleatoire> <ip_du_client> <port_du_client> <timestamp>

Ces informations sont à conserver uniquement dans le cadre de l'authentification via la méthode basique (MD5).


#### Choix de l’agent
Le client doit initier une procédure d’authentification à l’aide de la commande `auth_ag` en spécifiant le type de l’agent d’authentification voulu : interne au PIE ou externe.

    auth_ag <user|ext_user> none none

Les deuxième et troisième paramètres sont ignorés par le serveur mais le protocole impose que la commande `auth_ag` soit utilisée avec 3 paramètres.

Suivant la valeur choisie pour le premier paramètre, certaines commandes à envoyer au serveur ne seront pas préfixées de la même manière.

| Val. du 1er paramètre | Préfix |
|-----------------------|--------|
| user | cmd |
| ext_user | user_cmd |

_[Update 14-02-2015]_ Il semblerait que la valeur "user" du premier paramètre ne soit plus disponible sur le serveur officiel.


#### Utilisation de la méthode basique (MD5)
.
