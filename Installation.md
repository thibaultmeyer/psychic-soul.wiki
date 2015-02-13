## Sommaire

* [Prérequis](#pr%C3%A9requis)
  * [Base de données](#base-de-donn%C3%A9es)
  * [Java](#java)
* [Installation depuis les sources](#installation-depuis-les-sources)
  * [Compilation](#compilation)
  * [Exécution du serveur](#ex%C3%A9cution-du-serveur)
* [Installation depuis une version compilée](#installation-depuis-une-version-compil%C3%A9e)
  * [Récupération des fichiers](#r%C3%A9cup%C3%A9ration-des-fichiers)
  * [Exécution du serveur](#ex%C3%A9cution-du-serveur-1)
* [Configuration](#configuration)
  * [configuration.properties](#configurationproperties)
  * [log4j.xml](#log4jxml)


## Prérequis

#### Base de données
Le serveur Psychic utilise une base de données SQL pour stocker les comptes utilisateurs. L'utilisation de SQLite est possible mais il est impératif de configurer le paramètre `server.database.usebuiltin` à _false_ dans le fichier de configuration.


#### Java
Toutes les versions sont compilées avec la dernière version du [JDK d'Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html). Si vous êtes sous Linux/Unix avec l'[OpenJDK](http://openjdk.java.net) installé, il est possible que vous ayez besoin de télécharger le [JDK d'Oracle](http://www.oracle.com/technetwork/java/javase/downloads/index.html) ou de recompiler le serveur.





## Installation depuis les sources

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



## Installation depuis une version compilée

#### Récupération des fichiers
Pour télécharger la dernière version publiée du serveur (_psychic-soul_java8_x-x-x.tar_) ainsi que le schéma de la base de données (_netsoul_account.sql_), rendez-vous sur la page des [releases](https://github.com/0xbaadf00d/psychic-soul/releases) du projet.


#### Exécution du serveur
Une fois les fichiers extraits de l'archive TAR, il suffit d'utiliser la commande `java`.

    #> tar xvf psychic-soul_java8_1-0-0.tar
    #> cd psychic-soul_java8_1-0-0
    #> java -Dlog4j.configuration=file:./conf/log4j.xml -Dcore.configuration=file:./conf/configuration.properties -jar psychic-soul_1.0.0.jar



## Configuration

#### configuration.properties

| Paramètre                        | Désignation           |
| -------------------------------- | --------------------- |
| server.socket.port               | Port d'écoute du serveur |
| server.socket.ttl                | Nombre de seconde avant qu'une connexion inactive ne soit fermée |
| server.socket.maxconn            | Nombre maximal de connexions autorisées |
| server.database.driver           | Pilote JDBC à utiliser |
| server.database.url              | URL pour se connecter à la base de données |
| server.database.username         | Nom d'utilisateur |
| server.database.password         | Mot de passe |
| server.database.usebuiltin       | Utilisation des fonctions MD5() et CONCAT() du SGDB. Dans le cas d'une authentification classique (sans kerberos), cela permet de ne pas faire transiter le mot de passe _socks_ de la DB vers l'application |
| server.config.max_sess_per_login | Nombre de sessions autorisées par utilisateur (multi-log) |

#### log4j.xml

    <?xml version="1.0" encoding="UTF-8" ?>
    <!DOCTYPE log4j:configuration SYSTEM "log4j.dtd">
    
    <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
        <appender name="A1" class="org.apache.log4j.ConsoleAppender">
            <param name="Target" value="System.out"/>
            <layout class="org.apache.log4j.PatternLayout">
                <param name="ConversionPattern" value="[%d{yyyy-MM-dd HH:mm:ss,SSS}] %-5p - %c (%t) %x- %m%n"/>
            </layout>
        </appender>
    
        <root>
            <priority value ="DEBUG" />
            <appender-ref ref="A1" />
        </root>
    </log4j:configuration>
