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

### Fonctionnement de BIND9

1. **Démarrage du service:**
Le service BIND9, généralement appelé named (le nom du processus), est lancé, et il commence à écouter sur le port 53 pour les requêtes DNS.
2. **Résolution de noms:**
Lorsqu'une requête DNS est reçue, named consulte ses zones de données configurées pour résoudre le nom. Si le nom n'est pas dans ses zones, il peut effectuer des requêtes récursives à d'autres serveurs DNS, selon sa configuration.
3. **Caching:**
BIND9 cache les réponses externes pour améliorer la performance. La durée pendant laquelle ces réponses sont cachées est déterminée par le "Time To Live" (TTL) associé à chaque enregistrement DNS.

### Caractéristiques Clés
1. **Support DNSSEC:**
BIND9 supporte DNSSEC (DNS Security Extensions) qui permet de sécuriser les réponses DNS à l'aide de signatures cryptographiques, assurant l'authenticité et l'intégrité des données DNS.

2. **Logging et Monitoring:**
BIND9 offre des options étendues pour le logging des événements, ce qui est crucial pour le débogage et la surveillance de la santé du serveur DNS.

3. **Support IPv6 :**
BIND9 prend en charge IPv6, ce qui est essentiel à mesure que l'Internet continue de croître et que l'espace d'adresse IPv4 devient insuffisant.

4. **Gestion dynamique des zones:**
Avec le Dynamic DNS (DDNS), BIND9 peut être configuré pour permettre les mises à jour automatiques des enregistrements DNS.

### Configuration de Sécurité

1. **ACL (Access Control Lists):**
BIND9 permet de configurer des ACLs pour limiter qui peut interroger votre serveur ou qui peut réaliser des mises à jour dynamiques, améliorant ainsi la sécurité du serveur.

2. **Chroot Environment:**
Pour une sécurité accrue, BIND9 peut être exécuté dans un environnement chroot, isolant le logiciel de serveur DNS du reste du système d'exploitation pour minimiser les dommages potentiels en cas de compromission du service.

3. **Rate Limiting:**
Pour se défendre contre les attaques DDoS, BIND9 peut être configuré pour limiter le taux de requêtes acceptées de clients individuels.


## Implementation via conteneur:

Pour mettre en place BIND9 via Docker, il est recommandé d'utiliser l'image de base officielle de BIND9, maintenue par l'Internet Systems Consortium (ISC), qui est disponible sur cette page du Docker Hub [internetsystemsconsortium/bind9](https://hub.docker.com/r/internetsystemsconsortium/bind9)
Ensuite, il est crucial de conserver nos fichiers de configuration à l'extérieur du conteneur pour éviter leur perte en cas de crash ou de manipulation incorrecte du conteneur. La dernière étape consiste à exposer le port TCP 53 et UDP 53, qui sont utilisés par le service DNS.



