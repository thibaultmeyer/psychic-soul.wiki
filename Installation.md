# Prérequis

#### Base de données
Le serveur Psychic utilise une base de données SQL pour stocker les comptes utilisateurs. L'utilisation de SQLite est possible mais il est impératif de configurer le paramètre `server.database.usebuiltin` à _false_ dans le fichier de configuration.


#### Java
Toutes les versions sont compilées avec la dernière version du [JDK d'Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Si vous êtes sous Linux/Unix avec l'[OpenJDK](http://openjdk.java.net) installé, il est possible que vous ayez besoin de télécharger le [JDK d'Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) ou de recompiler le serveur.





# Installation depuis les sources

#### Compilation
En plus du JDK, l'outil [Maven](http://maven.apache.org/) devra être installé et fonctionnel pour compiler les sources de ce projet.

    #> git clone https://github.com/0xbaadf00d/psychic-soul.git
    #> cd psychic-soul
    #> maven compile
    #> maven package

Une fois l'exécution de la commande `maven package` terminée, le binaire du serveur, les fichiers de configuration, la documentation ainsi que les dépendances se trouveront dans le répertoire _target_


#### Exécution du serveur
Une fois le serveur compilé, il suffit d'utiliser la commande `java`.

    #> cd target
    #> java -Dlog4j.configuration=file:./conf/log4j.xml -Dcore.configuration=file:./conf/configuration.properties -jar psychic-soul_1.0.0.jar



# Installation depuis une version compilée

#### Récupération des fichiers
Pour télécharger la dernière version publiée du serveur (_psychic-soul_java8_x-x-x.tar_) ainsi que le schéma de la base de données (_netsoul_account.sql_), rendez-vous sur la page des [releases](https://github.com/0xbaadf00d/psychic-soul/releases) du projet.


#### Exécution du serveur
Une fois les fichiers extraits de l'archive TAR, il suffit d'utiliser la commande `java`.

    #> tar xvf psychic-soul_java8_1-0-0.tar
    #> cd psychic-soul_java8_1-0-0
    #> java -Dlog4j.configuration=file:./conf/log4j.xml -Dcore.configuration=file:./conf/configuration.properties -jar psychic-soul_1.0.0.jar



# Configuration

#### configuration.properties
qsd

| Paramètre                        | Désignation           | Valeur par défaut  |
| -------------------------------- | --------------------- | ------------------:|
| server.socket.port               | right-aligned         | $1600              |
| server.socket.ttl                | centered              |   $12              |
| server.socket.maxconn            | are neat              |    $1              |
|  |                       |                    |
|  |                       |                    |
|  |                       |                    |
|  |                       |                    |
|  |                       |                    |
|  |                       |                    |
| server.config.max_sess_per_login |                       |                    |

#### log4j.xml
