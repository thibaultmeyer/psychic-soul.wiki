## Sommaire
* [A propos du protocole](#a-propos-du-protocole)
* [Les commandes](#les-commandes)
  * [attach](#attach)
  * [exit](#exit)
  * [list_users](#list_users)
  * [msg_user](#msg_user)
  * [ping](#ping)
  * [state](#state)
  * [version](#version)
  * [watch_log_user](#watch_log_user)
  * [who](#who)
* [Les codes de statut](#les-codes-de-statut)
* [Les messages serveur](#les-messages-serveur)
  * [msg_user, new_mail et les autres notifications](#msg_user-new_mail-et-les-autres-notifications)
  * [ping](#ping-1)
  * [watch_log_user](#watch_log_user-1)
  * [who](#who-1)
* [Authentification](#authentification)
  * [Choix de l'agent](#choix-de-lagent)
  * [Utilisation de la méthode basique (MD5)](#utilisation-de-la-méthode-basique-md5)
  * [Utilisation de Kerberos](#utilisation-de-kerberos)


## A propos du protocole
Le protocole de communication Netsoul est basé sur un format texte. Toutes les commandes envoyées ou reçues sont terminées par un simple saut à la ligne (\n). De plus, les différents arguments d'une commande sont obligatoirement séparés par un espace.

Il existe deux façons d'identifier une session, soit par le nom d'utilisateur qui a permis de l'ouvrir, soit par son _file descriptor_. Dans le cas d'un _file descriptor_, la valeur devra être préfixée d'un double point (:). L'utilisation du _file descriptor_ est utile lors d'un envoi de messages à une session particulière et pas à toutes les sessions ouvertes, par exemple, par l'utilisateur login_n.

Certaines commandes acceptent également une liste d'identifiant, cette liste devra être placée entre accolades et ne devra contenir aucun espace. Une liste peut mélanger des noms d'utilisateur avec des _file descriptors_.

    {login_n}
    {login_n,login_b}
    {login_n,:40658}
    {:35687,:12345}

D'une manière générale, les commandes utilisateurs doivent être préfixées d'un _user_cmd_ quand on est à l'extérieur du PIE, et d'un _cmd_ quand on est à l'intérieur du PIE. Dans la liste des commandes disponibles ci-dessous, il sera précisé quand l'utilisation d'un préfixe est nécessaire.

## Les commandes
Pour les commandes relatives à l'authentification, reportez-vous au paragraphe [Authentification](#authentification).

#### attach
La commande `attach` permet aux utilisateurs externes de libérer l'accès à d'autres _daemons_ internes tels que les news ou l'accès à internet.

    attach

Le serveur enverra le code retour suivant :

    rep 002 -- cmd end


#### exit
Termine la session. Le serveur fermera automatiquement la connexion dès la réception de cette commande.

    exit

Il est également possible d'utiliser la commande `quit` qui donnera le même résultat.

#### list_users
Obtenir la liste des sessions connectées.

    list_users [<filtre>]
	
| Variable | Description |
|----------|-------------|
| filtre | (OPTIONNELLE) Filtrer les résultats via le nom d'utilisateur ou le _file descriptor_. L'utilisation d'une liste est possible |

Le serveur retournera les résultats de la commandes en suivant ce format :

    <file_descriptor> <login> <addresse_ip> <timestamp_conn> <timestamp_update> <niveau_confiance_client> <niveau_confiance_utilisateur> <système> <location> <groupe> <état>:<timestamp>

Dans tous les cas, le serveur enverra le code retour suivant :

    rep 002 -- cmd end

#### msg_user
Envoie un message à un ou plusieurs destinataires.

    <préfixe> msg_user <dest> <commande> <argument>[<argument_1> ... <argument_n>]

| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| dest | Le ou les destinataires du message. L'utilisation d'une liste est possible |
| commande | La commande à transmettre (msg, new_mail, ...) |
| argument | Les arguments de la commande. Ils devront obligatoirement êtres URL encodés (RFC 3986: Percent Encoding) |


#### ping
Envoie un ping. Le serveur ne renverra rien suite à la commande `ping`.

    ping [<nombre_entier>]

La variable "nombre_entier" est optionnelle et semble ne servir à rien.


#### state
Permet de modifier le statut de la session. Le serveur ne renverra rien suite à la commande `state`.

    <préfixe> state <statut>[:<timestamp>]
	
| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| statut | actif, away, idle, lock, server, none |
| timestamp | (OPTIONNELLE) Le _timestamp_ actuel  |

L'utilisation d'un autre statut n'est pas interdite, il faudra juste prendre en considération qu'il ne sera peut-être pas géré par le client utilisé par les autres personnes connectées. La longueur du  statut ne devra pas dépasser les 20 caractères.

#### version
Retourne des informations (nom du serveur, version, date de compilation) sur le serveur.

    version

**Attention :** Cette commande ne fonctionne que sur le serveur Psychic.


#### watch_log_user
Met en place une liste de noms d'utilisateur pour lesquels le client souhaite être avertis des changements de statut.

    <préfixe> watch_log_user <utilisateur>

| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| utilisateur | Le ou les utilisateurs à surveiller. L'utilisation d'une liste est possible |


#### who
La commande `who` permet d'obtenir des informations sur les utilisateurs connectés.

    <préfixe> who <who>

| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| who | La personne recherchée (sont nom d'utilisateur ou son _file_descriptor_). L'utilisation d'une liste est possible |



## Les codes de statut
Certaines commandes retourneront un code de statut pour informer le client du résultat de leur exécution. Il se présentera toujours sous cette forme :

    rep <code> -- <message_associé>

#### Netsoul

| Code | Message associé |
|------|-----------------|
| 001 | no such cmd |
| 002 | cmd end |
| 003 | cmd bad number of arguments |
| 003 | cmd bad number of arguments %d should be %d |
| 004 | no such agent |
| 005 | no such auth |
| 008 | agent already log |
| 033 | user identification fail |
| 033 | ext user identification fail |

#### Psychic
Afin d'apporter plus de précision sur les raisons d'un échec, le serveur Psychic apporte quelques codes de statut en plus.

| Code | Message associé |
|------|-----------------|
| 003 | cmd bad number of arguments %d should be at least %d |
| 003 | cmd bad number of arguments %d should be between %d and %d |
| 403 | forbidden |
| 500 | internal error |
| 737 | too many sessions opened |


## Les messages serveur

#### msg, new_mail, et les autres notifications
La plupart des messages reçus du serveur suivront le schéma suivant :

    <préfixe> <fd>:user:<confiance_client>:<confiance_utilisateur>:<login>@<adresse_ip>:<système>:<location>:<groupe> | <commande> <data>

| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| fd | Le _file descriptor_ de l'émetteur |
| confiance_client | Le niveau de confiance du client de l'émetteur  |
| confiance_utilisateur | Le niveau de confiance de l'émetteur  |
| login | Le nom d'utilisateur de l'émetteur |
| adresse_ip | L'adresse IP de l'émetteur |
| système | Le système d'exploitation de l'émetteur |
| location | La localisation de l'émetteur |
| groupe | Le groupe de l'émetteur |
| commande | La commande ayant provoquée la réception de ce message (ex: msg, new_mail, ...) |
| data | (OPTIONNELLE) Les données relatives à la commande, Elles peuvent être séparées par des espaces (suivant la commande)  |

Par exemple, la réception d'un message de l'utilisateur login_n :

    user_cmd 364:user:1/3:login_n@172.42.42.135:~:sm303:epitech_2012 | msg salut%20vieux

Ou encore la réception d'une notification de réception d'un nouveau courriel :

    user_cmd 0:mail:9/9:_deamon:: | new_mail -f login_n@epitech.eu %28test%20email%29


#### Ping
En cas d'inactivité, le serveur peut envoyer un message `ping` afin d'avertir le client. Le paramètre fourni correspond au nombre de secondes restantes avant que le serveur ne ferme la connexion.

Par exemple, si le serveur envoie le message suivant à un client inactif :

    ping 10

Le client est averti que s'il n'envoie pas de nouvelles commandes dans les 10 secondes, sa connexion sera fermée. S'il n'a aucunes commandes particulières à envoyer dans l'immédiat, le client peut simplement répondre avec la commande `ping`.


#### watch_log_user
Lorsqu'un utilisateur surveillé change de statut, le serveur enverra un message respectant ce schéma :

    <préfixe> <fd>:user:<confiance_client>:<confiance_utilisateur>:<login>@<adresse_ip>:<système>:<location>:<groupe> | state <statut>[:<timestamp>]

| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| fd | Le _file descriptor_ du client surveillé |
| confiance_client | Le niveau de confiance du client surveillé  |
| confiance_utilisateur | Le niveau de confiance de l'utilisateur surveillé  |
| login | Le nom d'utilisateur de la personne surveillée |
| adresse_ip | L'adresse IP de l'utilisateur surveillé |
| système | Le système d'exploitation de l'utilisateur surveillé |
| location | La localisation de l'utilisateur surveillé |
| groupe | Le groupe de l'utilisateur surveillé (ex: epitech_2012) |
| statut | Le nouveau statut de l'utilisateur surveillé |
| timestamp | (OPTIONNELLE) Le timestamp de quand à eu lieu le changement de statut |

Voici quelques exemples :

    user_cmd 364:user:1/3:login_n@172.42.42.135:~:sm303:epitech_2012 | state login
    user_cmd 364:user:1/3:login_n@172.42.42.135:~:sm303:epitech_2012 | state actif:1424267372
    user_cmd 364:user:1/3:login_n@172.42.42.135:~:sm303:epitech_2012 | state logout

Les statuts _login_ et _logout_ sont automatiquement transmis par le serveur quand l'utilisateur surveillé se connecte ou se déconnecte.


#### who
Ces messages seront reçus suite à la commande `who`.

    <préfixe> <fd>:user:<confiance_client>:<confiance_utilisateur>:<login>@<adresse_ip>:<système>:<location>:<groupe> | who <fd2> <login2> <adresse_ip2> <timestamp_conn> <timestamp> <confiance_client2> <confiance_utilisateur2> <système2> <location2> <groupe2> <statut2>[:<timestamp_statut>] <client_name>
    <préfixe> <fd>:user:<confiance_client>:<confiance_utilisateur>:<login>@<adresse_ip>:<système>:<location>:<groupe> | who rep 002 -- cmd end

| Variable | Description |
|----------|-------------|
| préfixe | cmd, user_cmd |
| fd | Votre _file descriptor_ |
| confiance_client | Votre niveau de confiance client |
| confiance_utilisateur | Votre niveau de confiance utilisateur |
| login | Votre nom d'utilisateur |
| adresse_ip | Votre adresse IP |
| système | Votre système d'exploitation |
| location | Votre localisation |
| groupe | Votre groupe |
| fd2 | Le _file descriptor_ de l'utilisateur |
| login2 | Le nom d'utilisateur |
| adresse_ip2 | L'adresse IP de l'utilisateur |
| timestamp_conn | Le _timestamp_ de connexion |
| timestamp | Le _timestamp_ actuel |
| confiance_client2 | Le niveau de confiance du client |
| confiance_utilisateur2 | Le niveau de confiance de l'utilisateur |
| système2 | Le système d'exploitation de l'utilisateur |
| location2 | La localisation de l'utilisateur |
| groupe2 | Le groupe de l'utilisateur |
| statut2 | Le statut de l'utilisateur |
| timestamp_statut | (OPTIONNELLE) Le _timestamp_ de modification du statut |
| client_name | Le nom du client utilisé par l'utilisateur |

Exemple :

    | who 1419 login_n 172.42.42.156 1067515354 1067522535 1 3 NetBsd_wse bocal_r1p1 wheel idle:1067522086 bNetsoul
    | who 1419 login_n 172.42.42.156 1067545664 1067545864 1 3 fedora14 sm303 epitech_2012 actif:1067522086 bNetsoul
    | who rep 002 -- cmd end


## Authentification
Dès que la connexion est établie, le serveur doit envoyer une chaîne de caractères respectant le format suivant :

    salut <fd_client> <hash_md5_aleatoire> <ip_du_client> <port_du_client> <timestamp>

Ces informations sont à conserver uniquement dans le cadre de l'authentification via la méthode basique (MD5).


#### Choix de l'agent
Le client doit initier une procédure d'authentification à l'aide de la commande `auth_ag` en spécifiant le type de l'agent d'authentification voulu : interne au PIE ou externe.

    auth_ag <auth_type> <csecret> <hash>

| Variable | Description |
|----------|-------------|
| auth_type | Le type d'authentification souhaité : user ou ext_user |
| csecret | _aucune documentation trouvée pour ce paramètre_ |
| hash | _aucune documentation trouvée pour ce paramètre_ |

Dans le cas _ext_user_, Les deuxième et troisième paramètres sont doivent être à _none_.

Suivant la valeur choisie pour le premier paramètre, certaines commandes à envoyer au serveur ne seront pas préfixées de la même manière.

| - | Intérieur | Extérieur|
|---|-------|----------|
| **Authentification** | user | ext_user  |
| **Commande** | cmd | user_cmd |


#### Utilisation de la méthode basique (MD5)
Pour s'authentifier en utilisant la méthode basique, le client doit au préalable générer un hash MD5 particulier puis utiliser la commande `user_log` ou `ext_user_log` (en fonction ce qui a été choisi précédemment).

```bash
hash = MD5("<hash_md5>-<host_client>/<port_client><account_password>")
```

| Variable | Description |
|----------|-------------|
| hash_md5 | Le hash MD5 aléatoire reçu du server |
| host_client | Votre adresse IP perçue par le serveur |
| port_client | Le port utilisée par votre connexion sur le serveur |
| account_password | Le mot de passe de votre compte Netsoul |

Les valeurs à utiliser pour les variables _hash_md5_, _host_client_ et _port_client_ sont directement issues de la chaîne de caractères reçue à l'ouverture de la connexion.

Le client devra alors envoyer sa requête d'authentification :

    (ext_)user_log <login> <hash> <client_name> <location>

| Variable | Description | Limitation |
|----------|-------------|------------|
| login | Votre nom d'utilisateur | Seuls les caractères de A à Z, a à z, 9 à 0, _tiret_ et _underscore_ sont autorisés. Taille maximum: 35 |
| hash | Le hash MD5 généré à l'instant | - |
| client_name | Le nom du client (ex: Instantbird) | Doit être URL encodé, Taille maximum: 64 |
| location | Où vous trouvez-vous ? | Doit être URL encodé, Taille maximum: 64 |

En cas de réussite, le serveur retournera :

    rep 002 -- cmd end


#### Utilisation de Kerberos

    (ext_)user_klog <token_b64> <système> <location> <groupe> <client_name>

| Variable | Description | Limitation |
|----------|-------------|------------|
| token_b64 | Votre nom d'utilisateur | Seuls les caractères de A à Z, a à z, 9 à 0, _tiret_ et _underscore_ sont autorisés. Taille maximum: 35 |
| système | Le système d'exploitation | Doit être URL encodé, Taille maximum: 64 |
| location | Où vous trouvez-vous ? | Doit être URL encodé, Taille maximum: 64 |
| groupe | Le groupe de l'utilisateur | Doit être URL encodé, Taille maximum: 20 |
| client_name | Le nom du client (ex: Instantbird) | Doit être URL encodé, Taille maximum: 64 |

En cas de réussite, le serveur retournera :

    rep 002 -- cmd end