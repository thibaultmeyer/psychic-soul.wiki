## Sommaire

* [Qu'est-ce que JMX ?](#quest-ce-que-jmx-)
* [Qu'expose le serveur Psychic Soul ?](#quexpose-le-serveur-psychic-soul-)
* [Mise en place rapide](#mise-en-place-rapide)
* [Pour aller plus loin](#pour-aller-plus-loin)


## Qu'est-ce que JMX ?
JMX est un standard issu principalement de la spécification [JSR 3](http://jcp.org/en/jsr/detail?id=3) et [JSR 255](http://www.jcp.org/en/jsr/detail?id=255), il est développé par JCP (Java Community Process) pour la gestion et le suivi des applications et services.


## Qu'expose le serveur Psychic Soul ?
Le serveur expose ses informations de version (le nom du projet, la version et la date de compilation), le nombre d'utilisateurs connectés ainsi qu'un système de notifications permettant de suivre l'état des sessions en direct.

![JMX][JMXScreen]


## Mise en place rapide
Par défaut, JMX n'accepte que les connexions locales. Cela peut vite venir gênant si Psychic Soul est installé sur un serveur distant. Vous pouvez ajouter les options suivantes à la ligne de commande pour activer l'accès à distance :


    -Dcom.sun.management.jmxremote
    -Dcom.sun.management.jmxremote.port=8855
    -Dcom.sun.management.jmxremote.authenticate=true
    -Dcom.sun.management.jmxremote.ssl=false
    -Dcom.sun.management.jmxremote.password.file=./jmx.password
    -Dcom.sun.management.jmxremote.access.file=./jmx.access

	
##### jmx.password

    admin password

	
##### jmx.access

    admin readonly


## Pour aller plus loin
Pour en savoir plus sur la configuration de JMX ainsi que sur les différentes options d'authentification pour en protéger l'accès, veuillez consulter les liens suivants :

* https://docs.oracle.com/javase/8/docs/technotes/guides/management/agent.html
* https://docs.oracle.com/javase/8/docs/technotes/guides/management/security-windows.html


[JMXScreen]: https://dl.dropboxusercontent.com/u/37895949/github.com/psychic-soul/wiki/jmx.png