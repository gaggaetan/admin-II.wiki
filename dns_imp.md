 # Implémentation DNS

Le DNS, ou Domain Name System, est un service TCP/IP qui permet de traduire des adresses IP numérique en des **Nom d'hôte pleinement nommé** ou **FQDN**. Il permet également de faire de la délégation vers des sous-domaine. 

Dans le cadre de ce cours, nous allons utiliser BIND9 (Berkley InternetNaming Daemon), un serveur DNS qui est majoritairement le plus utilisé sur internet, dû a son ancienneté et sa fiabilité. En 2008, il etait logiciel pour serveur DNS le plus utilisé sur Internet (79% des serveurs).

### Implémentation & détail de configuration du service:
* Installation:
BIND9 peut être installé sur divers systèmes d'exploitation, y compris UNIX, Linux et Windows. Sur les systèmes basés sur Debian Linux, par exemple, il peut être installé avec `apt-get install bind9`.

### Fichiers de configuration :

* **named.conf** : Le fichier principal de configuration de BIND9. Il définit les options globales et spécifie l'emplacement des autres fichiers de configuration.
* **Zones** : Les définitions de zones sont contenues dans des fichiers séparés référencés dans named.conf. Ces fichiers définissent les enregistrements pour les domaines spécifiques.
* **named.conf.local** : Contient des configurations spécifiques aux zones gérées par le serveur, y compris les zones primaires (autoritatives) et secondaires (pour la redondance).