# Analyse de sécurité

La sécurité informatique est un point important au sein d'une infrastructure IT car elle protège les données utilisateurs et données critique, ainsi que les systèmes de l'entreprise contre les menaces externes et internes. Mettre en place de la sécurité dans un système, assure l'intégrité, la disponibilité et la confidentialité des informations, ce qui est crucial dans un environnement où les attaques cybernétiques sont de plus en plus sophistiquées et fréquentes. Sans mesures de sécurité robustes, les systèmes sont vulnérables aux intrusions qui peuvent entraîner problèmes avec de grosse répercussions, tels que des pertes financières importantes, des dommages à la réputation, et même des interruptions d'activité catastrophiques. De plus, la réglementation en matière de protection des données personnelles et professionnelles s'intensifie, rendant la conformité à ces normes non seulement prudente mais également obligatoire. Ainsi, intégrer la sécurité informatique dès la conception des systèmes réseau et administratifs n'est pas seulement une mesure préventive, mais aussi une stratégie alignée sur les besoins légaux et commerciaux contemporains.

Dans le cadre de ce projet, nous avons un client fictif sous le nom de Woodytoys qui aimerait digitaliser son entreprise et avoir le contrôle et la gestion de l’infrastructure informatique

## 1. Identification des biens
Woodytoys dispose premièrement de 3 serveurs privé virtuel pour héberger l’ensemble de l’infrastructure.  Ces serveurs sont essentiels car ils assurent le bon fonctionnement des services critiques. Ensuite, sur ces VPS, il se trouve plusieurs bien immateriel et logique, nous allons les classer selon la valeur et l’importance de ces biens.

* **Base de données MariaDB** : Ce bien est de la plus haute importance et la plus critique car il contient toutes les informations privées de l'entreprise, telles que les données clients, les transactions financières et les informations de produits. Une perte, un vol ou une altération de ces données pourrait avoir des conséquences désastreuses tant sur le plan opérationnel que financier.
* **Docker Swarm** : Ce système de haute disponibilité est crucial pour le bon fonctionnement de l'infrastructure IT. Il permet de maintenir les services en fonctionnement même en cas de défaillance d'un composant, ce qui en fait un bien précieux pour la continuité des opérations.
* **Serveurs Web Nginx** : Étant le point de contact avec les clients via le web, ils sont essentiels pour la présence en ligne de l'entreprise et pour les interactions clients. Leur compromission pourrait non seulement affecter la disponibilité des services mais aussi l'image de l'entreprise.
* **Service PHP** : Ce service, qui gère le contenu dynamique des pages web, joue un rôle vital dans l'interaction avec les utilisateurs finaux et la personnalisation de l'expérience client. Bien que critique, son impact en cas de compromission est légèrement inférieur à celui des serveurs Web directement exposés.
* **Serveur mail Postfix** : Important pour la communication interne et externe, sa compromission pourrait conduire à des pertes d'informations sensibles et à des attaques de phishing ciblées.
* **Système DNS Bind9** : Bien qu'essentiel pour le routage des requêtes réseau, une compromission du DNS peut être mitigée plus rapidement et avec moins de conséquences directes sur les données critiques de l'entreprise par rapport aux autres biens listés.

De plus, il existe d’autre bien immatériel et plutôt moral, tel que la réputation de l’entreprise, les données personnelles des clients et également nuire aux collaborateurs. Si une entreprise subit une attaque tel qu’un vol de données, la réputation de l’entreprise va se dégrader aux yeux du grand public, des clients pourraient voir leurs données personnelles apparaitre en ligne comme leurs adresse de livraison ou leurs email et se retrouver dans des base de données de spam etc. Les collaborateurs seront également affecté car cela pourrait avoir un effet boule de neige.


## 2. Vulnerabilités et menaces

## 3. Analyse des risques
| # | Menace                  | Probabilité| Impact    | Estimation du risque| Contre-mesure |
|---|-------------------------|------------|-----------|---------------------|---------------|
| 1 | ID spoofing             | Faible     | Fort      | Moyen               | Configurer le DNSSEC|
| 2 | Cache Poisoning         | Faible     | Fort      | Moyen               | Configurer le DNSSEC|
| 3 | DDOS                    | Moyenne    | Fort      | Fort                | Redondance, back-up et service anti-DDOS|
| 4 | Attaques brute force SSH| Faible     | Fort      | Moyen               |               |
| 5 | Injections SQL          | Moyenne    | Moyen     | Moyen               |               |
| 6 | Cross-Site Scripting    | Faible     | Moyen     | Moyen               |               |
| 7 | Spam                    | Élevée     | Faible    | Faible              |               |
| 8 | Phishing                | Élevée     | Moyen     | Faible              |               |

## 4. Contre-mesures

## 5. Gestion des risques résiduels et procédures de détection/réaction/récupération

## 6. Amélioration continue


***

### Bibliograpie
