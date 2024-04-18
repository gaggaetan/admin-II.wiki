# Analyse de sécurité

La sécurité informatique est un point important au sein d'une infrastructure IT car elle protège les données utilisateurs et données critique, ainsi que les systèmes de l'entreprise contre les menaces externes et internes. Mettre en place de la sécurité dans un système, assure l'intégrité, la disponibilité et la confidentialité des informations, ce qui est crucial dans un environnement où les attaques cybernétiques sont de plus en plus sophistiquées et fréquentes. Sans mesures de sécurité robustes, les systèmes sont vulnérables aux intrusions qui peuvent entraîner problèmes avec de grosse répercussions, tels que des pertes financières importantes, des dommages à la réputation, et même des interruptions d'activité catastrophiques. De plus, la réglementation en matière de protection des données personnelles et professionnelles s'intensifie, rendant la conformité à ces normes non seulement prudente mais également obligatoire. Ainsi, intégrer la sécurité informatique dès la conception des systèmes réseau et administratifs n'est pas seulement une mesure préventive, mais aussi une stratégie alignée sur les besoins légaux et commerciaux contemporains.

Dans le cadre de ce projet, nous avons un client fictif sous le nom de Woodytoys qui aimerait digitaliser son entreprise et avoir le contrôle et la gestion de l’infrastructure informatique

## 1. Identification des biens
Woodytoys dispose premièrement d'un serveurs privé virtuel pour héberger l’ensemble de l’infrastructure.  Ce serveur est essentiels car il assure le bon fonctionnement des services critiques. Ensuite, sur ces VPS, il se trouve plusieurs bien immateriel et logique, nous allons les classer selon la valeur et l’importance de ces biens.

* **Base de données MariaDB** : Ce bien est de la plus haute importance et la plus critique car il contient toutes les informations privées de l'entreprise, telles que les données clients, les transactions financières et les informations de produits. Une perte, un vol ou une altération de ces données pourrait avoir des conséquences désastreuses tant sur le plan opérationnel que financier.
* **Docker Swarm** : Ce système de haute disponibilité est crucial pour le bon fonctionnement de l'infrastructure IT. Il permet de maintenir les services en fonctionnement même en cas de défaillance d'un composant, ce qui en fait un bien précieux pour la continuité des opérations.
* **Serveurs Web Nginx** : Étant le point de contact avec les clients via le web, ils sont essentiels pour la présence en ligne de l'entreprise et pour les interactions clients. Leur compromission pourrait non seulement affecter la disponibilité des services mais aussi l'image de l'entreprise.
* **Service PHP** : Ce service, qui gère le contenu dynamique des pages web, joue un rôle vital dans l'interaction avec les utilisateurs finaux et la personnalisation de l'expérience client. Bien que critique, son impact en cas de compromission est légèrement inférieur à celui des serveurs Web directement exposés.
* **Serveur mail Postfix** : Important pour la communication interne et externe, sa compromission pourrait conduire à des pertes d'informations sensibles et à des attaques de phishing ciblées.
* **Système DNS Bind9** : Bien qu'essentiel pour le routage des requêtes réseau, une compromission du DNS peut être mitigée plus rapidement et avec moins de conséquences directes sur les données critiques de l'entreprise par rapport aux autres biens listés.

Nous pouvons représenter tout ces services avec ce schéma réseau qui montre comment l'infrastructure est faite : 
![Shema réseau admin II](https://github.com/gaggaetan/admin-II/assets/104975033/93504a12-6d9d-4eb6-9cbc-38371c954ead)
Dans ce schéma réseau, nous pouvons voir que pour se connecter au VPS en SSH, nous devons utiliser le port 50501. Par défaut, tous les ports sont fermé sur le VPS niveau sécurité sauf ceux indiquer sur le schéma, comme par exemple : le 80 et 443 utiliser par le container WEB. nous allons aussi avoir 2 sous réseaux, un premier qui connecte le container WEB au PHP et aussi un deuxième qui connecte le PHP à la DB.



De plus, il existe d’autre bien immatériel et plutôt moral, tel que la réputation de l’entreprise, les données personnelles des clients et également nuire aux collaborateurs. Si une entreprise subit une attaque tel qu’un vol de données, la réputation de l’entreprise va se dégrader aux yeux du grand public, des clients pourraient voir leurs données personnelles apparaitre en ligne comme leurs adresse de livraison ou leurs email et se retrouver dans des base de données de spam etc. Les collaborateurs seront également affecté car cela pourrait avoir un effet boule de neige.


## 2. Vulnerabilités et menaces

Comme nous avons pu le voir, nous avons de nombreux biens dans notre infrastructure. Ces biens peuvent tous nous apporter des vulnérabilités différentes et donc nous amener à des menaces potentiellement utilisable par des personnes avec des intentions malveillantes. C’est pourquoi, il est intéressant de faire une liste de toutes ces vulnérabilité, que nos biens peuvent avoir d’un niveau logiciel et infrastructure pour avoir une vision clair de tout ce qui se passe réellement en production.
Nous allons commencer par les menaces infrastructures : 

* **Connection au VPS** : Pour la connexion au vps, nous utilisons un mot de passe fort avec un nombre de 3 tests maximum à la suite. Le port de connections ssh à été changer en « 50501 ». La connexion se fait pout toutes les personnes voulant se connecter dessus en tant qu’utilisateur « gaetan » qui n’a pas accès aux commande root. Mais celui est toujours accessible avec le même mots de passe (ce qui pourrait amener à des soucis de sécurité)
* **Danger Infrastructure** : Pour l’infrastructure, nous utilisons un VPS loué chez OVH, cela nous permet de toujours avoir notre service « up and running ». La vulnérabilité de cette mise en place est le non contrôle absolu sur toute l’infrastructure en cas de soucis (coupure courant, incendie,…). Ce mécanisme veut aussi dire que nos informations les plus confidentielle qui ses trouve dans notre base de donné est administré par OVH.

Et voici les menaces/vulnérabilités au niveau logiciel :
* **DNS Bind9** : Pour le DNS nous avons une vulnérabilité bien connue qui est le cache poisoning qui consiste à changer les réponse du Dns dans son cache temporairement et rediriger ses utilisateurs vers la destination qu’on veut. Niveau vulnérabilités, nous avons aussi le DDOS de notre DNS qui est unique et pourrait être facilement down. On pourrait aussi l’utiliser pour générer un grand nombre de requêtes avec la recrutions.
* **Web NGINX** : Pour notre site web qui est la vitrine du site, nous avons comme vulnérabilité la confidentialité de notre site web qui doit être en https pour utiliser TLS et crypter toutes les information lors du passage de celle-ci sur le web.
* **Serveur Mail** : Sur un serveur mail nous avons de nombreuses vulnérabilité bien connue à actuellement comme le Spam et le phishing, qui sont tous les deux des mails indésirables que nous devons arrêter et reconnaitre le plus tôt possible pour éviter qu’ils soient en contact avec l’utilisateur (et qui en cas de phishing pourrait faire de gros dégâts). Nous allons aussi faire en sorte de configurer TLS sur nos mail pour le rendre confidentiel sur le web. Une dernière vulnérabilité bien connue de nos jours est le principe de changer le nom de l’envoyeur et qu’on puisse se faire passer pour quelqu’un d’autre.
* **MairiaDB** : Dans notre projet, notre base de donné ne contient pas de d’informations sensible mais nous allons tout de même tenter de la sécuriser un maximum pour éviter tout soucis future. Premièrement, nous avons les injection SQL qui sont très fréquemment tester par de nombreuses personnes malveillante. Nous devons aussi faire en sorte que chaque personne qui y a accès ai les droit minimums qu’il ait besoin pour éviter les vols de données. Une dernier danger que nous avons avec notre DB est sa persistance en cas d’attaque.


## 3. Analyse des risques
| # | Menace                    | Probabilité| Impact    | Estimation du risque| Contre-mesure |
|---|---------------------------|------------|-----------|---------------------|---------------|
| 1 | ID spoofing               | Faible     | Fort      | Moyen               | Configurer le DNSSEC|
| 2 | Cache Poisoning           | Faible     | Fort      | Moyen               | Configurer le DNSSEC|
| 3 | DDOS                      | Moyenne    | Fort      | Fort                | Redondance, back-up et service anti-DDOS|
| 4 | Attaques brute force SSH  | Moyenne    | Fort      | Fort                | Mot de passe fort et utilisation de Fail2Ban|
| 5 | Injections SQL            | Moyenne    | Faible    | Moyen               | Utilisation de pare-feu applicatif et utilisation des requêtes paramétrées|
| 6 | Cross-Site Scripting      | Faible     | Moyen     | Moyen               | Échapper les données avant de les afficher|
| 7 | Spam                      | Élevée     | Faible    | Faible              | Activer SpamAssassin et configurer DMARC|
| 8 | Phishing                  | Élevée     | Moyen     | Faible              | Activer SpamAssassin et configurer DMARC|
| 9 | Menace physique du serveur| Faible     | Fort      | Moyen               | Nous n'avons aucune emprise sur les serveurs d'OVH|

## 4. Contre-mesures

* **Le DNSSEC** : Le DNSSEC (Domain Name System Security Extensions, extensions de sécurité du système de noms de domaine) est une signature cryptographique qui est ajoutée aux enregistrements DNS afin de sécuriser les données transmises sur les réseaux IP en garantissant l'authenticité et l'intégrité des données DNS.

* **La redondance, back-up et service anti-DDOS** : En ayant des systèmes redondants et des sauvegardes régulières, une organisation peut rapidement restaurer ses services après une attaque DDoS. Les services anti-DDoS (WAF), dont ce qu'on appelle des pare-feux applicatifs web. Il s'agit d'un dispositif qui sert à bloquer une attaque DDos. Son principe de fonctionnement est simple en théorie. Néanmoins, dans la pratique, il nécessite la mobilisation d'un certain nombre de ressources.

* **Mot de passe fort et utilisation de Fail2Ban** : Utiliser des mots de passe forts et des politiques de gestion des mots de passe robustes est une première ligne de défense contre les attaques par force brute et les compromissions de compte. Fail2Ban est un logiciel qui surveille les tentatives de connexion échouées et bloque automatiquement les adresses IP suspectes après un certain nombre de tentative de connexion, réduisant ainsi le risque d'attaques par brute force.

* **Utilisation de pare-feu applicatif et utilisation des requêtes paramétrées** : Les pare-feu applicatifs inspectent et filtrent le trafic HTTP/HTTPS au niveau de l'application pour détecter et bloquer les attaques web, telles que les injections SQL, les attaques XSS et les attaques de contournement d'authentification. Lorsqu’un développeur utilise des requêtes paramétrées, il doit définir l’intégralité du code SQL, puis passer chaque paramètre. Il est donc impossible pour un attaquant de modifier l’objet de la requête ultérieurement.

* **Échapper les données avant de les afficher** : Il vous faut considérer que tous les éléments Internet ne sont pas sécurisés. Il faut les vérifier avant que le serveur Web ne puisse les recevoir. La méthode la plus sûre est de l’insérer sur une liste blanche. Le fait de scanner les ressources arrivant sur votre site Internet et d’autoriser l’accès seulement aux contenus fiables constitue un excellent moyen de protection contre le type de faille de sécurité cross-site scripting. Iil vous faut considérer que tous les éléments Internet ne sont pas sécurisés. Il faut les vérifier avant que le serveur Web ne puisse les recevoir. La méthode la plus sûre est de l’insérer sur une liste blanche (comme dans le module de navigateur NoScript). Le fait de scanner les ressources arrivant sur votre site Internet et d’autoriser l’accès seulement aux contenus fiables constitue un excellent moyen de protection contre le type de faille de sécurité cross-site scripting.  

* **Activer SpamAssassin et configurer DMARC** : SpamAssassin est un logiciel anti-spam qui analyse les e-mails entrants et les filtre en fonction de divers critères pour identifier et bloquer les e-mails non sollicités, il vérifie également si l'adresse du site Web du destinataire et du serveur à partir duquel l'e-mail a été envoyé n'est pas inclus dans des bases anti-spam spéciales (listes noires), et valide également l'e-mail en termes de normes généralement acceptées. Le DMARC (Message Authentication Reporting et Conformance) basé sur le domaine est un protocole de sécurité des e-mails. Le DMARC vérifie les expéditeurs d'e-mails en s'appuyant sur les protocoles DNS, DKIM et SPF et annonce ce qu’il faut faire en cas d’échec d’un test de validation d’un email.




## 5. Gestion des risques résiduels et procédures de détection/réaction/récupération

## 6. Amélioration continue


***

### Bibliograpie
